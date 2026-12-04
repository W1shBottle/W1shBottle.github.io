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

围绕“设备报修 → 派单 → 处理 → 验收”持续演进的 **纯 Java 后端实战项目**（Spring Boot + MyBatis + MySQL，规划接入 Redis 与 RabbitMQ）。项目已完成从早期内存/文件控制台原型向真实数据库 Web 后端的完整切换，并清理旧文件仓库与控制台演示代码，按标准 Spring Boot 8 子包组织。

文档核对日期：2026-12-04。**纯 Java 后端 4 大里程碑（A1 / A2 / M1 Redis / M2 RabbitMQ / 并发测试与 Docker Compose 交付）已全线通关收官**：
- **业务与工程规范**：真实 MySQL 四态闭环、标准 8 子包分层、`TicketMapper.xml` 动态分页、3 条联合索引（2 万行隔离表 `EXPLAIN` 实测）、`LoginUser` + `@AuthenticationPrincipal`、`@Valid` + `Result<T>`、`RequestIdFilter` + SLF4J MDC、SpringDoc OpenAPI 3（10 接口 OAS 3.1）与可执行 Fat JAR + Tomcat 参数。
- **Redis 与无状态认证**：设备/工单详情 Cache-Aside（随机 TTL 防雪崩、60s `"NULL"` 空值防穿透、`assign`/`resolve`/`close` 写后删缓存）、创建工单 `X-Request-Id` SETNX 防重幂等（`201/409`）、JWT 无状态登录 + `JwtAuthenticationFilter` + Redis 登出黑名单（`200/401`），并完成本机 20 并发 × 1,000 次缓存对比压测（`2246.8` vs `2143.8 req/s`）。
- **RabbitMQ 异步与延迟告警**：`AFTER_COMMIT` 事务提交后发 Topic 事件（409 失败不误发）、TTL + 死信交换机（DLX）15 秒未派单 SLA 超时告警、手动 ACK（`channel.basicAck`）+ Redis `messageId` 消费幂等。
- **并发验证与容器编排**：`DatabaseTicketTransactionTest` 5/5 全绿（含 50 线程并发派单乐观锁测试：严格 1 成功、49 冲突、`version=1`、`logCount=1`）、`TicketTest` 6/6 全绿；提供 `Dockerfile` + `docker-compose.yml` 一键拉起 MySQL 8.4 + Redis 7 + RabbitMQ 3 + Java 应用四容器（`8081` 端口实测 10 接口 Swagger 与 `down` 清理通过）。

## 项目文档

| 文档 | 解决的问题 |
| --- | --- |
| [需求与开发计划](/learning/project-requirements/) | 业务规则、已实现功能、第 14–17 周计划与二期边界 |
| [设计与数据约定](/learning/project-design/) | 标准 8 子包结构、四表模型、权限与乐观锁、Redis/RabbitMQ 演进设计 |
| [运行与验收](/learning/project-verification/) | 环境、运行命令、历次实测证据与验收边界 |
| [2026-11-13 全面检查记录](/learning/project-verification/#20-2026-11-13-隔离审查验证) | 阶段隔离审查、修复与历史边界说明 |

学习入口：[路线说明](/learning/start/) · [阶段计划](/learning/schedule/) · [技能清单](/learning/checklists/) · [实际学习进度](/learning/#progress)。本组项目文档记录实现与验收，课程材料记录后续学习安排。

## 当前功能与标准 8 子包职责

根包 `cn.wishbottle.opsticket` 仅保留启动类 `OpsTicketApplication`（启用 `@EnableMethodSecurity`），其余业务按职责分为 8 个子包：

- `config/`：`DemoSecurityConfig`（`PasswordEncoder` + `SecurityFilterChain`）、`DatabaseUserDetailsService`（实现 `UserDetailsService`，读取 MySQL `app_user` 表完成 BCrypt 登录认证）。
- `controller/`：`DatabaseTicketController` 承接查询、创建、派单、解决、验收关闭与日志查询接口，并从 `Authentication` 读取可信操作人身份（第 14 周计划收口为 `/api/v1/tickets` 并进一步瘦身）。
- `service/`：`DatabaseTicketQueryService` 负责工单与流水查询编排；`DatabaseTicketCommandService` 负责参数校验、委托写仓库，并在 `assign`/`resolve`/`close` 上用 `@Transactional` 绑定工单更新与写审计日志。
- `repository/`：`TicketQueryRepository` 与 `TicketWriteRepository` 做读写接口隔离；`DatabaseTicketRepository` 实现读写委托、领域对象组装及 `create` 事务边界。
- `mapper/`：`TicketMapper`（创建自增主键回填、摘要查询、带 `expectedVersion` 乐观锁条件更新的 `assign`/`resolve`/`close`）、`UserMapper`（按用户名查 `AppUser`）、`TicketActionLogMapper`（审计流水写入与按工单查询）。
- `domain/`：`Ticket`、`TicketStatus` 与 `TicketSummaryConverter`（通过 `Ticket.restore` 校验状态与处理人组合规则）。
- `dto/`：`CreateDatabaseTicketRequest`、`AssignTicketRequest`、`ResolveTicketRequest`、`CloseTicketRequest`、`TicketInsert`、`TicketSummary`、`TicketActionLogItem`、`AppUser`、`ErrorResponse`。
- `exception/`：`GlobalExceptionHandler` 统一处理不可读请求体（400）、参数类型不匹配（400）、`ResponseStatusException`（保留原状态码）及数据库约束冲突（400）。

## 当前已接通的 HTTP 接口（截至 2026-12-04）

| 请求 | 权限与核心行为 | 实测证据 |
| --- | --- | --- |
| `POST /api/v1/auth/login` | 公开；`@Valid LoginRequest` 校验 `app_user` BCrypt 密码，成功签发含 `jti`/`userId`/`role` 的 JWT | 错密码 401（`"用户名或密码错误"`），正确密码 200 返回 Bearer Token |
| `POST /api/v1/auth/logout` | 已认证；解析 Bearer Token 取出 `jti` 与剩余有效期，写入 Redis 黑名单 `auth:jwt:blacklist:{jti}` | 登出 200，`redis-cli` 可见黑名单 key；旧 Token 复访业务接口返回 401 |
| `GET /api/v1/devices` | `ADMIN` / `REPORTER` / `ENGINEER`；查询 `enabled = 1` 的启用设备列表，接入 Redis Cache-Aside（`device:enabled:list`，300–360s 随机 TTL） | `reporter_a` 200（仅 2 号空调、3 号打印机），首次回源写入、二次命中缓存，未登录 401 |
| `POST /api/v1/tickets` | `REPORTER` / `ADMIN`；从 `LoginUser` 自动取 `reporterId`，结合 `X-Request-Id` + Redis `setIfAbsent`（60s）实现创建幂等防重 | `engineer_a` 403、`reporter_a` 201 自动绑 `reporterId=1`、同 `X-Request-Id` 重复提交返回 409 |
| `GET /api/v1/tickets` | `ADMIN` / `REPORTER` / `ENGINEER`；`TicketMapper.xml` 动态 SQL 支持 `status`/`keyword`/`page`/`size` 组合筛选与 `PageResult<T>` 分页，强制三角色 SQL `WHERE` 隔离并按 `id DESC` 排序 | Bearer Token 访问 200 且三角色隔离正常，`page=1&size=2` 返回最新 2 条（`total=5`、`totalPages=3`），`page=0`/`size=101`/`status=INVALID` 均 400 |
| `GET /api/v1/tickets/{id}` | `ADMIN` / `REPORTER` / `ENGINEER`；接入 Redis Cache-Aside（`ticket:detail:{id}`，300–360s 随机 TTL + 60s `"NULL"` 空值防穿透），三角色归属隔离 | 5 号工单回源→命中、`999999` 命中 60s 空值防穿透、`admin_a`/`reporter_b` 200、越权 403、未知 404 |
| `POST /api/v1/tickets/{id}/assign` | `ADMIN`；校验 `OPEN`、目标启用工程师与 `expectedVersion`，成功转为 `IN_PROGRESS`、版本 +1、同事务写 `ASSIGN` 日志并删除详情缓存 | 6 号工单派单后自动删缓存并回源读出 `IN_PROGRESS v1`，4/5 号单实测 400/403/404/409/200 |
| `POST /api/v1/tickets/{id}/resolve` | `ENGINEER`；校验当前登录工程师为工单指派人、`IN_PROGRESS` 与 `expectedVersion`，成功转为 `RESOLVED`、版本 +1、写 `RESOLVE` 日志并删除详情缓存 | `admin_a` 403、非指派单 403、旧版本 409、正确版本 200 |
| `POST /api/v1/tickets/{id}/close` | `REPORTER`；校验当前登录人为原报障人、`RESOLVED` 与 `expectedVersion`，成功转为 `CLOSED`、版本 +1、写 `CLOSE` 日志并删除详情缓存 | 他人越权 403、旧版本 409、正确版本 200（真实 MySQL 跑通四态闭环） |
| `GET /api/v1/tickets/{id}/logs` | `ADMIN` / `REPORTER` / `ENGINEER`；三角色归属隔离返回按时间排序的审计流水 | `admin_a` 200、指派工程师 200、非本人报障人 403、非指派工程师 403 |

> 注：早期无权限调试读接口（`/title`、`/{id}/domain`、`/api/db/domain/tickets`）已于 2026-11-28 清理下线。

## 环境与运行

- **核心技术栈**：JDK 21、Maven、Spring Boot 4.1.2、MyBatis Spring Boot Starter 4.1.0、Spring Security、MySQL 8.4.13 LTS（Connector/J 26.10.0）、H2（仅 `test` 作用域用于隔离事务/HTTP 测试）。
- **数据库配置**：本机练习库 `ops_ticket_dev`，密码通过环境变量 `OPS_TICKET_DB_PASSWORD` 注入（不写入源码或公开文档）。四张表建表语句维护在 `sql/01_schema.sql`（`device`、`app_user`、`ticket`、`ticket_action_log`）。
- **构建与测试**：

```powershell
mvn clean test
mvn compile
```

在 IDEA 中使用 JDK 21 运行 `cn.wishbottle.opsticket.OpsTicketApplication`（默认端口 8080，在线接口文档访问 `http://127.0.0.1:8080/swagger-ui/index.html`）。`pom.xml` 已接入 `spring-boot-maven-plugin`，执行 `mvn package` 可打出包含内嵌 Tomcat 的可执行 Fat JAR（约 35.42 MB），并在 `application.properties` 显式配置了 Tomcat 线程池与连接队列参数。

### 自动化测试现状

- `TicketTest`（6 项）：领域对象标题校验与边界。
- `audit/DatabaseTicketTransactionTest`（4 项）：基于隔离 H2 与真实 MyBatis Mapper 验证创建事务回滚及 `assignRollsBackWhenActionLogInsertFails`（外键失败触发 `UPDATE ticket` 自动回滚）。
- `DatabaseTicketHttpTest`：基于 H2 的只读 HTTP 集成验证。
- 真实 MySQL 测试库的多线程并发派单测试与权限回归测试列入第 17 周补齐项。

## 目录结构

```text
JavaProject/
├── pom.xml
├── README.md
├── tickets.http                                  # 手动 HTTP 验收请求
├── docs/                                         # 需求、设计、验收与审查记录
├── sql/                                          # 四表结构与练习 SQL
└── src/
    ├── main/
    │   ├── java/cn/wishbottle/opsticket/
    │   │   ├── OpsTicketApplication.java         # Spring Boot 启动入口
    │   │   ├── config/                           # Spring Security 与数据库认证
    │   │   ├── controller/                       # HTTP 接口入口
    │   │   ├── domain/                           # Ticket、TicketStatus、领域转换器
    │   │   ├── dto/                              # 请求/响应/插入/审计 DTO
    │   │   ├── exception/                        # GlobalExceptionHandler
    │   │   ├── mapper/                           # MyBatis Mapper（工单/用户/审计日志）
    │   │   ├── repository/                       # 读写仓库接口与实现
    │   │   └── service/                          # 查询与命令服务（@Transactional）
    │   └── resources/application.properties
    └── test/java/                                # JUnit、H2 事务/HTTP 测试与历史 Demo
```

## 已知限制（当前待收口项）

- 早期无鉴权 `/api/db` 路径的 `DatabaseTicketHttpTest` 在启用 JWT 无状态认证后按预期返回 `401`，后续按需迁移为 `/api/v1` JWT 集成测试或标注跳过；真实 MySQL 独立测试库回归按需补齐。
- 二期独立 Python（FastAPI + LangGraph）Agent 服务（`O02–O04`）与微服务拆分落地（`O01`）列为后置扩展，不阻挡当前纯 Java 后端完整交付。

## 学习进度与下一步（2026-11-28 更新）

2026-11-28 路线定稿：统一按 **第 1–17 周** 编号推进纯 Java 后端（Spring Boot + MyBatis + MySQL + Redis + RabbitMQ），放弃 Spring AI，不再在 Java 侧编写大模型调用与重度离线评测；AI / Agent 能力留待二期直接以独立 **Python（FastAPI + LangGraph）** 服务对接本项目。

| 阶段 | 统一周次 | 亲手交付 | 达标证据 |
| --- | --- | --- | --- |
| A1 后端业务闭环 | 第 1–13 周（已走完主体） | 四表建模、MyBatis 映射、四态闭环与标准 8 子包分层 | 真实 MySQL 4 号/5 号工单跑通全链路与 400/404/409 分支 |
| A2 工程规范收口（当前） | 第 14 周 | 收口 `/api/v1/tickets` 列表三角色隔离分页与 `/api/v1/devices`、联合索引 `EXPLAIN`、`@Valid` + `LoginUser` + `Result<T>`、OpenAPI 文档、SLF4J + MDC、Fat JAR 与 Tomcat 参数 | 多角色列表权限与动态分页实测、1–5 万条造数 `EXPLAIN`、在线接口文档可调用、`java -jar` 正常启动 |
| M1 Redis 缓存与幂等（R01–R04） | 第 15 周 | Spring Data Redis 接入、JWT + Redis 登录态/黑名单、设备与工单 Cache-Aside（防穿透/雪崩/删缓存）、`X-Request-Id` 防重幂等与限流、分布式锁对比 | 缓存命中/回源/失效与防穿透实测、重复创建拦截、JWT 登出生效 |
| M2 RabbitMQ 异步与死信（M01–M04） | 第 16 周 | Spring AMQP 接入、`AFTER_COMMIT` 状态变更异步通知、TTL + 死信队列（DLX）工单超时未派单告警、Publisher Confirm + 手动 ACK + `messageId` 消费幂等 | 事务回滚不误发消息、超时工单自动写入升级告警日志、重复消息幂等去重 |
| 并发测试、部署与压测交付 | 第 17 周 | 真实 MySQL 隔离回滚与多线程并发派单测试、Docker Compose 一键编排与 Linux 排错、缓存前后压测对比、《架构与接口设计文档》（含微服务演进方案） | 多线程并发派单仅 1 次成功其余 409、一键拉起全套服务与真实压测记录 |
| 二期独立 Python Agent（后置 O02–O04） | 二期按需 | 另起独立 `ops-agent-py`（FastAPI + LangGraph），复用本项目 OpenAPI / JWT / 乐观锁 / Redis / RabbitMQ | 不阻挡纯 Java 后端交付，二期完成后形成双栈能力 |

**项目收官与下一步**：纯 Java 后端 4 大里程碑已全部落地并实测通过，支持执行 `mvn -DskipTests package` + `docker compose up -d --build` 在 `http://127.0.0.1:8081/swagger-ui/index.html` 一键启动全套服务；接下来转入力扣 Hot 100、核心八股复盘与实习面试表达准备。
