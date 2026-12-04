{
  "title": "设备运维工单项目文档",
  "description": "纯 Java 后端（Spring Boot + MyBatis + MySQL + Redis + RabbitMQ）当前实现、接口与第 1–17 周统一进度。",
  "date": "2026-10-21T00:00:00+08:00",
  "lastmod": "2026-12-04T00:00:00+08:00",
  "weight": 160,
  "group": "project-docs",
  "draft": false
}

> 本组文档对应项目当前实现，与[总体规划](/learning/project/)配合阅读。后续功能以各页的实现状态为准。

围绕“设备报修 → 派单 → 处理 → 验收关闭”四态业务闭环打造的 **纯 Java 后端实战项目**，基于 **Java 21 / Spring Boot 4.1.2 / MyBatis 4.1.0 / Spring Security + JWT / MySQL 8.4 / Redis 7 / RabbitMQ 3 / Docker Compose** 构建。项目按标准 Spring Boot 8 子包分层组织，支持一条 `docker compose up -d --build` 命令拉起完整基础设施与应用服务。

文档核对日期：2026-12-04。**纯 Java 后端全部 4 大核心里程碑（A1 业务闭环 / A2 工程规范 / M1 Redis 与 JWT / M2 RabbitMQ 异步与死信 + 并发压测与容器交付）已全线落地并实测通过**：

- **业务闭环与工程规范**：真实 MySQL 四态闭环（`OPEN → IN_PROGRESS → RESOLVED → CLOSED`）、三角色（`REPORTER` / `ENGINEER` / `ADMIN`）资源归属隔离、`TicketMapper.xml` 动态条件分页、`expectedVersion` 乐观锁防并发冲突（`409`）、`@Transactional` 绑定状态流转与 `ticket_action_log` 审计流水、3 条联合索引（2 万行隔离表 `EXPLAIN` 实测调优）、`LoginUser` + `@AuthenticationPrincipal`、`@Valid` + 统一返回体 `Result<T>`、`RequestIdFilter` + SLF4J MDC 全链路追踪、SpringDoc OpenAPI 3（10 接口 OAS 3.1）与可执行 Fat JAR + 内嵌 Tomcat 线程参数。
- **Redis 缓存、幂等与无状态 JWT 认证**：设备列表与工单详情 Cache-Aside 缓存（`300–360s` 随机 TTL 防雪崩、60s `"NULL"` 空值防穿透、`assign`/`resolve`/`close` 写后主动删缓存）；创建工单 `X-Request-Id` + Redis `setIfAbsent` 防重幂等（`201/409`）；`jjwt-gson 0.12.6` 无状态 JWT 登录 + `JwtAuthenticationFilter` + Redis 登出黑名单（`auth:jwt:blacklist:{jti}` 按剩余有效期设 TTL，实测 `200/401`）。
- **RabbitMQ 异步通知与 SLA 超时告警**：Topic 交换机 + `@TransactionalEventListener(phase = AFTER_COMMIT)` 事务提交后发异步事件（实测 `409` 失败与回滚绝不误发）；15 秒延迟队列 + 死信交换机/死信队列（DLX）实现工单超时未派单 SLA 告警（实测超时触发 `WARN` 告警、及时派单回查触发 `INFO` 通过）；手动 ACK（`channel.basicAck`）+ Redis `messageId`（`mq:notify:` / `mq:sla:`）消费幂等防重。
- **并发验证、压测与一键容器化**：`DatabaseTicketTransactionTest` 5/5 全绿（含 **50 线程 `CountDownLatch` 并发派单乐观锁测试**：严格 1 次成功、49 次版本冲突、`version=1`、`logCount=1`）、`TicketTest` 6/6 全绿；完成本机 20 并发 × 1,000 次缓存对比压测；提供 `Dockerfile` + `docker-compose.yml` 一键编排四容器健康启动（`8081` 端口 Swagger 10 接口实测可用）。

## 项目文档

| 文档 | 说明 |
| --- | --- |
| [需求与开发计划](/learning/project-requirements/) | 三角色业务规则、状态迁移契约与阶段演进记录 |
| [设计与数据约定](/learning/project-design/) | 架构分层、四表结构、权限与乐观锁、Redis/RabbitMQ 设计说明 |
| [运行与验收](/learning/project-verification/) | 历次实测证据、事务回滚、`EXPLAIN` 与压测验收记录 |
| [2026-11-13 全面检查记录](/learning/project-verification/#20-2026-11-13-隔离审查验证) | 早期阶段隔离审查与边界说明 |

学习入口：[路线说明](/learning/start/) · [阶段计划](/learning/schedule/) · [技能清单](/learning/checklists/) · [实际学习进度](/learning/#progress)。本组项目文档记录实现与验收，课程材料记录后续学习安排。

## 系统架构与标准 8 子包职责

根包 `cn.wishbottle.opsticket` 仅保留启动类 `OpsTicketApplication`（启用 `@EnableMethodSecurity`），其余业务按职责清晰分为 8 个子包：

- `config/`：`DemoSecurityConfig`（`BCryptPasswordEncoder`、`STATELESS` `SecurityFilterChain`、Swagger 白名单）、`DatabaseUserDetailsService`、`LoginUser`、`JwtUtil`、`JwtAuthenticationFilter`（校验签名与 Redis 登出黑名单）、`RequestIdFilter`（`OncePerRequestFilter` + MDC `requestId` + `finally` 清理）、`RabbitMqConfig`（声明 Topic 交换机、通知队列、15s 延迟队列与 DLX 死信队列）。
- `controller/`：`AuthController`（`/api/v1/auth/login` 与 `/logout`）、`DeviceController`（`/api/v1/devices`）、`DatabaseTicketController`（`/api/v1/tickets` 增查派解关与日志查询），统一通过 `@AuthenticationPrincipal LoginUser` 获取可信身份并返回 `Result<T>`。
- `service/`：`DatabaseTicketQueryService`（工单详情/分页列表/日志查询及 Redis Cache-Aside）、`DatabaseTicketCommandService`（`@Transactional` 绑定四态流转、`ticket_action_log` 写入、删缓存与 `ApplicationEventPublisher` 领域事件发布）、`DeviceQueryService`（启用设备查询与缓存）、`TicketEventPublisher`（`@TransactionalEventListener(phase = AFTER_COMMIT)` 发送 MQ）、`TicketEventConsumer`（手动 `basicAck` + Redis `messageId` 消费幂等与 SLA 超时回查）。
- `repository/`：`TicketQueryRepository` 与 `TicketWriteRepository` 做读写接口隔离；`DatabaseTicketRepository` 实现读写委托、领域对象组装与事务边界。
- `mapper/`：`TicketMapper`（配合 `mapper/TicketMapper.xml` 实现动态条件分页、自增主键回填与 `expectedVersion` 条件更新）、`DeviceMapper`、`UserMapper`、`TicketActionLogMapper`。
- `domain/`：`Ticket`、`TicketStatus` 与 `TicketSummaryConverter`（通过 `Ticket.restore` 校验状态与处理人不变式）。
- `dto/`：`Result<T>`、`PageResult<T>`、`LoginRequest`、`CreateDatabaseTicketRequest`、`AssignTicketRequest`、`ResolveTicketRequest`、`CloseTicketRequest`、`DeviceItem`、`TicketInsert`、`TicketSummary`、`TicketActionLogItem`、`TicketEventMessage`、`AppUser`。
- `exception/`：`GlobalExceptionHandler` 统一捕获参数校验异常（`MethodArgumentNotValidException`）、不可读请求体、参数类型不匹配、`ResponseStatusException` 与数据库约束冲突，并自动附带 `requestId`。

## 核心 HTTP 接口（全部 10 个接口已通过实测）

| 请求 | 权限与核心行为 | 实测证据 |
| --- | --- | --- |
| `POST /api/v1/auth/login` | 公开；`@Valid LoginRequest` 校验 `app_user` BCrypt 密码，签发含 `jti`/`userId`/`role` 的 JWT | 错密码 `401`（`"用户名或密码错误"`），正确密码 `200` 返回 Bearer Token |
| `POST /api/v1/auth/logout` | 已认证；解析 Bearer Token 取出 `jti` 与剩余有效期，写入 Redis 黑名单 `auth:jwt:blacklist:{jti}` | 登出 `200`，`redis-cli` 可见黑名单 key；旧 Token 复访业务接口返回 `401` |
| `GET /api/v1/devices` | `ADMIN` / `REPORTER` / `ENGINEER`；查询 `enabled = 1` 启用设备，接入 Redis Cache-Aside（`device:enabled:list`，300–360s 随机 TTL） | `reporter_a` `200`（排除停用设备），首次回源写入、二次命中缓存，未登录 `401` |
| `POST /api/v1/tickets` | `REPORTER` / `ADMIN`；从 `LoginUser` 自动取 `reporterId`，结合 `X-Request-Id` + Redis `setIfAbsent`（60s）实现创建幂等防重 | `engineer_a` `403`、`reporter_a` `201` 自动绑 `reporterId=1`、同 `X-Request-Id` 重复提交返回 `409` |
| `GET /api/v1/tickets` | `ADMIN` / `REPORTER` / `ENGINEER`；`TicketMapper.xml` 动态 SQL 支持 `status`/`keyword`/`page`/`size` 组合筛选与 `PageResult<T>` 分页，强制三角色 SQL `WHERE` 隔离并按 `id DESC` 排序 | Bearer Token 访问 `200` 且三角色隔离正常，`page=1&size=2` 返回最新 2 条（`total=5`、`totalPages=3`），`page=0`/`size=101`/`status=INVALID` 均 `400` |
| `GET /api/v1/tickets/{id}` | `ADMIN` / `REPORTER` / `ENGINEER`；接入 Redis Cache-Aside（`ticket:detail:{id}`，300–360s 随机 TTL + 60s `"NULL"` 空值防穿透），三角色归属隔离 | 5 号工单回源→命中、`999999` 命中 60s 空值防穿透、`admin_a`/`reporter_b` `200`、越权 `403`、未知 `404` |
| `POST /api/v1/tickets/{id}/assign` | `ADMIN`；校验 `OPEN`、目标启用工程师与 `expectedVersion`，成功转为 `IN_PROGRESS`、版本 +1、同事务写 `ASSIGN` 日志、删除详情缓存并提交后发 MQ | 6 号工单派单后自动删缓存并回源读出 `IN_PROGRESS v1`，多角色实测 `400`/`403`/`404`/`409`/`200` |
| `POST /api/v1/tickets/{id}/resolve` | `ENGINEER`；校验当前登录工程师为工单指派人、`IN_PROGRESS` 与 `expectedVersion`，成功转为 `RESOLVED`、版本 +1、写 `RESOLVE` 日志并删缓存 | `admin_a` `403`、非指派单 `403`、旧版本 `409`、正确版本 `200` |
| `POST /api/v1/tickets/{id}/close` | `REPORTER`；校验当前登录人为原报障人、`RESOLVED` 与 `expectedVersion`，成功转为 `CLOSED`、版本 +1、写 `CLOSE` 日志并删缓存 | 他人越权 `403`、旧版本 `409`、正确版本 `200`（真实 MySQL 跑通四态闭环） |
| `GET /api/v1/tickets/{id}/logs` | `ADMIN` / `REPORTER` / `ENGINEER`；三角色归属隔离返回按时间排序的审计流水 | `admin_a` `200`、指派工程师 `200`、非本人报障人 `403`、非指派工程师 `403` |

## 实测验证与性能数据

- **自动化测试（全部通过）**：
  - `TicketTest`（6/6 通过）：领域对象标题长度、空白与状态不变式边界验证；
  - `audit/DatabaseTicketTransactionTest`（5/5 通过）：基于隔离 H2 与真实 MyBatis Mapper 验证创建事务回滚、写审计日志外键失败触发 `UPDATE ticket` 自动回滚，以及 **50 线程 `CountDownLatch` + `AtomicInteger` 并发派单乐观锁测试**（严格验证 1 次成功、49 次版本冲突、`version=1`、`logCount=1`）。
- **MySQL 联合索引 `EXPLAIN` 实测**：在 20,000 行隔离测试表上对比加联合索引前后执行计划，`WHERE reporter_id = ? AND status = ? ORDER BY id DESC` 从 `type=index, possible_keys=NULL, filtered=1` 优化为 `type=ref, key=idx_bench_reporter_status_id, ref=const,const, filtered=100`；正式库 `ticket` 表已建立 `idx_ticket_reporter_status_id`、`idx_ticket_assignee_status_id`、`idx_ticket_status_id` 3 条联合索引。
- **本机缓存压测对比**：20 并发 × 1,000 次请求 `GET /api/v1/tickets/5`，开启 Redis Cache-Aside 为 **`2246.8 req/s` / 平均 `8.48 ms`（P95 `16.04 ms` / P99 `21.01 ms`）**，直查 MySQL 为 **`2143.8 req/s` / 平均 `8.86 ms`（P95 `17.63 ms` / P99 `23.05 ms`）**；本机单表主键热数据已常驻 InnoDB Buffer Pool，故单机点查 QPS 差距约 5%，缓存的核心生产价值在于高并发复杂查询场景下削减 DB 读压、保护数据库并防穿透/雪崩。

## 快速启动

### 方式一：Docker Compose 一键编排（推荐）

需要本机已安装 JDK 21、Maven 与 Docker Desktop：

```bash
# 1. 打可执行 Fat JAR（约 35 MB）
mvn -DskipTests package

# 2. 一键启动 MySQL 8.4（自动执行 sql/01_schema.sql）+ Redis 7 + RabbitMQ 3 + Java 应用
docker compose up -d --build

# 3. 查看四容器健康状态
docker compose ps
```

- 在线接口文档（Swagger UI / OAS 3.1）：`http://127.0.0.1:8081/swagger-ui/index.html`
- RabbitMQ 管理台：`http://127.0.0.1:15672`（演示默认账号/密码可通过环境变量 `OPS_TICKET_MQ_USERNAME` / `OPS_TICKET_MQ_PASSWORD` 覆盖）
- 停止并清理容器：`docker compose down`

### 方式二：本机直接运行与测试

本机运行需先启动 MySQL 8.4（库名 `ops_ticket_dev`，执行 `sql/01_schema.sql`）、Redis 7 与 RabbitMQ 3，并通过环境变量注入凭据（源码与配置文件不含个人真实密码）：

| 环境变量 | 用途 | 默认值说明 |
| --- | --- | --- |
| `OPS_TICKET_DB_PASSWORD` | 本机 MySQL 连接密码 | 本机运行必填；Docker Compose 默认仅作本地演示 `ops123456` |
| `OPS_TICKET_JWT_SECRET` | JWT HMAC 签名密钥（≥ 32 字节） | 未设置时使用开发占位密钥，生产务必替换 |
| `OPS_TICKET_MQ_USERNAME` / `OPS_TICKET_MQ_PASSWORD` | RabbitMQ 认证账号与密码 | 未设置时默认本地演示账号 `ops` / `ops123456` |

```bash
# 运行自动化测试（JUnit 11 项，含 50 线程并发派单与外键回滚测试）
mvn clean test

# 本机启动应用（默认端口 8080，Swagger 地址 http://127.0.0.1:8080/swagger-ui/index.html）
mvn spring-boot:run
```

## 目录结构

```text
JavaProject/
├── pom.xml
├── Dockerfile                                    # eclipse-temurin:21-jre 容器镜像
├── docker-compose.yml                            # MySQL 8.4 + Redis 7 + RabbitMQ 3 + App 一键编排
├── README.md
├── docs/                                         # 需求、设计、验收与审查记录
├── sql/                                          # 四表建表脚本（01_schema.sql）与练习 SQL
└── src/
    ├── main/
    │   ├── java/cn/wishbottle/opsticket/
    │   │   ├── OpsTicketApplication.java         # Spring Boot 启动入口
    │   │   ├── config/                           # Security、JWT、Redis、RabbitMQ、RequestId MDC
    │   │   ├── controller/                       # Auth / Device / Ticket REST 接口
    │   │   ├── domain/                           # Ticket、TicketStatus、领域转换器
    │   │   ├── dto/                              # Result、PageResult、请求/事件 DTO
    │   │   ├── exception/                        # GlobalExceptionHandler 全局异常处理
    │   │   ├── mapper/                           # MyBatis Mapper 接口
    │   │   ├── repository/                       # 读写仓库接口与实现
    │   │   └── service/                          # 查询/命令服务、缓存与 MQ 发布/消费
    │   └── resources/
    │       ├── application.properties            # 环境配置、Tomcat 线程参数、Redis/MQ 参数
    │       └── mapper/TicketMapper.xml           # 动态筛选分页 SQL
    └── test/java/
        ├── audit/DatabaseTicketTransactionTest.java  # 事务回滚与 50 线程并发派单测试（5 项）
        └── cn/wishbottle/opsticket/TicketTest.java   # 领域规则单元测试（6 项）
```

## 项目演进里程碑与二期规划

| 阶段 | 核心内容 | 状态 |
| --- | --- | --- |
| **A1 后端业务闭环** | 四表建模、MyBatis 映射、四态闭环与标准 8 子包分层 | ✅ 已通关 |
| **A2 工程规范收口** | `/api/v1` 收口、动态分页、3 条联合索引 `EXPLAIN`、`LoginUser`/`@Valid`/`Result<T>`、OpenAPI 3、SLF4J + MDC、Fat JAR 与 Tomcat 参数 | ✅ 已通关 |
| **M1 Redis 缓存与幂等** | Spring Data Redis、Cache-Aside（随机 TTL + 空值防穿透 + 写后删缓存）、`X-Request-Id` SETNX 幂等、无状态 JWT + Redis 登出黑名单、缓存对比压测 | ✅ 已通关 |
| **M2 RabbitMQ 异步与死信** | `AFTER_COMMIT` 异步通知解耦、15s TTL + DLX 死信 SLA 超时告警、Confirm/Return + 手动 ACK + Redis `messageId` 消费幂等 | ✅ 已通关 |
| **并发测试与容器编排** | 50 线程并发派单测试（5/5 全绿）、`Dockerfile` + `docker-compose.yml` 四容器健康编排与本地 Git 清理存档 | ✅ 已通关 |
| **二期后置演进（规划）** | 按设备/工单/通知/AI 域演进微服务架构设计（`O01`）；独立新建 **Python（FastAPI + LangGraph）Agent 服务**复用本项目 OpenAPI / JWT / Redis / RabbitMQ（`O02–O04`） | ⏳ 后置扩展 |
