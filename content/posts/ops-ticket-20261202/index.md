---
title: "设备运维工单开发 — 22 工程规范收口：LoginUser、@Valid、统一响应、链路日志、OpenAPI 与联合索引 EXPLAIN"
description: "全速打穿里程碑 1（A2 工程规范收口）：自定义 LoginUser 去掉 Controller 越层查库，接入 @Valid 与统一返回体 Result<T>，落地 SLF4J + MDC requestId 链路追踪、SpringDoc OpenAPI 3 在线文档、35MB 可执行 Fat JAR 与 Tomcat 参数，并完成 2 万行隔离表联合索引 EXPLAIN 实测。"
date: 2026-12-02T21:55:00+08:00
draft: false
tags: ["Java", "设备运维工单", "Spring Boot", "Spring Security", "SLF4J", "OpenAPI", "MySQL", "索引", "学习笔记"]
learning_series: "ops-ticket"
series_title: "设备运维工单开发"
series_order: 22
chapter_title: "工程规范收口：LoginUser、@Valid、链路日志、OpenAPI 与联合索引 EXPLAIN"
---

> 接续[上一篇：MyBatis 动态分页、设备接口与四层职责复盘](/posts/ops-ticket-20261201/)。今天把学习节奏调整为**去日程化、纯里程碑全速驱动**（做完一格立刻推下一格），一口气打穿了 **里程碑 1（A2 工程规范收口）** 的全部 5 块硬骨头，下一站直接进入 **里程碑 2（M1 Redis 缓存与幂等）**。

## 1 自定义 `LoginUser`：砍掉 Controller 重复查库与越层 `UserMapper`

此前每次请求进来都会查两次 `app_user` 表：Spring Security 在 `DatabaseUserDetailsService.loadUserByUsername` 查过一次，但因为框架自带的 `User` 没有 `userId` 字段，进到 `DatabaseTicketController` 后 7 个接口又各自调了一遍 `userMapper.findByUsername(...)`。

今天的改法非常干脆：
- 在 `config/` 下新建 `LoginUser implements UserDetails`，多存 `userId` 和 `role`，在构造器里把权限包装为 `List.of(new SimpleGrantedAuthority("ROLE_" + role))`（让 `@PreAuthorize("hasRole('ADMIN')")` 正常识别 `"ROLE_ADMIN"`），并重写 `getAuthorities`、`getPassword`、`getUsername`、`isEnabled`；
- `DatabaseUserDetailsService` 改为直接 `return new LoginUser(...)`；
- `DatabaseTicketController` 彻底删除 `UserMapper` 依赖，7 个接口参数统一替换为 `@AuthenticationPrincipal LoginUser currentUser`，直接用 `currentUser.getUserId()` 与 `currentUser.getRole()`。

重启后用 Apifox 抽测 `reporter_a` 查自己列表 `200`、查他人 5 号工单 `403`、`admin_a` 查 5 号日志 `200`，全部通过。

## 2 `@Valid` 参数校验与统一返回体 `Result<T>`

接着把 Controller 里重复的手动 `if (request.getXxx() == null)` 和五花八门的返回 JSON 一次性收口：

1. **接入 Bean Validation（`@Valid`）**：
   - `pom.xml` 引入 `spring-boot-starter-validation`（Spring Boot 4 使用 `jakarta.validation.*`）；
   - 给 4 个请求 DTO 贴上 `@NotBlank`、`@Size(max = 50)`、`@NotNull`、`@Positive`、`@Min(0)`（并将 `CreateDatabaseTicketRequest.deviceId` 改为包装类 `Long` 以区分“未传”和“传 0”）；
   - `GlobalExceptionHandler` 新增 `@ExceptionHandler(MethodArgumentNotValidException.class)`，先对 `getFieldErrors()` 判空防越界，再取第 1 条中文提示返回 `400`。
   - **复核纠错**：初版把 4 个 `@Valid` 误贴在了方法头上（不会校验请求体参数），挪到 `@RequestBody` 参数前并删掉手动判空后，Apifox 实测空标题、缺 `deviceId`、`engineerId: -1` 均返回 `400` 与对应中文提示。

2. **全站统一返回体 `Result<T>`**：
   - 新建泛型类 `dto/Result.java`（`code`、`message`、`data`、`requestId`）及静态工厂 `ok(...)` / `fail(...)`；
   - `GlobalExceptionHandler` 5 个处理器（修正了初版变量类型残留 `ErrorResponse` 和多写一个 `}` 的笔误）与 `DeviceController`、`DatabaseTicketController` 全部切到 `Result<...>`，顺手干掉了派单/解决/关闭里的 `new LinkedHashMap<>()`；
   - Apifox 实测（修正一次请求体 `{title="  "}` 漏双引号和冒号的小插曲后）成功与报错响应全部统一包上了 `{ code, message, data, requestId }`。

## 3 SLF4J + MDC `requestId` 链路追踪

为了把控制台后台日志和前端收到的 JSON 回执单串起来，补齐了规范日志与请求追踪：
- 新建 `config/RequestIdFilter extends OncePerRequestFilter`（`@Order(Ordered.HIGHEST_PRECEDENCE)` 排在 Spring Security 之前）：优先读取请求头 `X-Request-Id`，缺省则生成 16 位 UUID，写入 `MDC.put("requestId", ...)` 和响应头 `X-Request-Id`，并在 `finally` 中务必执行 `MDC.remove("requestId")` 防止 Tomcat 线程池复用线程时串台；
- `Result.java` 的 `ok(...)` 与 `fail(...)` 自动读取 `MDC.get("requestId")` 填进 JSON；
- `application.properties` 配置 `logging.pattern.console` 打印 `[req=%X{requestId:-none}]`；
- 在 `DatabaseTicketCommandService` 和 `GlobalExceptionHandler` 接入 SLF4J `Logger`（复核修正了 2 处经典细节：`create` 的 `log.info` 从落库前挪到落库后防“假成功日志”，以及 `GlobalExceptionHandler` 中 `LoggerFactory.getLogger(...)` 类名写错）。

Apifox 实测：发空标题请求时，响应 JSON、响应头 `X-Request-Id` 与控制台 `WARN` 日志的 `[req=xxxx]` 三处完全一致；自带请求头 `X-Request-Id: test-req-001` 请求 `GET /api/v1/devices` 时，响应 JSON 准确回显 `"requestId": "test-req-001"`。

## 4 OpenAPI 3 在线文档、Fat JAR 与内嵌 Tomcat 参数

- **SpringDoc OpenAPI 3**：在 `pom.xml` 引入适配 Spring Boot 4 的 `springdoc-openapi-starter-webmvc-ui:3.1.1`，并在 `DemoSecurityConfig` 中放行 `/swagger-ui/**`、`/swagger-ui.html`、`/v3/api-docs/**` 白名单；重启后浏览器访问 `http://127.0.0.1:8080/swagger-ui/index.html`，自动呈现全部 8 个标准 RESTful 接口文档（OAS 3.1）。
- **可执行 Fat JAR 与 Tomcat 参数**：把 `pom.xml` 里旧的 `maven-jar-plugin` 换成 `spring-boot-maven-plugin`，Maven 打包一次成功，产出 **35.42 MB** 的可执行 Fat JAR（内嵌 Tomcat 与全部依赖）；同时在 `application.properties` 显式配置了 `server.port=8080` 及 Tomcat 的 `min-spare=10`、`max=100`、`accept-count=100`、`max-connections=8192`。

## 5 联合索引与 2 万行隔离表 `EXPLAIN` 实测

为了亲眼验证索引优化效果而不污染开发表，在 `ops_ticket_dev` 中建了无外键隔离实验表 `ticket_bench`，用递归 CTE 1 秒灌入 **20,000 条**模拟工单，对高频列表查询 `WHERE reporter_id = 1 AND status = 'OPEN' ORDER BY id DESC LIMIT 10` 执行前后对比：

- **加索引前**：`possible_keys = <null>`、`type = index`、`key = PRIMARY`、`filtered = 1`、`Extra = Using where; Backward index scan`（只能沿主键倒着一行一行硬翻，命中率仅 1%）；
- **加联合索引 `(reporter_id, status, id)` 后**：`type = ref`、`key = idx_bench_reporter_status_id`、`ref = const,const`（两个常量条件全部命中）、`filtered = 100`（100% 精准命中，且目录已按 `id` 排好序，直接锁定 200 行小区间取前 10 条）。

也一并吃透了两个核心原理：联合索引是写入数据时由 MySQL 自动维护好的多级有序目录（遵循最左前缀），所以能同时加速筛选与排序，但不能滥建以免拖慢写入。实验结束后删除 `ticket_bench`，并给真实 `ticket` 表正式加上了 3 条覆盖三角色高频查询的联合索引：
- `idx_ticket_reporter_status_id (reporter_id, status, id)`
- `idx_ticket_assignee_status_id (assignee_id, status, id)`
- `idx_ticket_status_id (status, id)`

## 6 这次完成到哪里与下一步

- **里程碑 1（A2 工程规范收口）全线通关**：`LoginUser`、`@Valid`、`Result<T>`、SLF4J + MDC `requestId`、OpenAPI 3 在线文档、Fat JAR + Tomcat 参数与 2 万行联合索引 `EXPLAIN` 实测全部验收通过。
- **下一步（正式开启里程碑 2：M1 Redis 缓存与幂等）**：使用 Docker 启动本机 Redis，接入 `spring-boot-starter-data-redis` 跑通读写与 TTL，随后依次落地 JWT + Redis 登录态、设备/工单 Cache-Aside 缓存与创建 `X-Request-Id` 防重幂等。

继续查看[学习进度](/learning/#progress)、[技能清单](/learning/checklists/)和[项目设计](/learning/project-design/)。
