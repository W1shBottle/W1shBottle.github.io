{
  "title": "Java 后端项目自学路线",
  "description": "基于 Java / Spring Boot / MyBatis / MySQL / Redis / RabbitMQ 的设备运维工单后端路线、当前进度与二期 Python Agent 规划。",
  "date": "2026-10-12T12:00:00+08:00",
  "weight": 10,
  "group": "start",
  "draft": false,
  "lastmod": "2026-12-02T00:00:00+08:00"
}

更新于 2026-11-28（纯 Java 后端统一周号定稿：第 1–17 周）。围绕同一个**设备运维工单平台**，基于 **Java 21 / Spring Boot / MyBatis / MySQL / Redis / RabbitMQ** 推进 **A1 → A2 → M1 Redis（R01–R04）→ M2 RabbitMQ（M01–M04）**，不采用 Spring AI；AI / Agent 能力留待二期直接以独立 **Python（FastAPI + LangGraph）** 服务对接本项目。完整周次与阶段任务见[阶段日程](/learning/schedule/)与[技能清单](/learning/checklists/)。

全站与本地统一采用一套 **第 1–17 周** 编号（不再区分新旧周号），每天约 3 小时，按实际验收推进。课后答案是局部参考，不把看过或生成的代码计为已掌握。

## 路线总览

**起步（J01–J10）→ A1（数据库与 HTTP 业务闭环 S/W）→ A2（工程规范与交付 E01–E10）→ M1（Redis 缓存与幂等 R01–R04）→ M2（RabbitMQ 异步解耦与死信 M01–M04）→ 贯穿基础与面试（P01–P07，P05 按需）。**

二期后置扩展（`O01–O04`，不计入当前主线分母）：微服务拆分设计（Spring Cloud 概念）与独立 Python（FastAPI + LangGraph）Agent 服务。此前 11-25 草案中的 Java 侧 AI 条目（`B01–B09`、`C01–C04`、`D01–D02`）已归档暂不执行。

## 阅读入口

| 文件 | 用途 |
| --- | --- |
| [阶段日程](/learning/schedule/) | 第 1–17 周统一学习计划、当前第 14 周接续点与阶段门槛 |
| [Java与数据库](/learning/java-sql/) | 第 1–6 周：Java/SQL 基础与 JDBC 查询、事务参考 |
| [Web与权限](/learning/web-security/) | 第 7–13 周：HTTP 接口、MyBatis、四态流转、认证授权与错误处理 |
| [工程收口与中间件交付](/learning/testing-delivery/) | 第 14–17 周：A2 收口、Redis、RabbitMQ、并发测试与部署交付 |
| [投递与面试](/learning/spring-applications/) | 岗位核对、能力证据表达与求职节奏 |
| [资料与排错](/learning/resources/) | 按阶段查官方文档与常见故障定位 |
| [技能 To-do List 与验收模板](/learning/checklists/) | 分阶段技术栈、主线 46 项与后置/按需 5 项验收状态 |
| [数据接口约定](/learning/contracts/) | 四表结构、最小接口、角色归属与演进边界 |

项目目录：`JavaProject`，包名 `cn.wishbottle.opsticket`，已清理早期控制台/文件演示代码并按标准 8 子包（`config`/`controller`/`domain`/`dto`/`exception`/`mapper`/`repository`/`service`）组织。

## 当前接续点（2026-12-02）

- **里程碑 1（A2 工程规范收口）已全线通关**：真实 MySQL 跑通创建、派单（`assign`）、指定工程师解决（`resolve`）、原报障人验收关闭（`close`）四态闭环；落地 Spring Security + MySQL `app_user` 登录、`LoginUser` + `@AuthenticationPrincipal` 去掉 Controller 越层查库、`@Valid` 参数校验、全站统一返回体 `Result<T>`、`RequestIdFilter` + SLF4J MDC `requestId` 链路追踪、SpringDoc OpenAPI 3 在线文档（8 接口 OAS 3.1）、`spring-boot-maven-plugin` 35.42MB 可执行 Fat JAR 与内嵌 Tomcat 参数；完成 `/api/v1/tickets` XML 动态筛选分页、零模板独立交付 `GET /api/v1/devices`、2 万行隔离表联合索引 `EXPLAIN` 实测（并为 `ticket` 表正式建立 3 条联合索引）、`expectedVersion` 乐观锁与 H2 外键失败回滚测试（4 项全绿）。
- **主线验收口径**：主线 46 项中已正式验收保持 **6 项（`J01–J06`）**，跟练待巩固增至 **26 项**（新增 `S06`/`E07`/`E08`/`E09`），待学 **14 项**。
- **下一步（正式开启里程碑 2：M1 Redis 缓存与幂等）**：Docker 启动本机 Redis，接入 `spring-boot-starter-data-redis`，依次落地 JWT + Redis 登录态与登出黑名单、设备/工单 Cache-Aside 缓存（防穿透/雪崩/删缓存）及 `X-Request-Id` 防重幂等，随后推进 M2 RabbitMQ 与并发部署交付。

## 纯 Java 后端核心交付边界

报修人选择启用设备并填写报修 → 管理员派给启用工程师 → 该工程师提交处理说明 → 原报修人验收关闭；各角色按归属查看工单与操作流水，管理员看全部。在此之上补齐三大生产级能力：

1. **工程规范与可观测**：RESTful 契约、OpenAPI 在线文档、`@Valid` + `Result<T>`、SLF4J + MDC `requestId`、联合索引 `EXPLAIN` 与内嵌 Tomcat 线程参数。
2. **Redis 缓存与防重**：JWT + Redis 登录态管理、设备与工单 Cache-Aside 缓存（穿透/雪崩/删缓存）、`X-Request-Id` 创建幂等防重与简易限流。
3. **RabbitMQ 异步与死信**：事务提交后（`AFTER_COMMIT`）异步通知解耦、TTL + 死信队列（DLX）工单超时未派单自动告警、Confirm + 手动 ACK + `messageId` 消费幂等。

## 每次学习的四件事

1. 说清这条业务需求需要什么知识，先读对应一两个类、配置或 SQL。
2. 自己完成一个小修改；助手给提示、审阅或局部示例，不一次生成整套功能。
3. 运行一个正常场景和一个有价值的失败场景，记录预期与实际；已掌握的同质练习可跳过。
4. 关掉答案解释输入、调用链、数据库/中间件变化和失败路径，再做一个变体。

## 离线阅读与准备

可打开[连续阅读版](/learning/downloads/reader.html)，或[下载完整自学包](/learning/downloads/java-internship-self-study.zip)后解压，用浏览器打开 `reader.html`；包内 Markdown 可独立阅读与记录。实际逐日进度以[学习看板与时间线](/learning/#progress)为准。
