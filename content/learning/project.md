{
  "title": "设备运维工单平台项目说明",
  "description": "纯 Java / Spring Boot / MyBatis / MySQL / Redis / RabbitMQ 设备运维工单后端：A1 业务闭环、A2 工程化、M1 Redis、M2 RabbitMQ 与二期 Python Agent 预留。",
  "date": "2026-10-12T12:00:00+08:00",
  "weight": 15,
  "group": "start",
  "draft": false,
  "lastmod": "2026-12-16T00:00:00+08:00"
}

> **2026-12-16 归档说明**：本项目纯 Java 后端主体已于 2026-12-04 收官并开源至 GitHub（`ops-ticket-backend`）；现阶段重心已切换为**考研复习备考**，本页作为项目归档说明留存，具体代码现状与验收记录请配合[项目文档](/learning/project-docs/)和[学习时间线](/learning/#progress)阅读。

更新于 2026-12-04。项目统一采用 **Java 21 / Spring Boot 4.1.2 / MyBatis 4.1.0 / MySQL 8.4 / Redis / RabbitMQ**，专注打造贴近设备/工业软件与互联网后台真实场景的纯 Java 后端系统；不采用 Spring AI，AI / Agent 能力留待二期以独立 **Python（FastAPI + LangGraph）** 服务对接本项目。

## 归档实测成果（2026-12-04 纯 Java 后端收官 · 2026-12-16 归档）

- **A1 核心业务 & A2 工程化（里程碑 1 已通关）**：真实 MySQL 四态闭环、标准 8 子包分层、3 条联合索引 `EXPLAIN` 实测、`LoginUser` + `@AuthenticationPrincipal`、`@Valid`、`Result<T>`、`RequestIdFilter` + MDC、SpringDoc OpenAPI 3 在线文档（10 接口）、可执行 Fat JAR 与内嵌 Tomcat 参数、`TicketMapper.xml` 动态分页、`GET /api/v1/devices`、`expectedVersion` 乐观锁（`409`）与审计日志事务回滚均已实测通过。
- **M1 Redis 缓存与幂等（里程碑 2 已通关）**：设备列表与工单详情 Cache-Aside（随机 TTL + 60s `"NULL"` 防穿透 + 写后删缓存）、创建工单 `X-Request-Id` SETNX 防重幂等（`201/409`）、JWT 无状态登录 + Redis 登出黑名单（`200/401`），并完成 20 并发×1000 次本机缓存对比压测（`2246.8` vs `2143.8 req/s`）。
- **M2 RabbitMQ 与容器化交付（里程碑 3 & 4 已通关）**：`@TransactionalEventListener(phase = AFTER_COMMIT)` 异步通知、TTL+DLX 15 秒未派单 SLA 超时告警（9 号单超时告警 / 10 号单及时派单检查通过）、手动 ACK + Redis `messageId` 消费幂等、50 线程并发派单乐观锁测试（5/5 全绿）以及 `Dockerfile` + `docker-compose.yml` 四容器一键编排实测全部通过；二期独立 Python Agent 留待后续扩展。

## 目标与阶段

**A1（数据库与 HTTP 闭环）→ A2（工程规范与交付）→ M1（Redis 缓存与幂等 R01–R04）→ M2（RabbitMQ 异步解耦与死信 M01–M04）→ 二期后置（微服务拆分设计 O01 / 独立 Python Agent O02–O04）。**

| 阶段 | 亲手交付 | 达标证据 |
| --- | --- | --- |
| A1 后端业务闭环（✅ 已通关） | MySQL 建表、MyBatis 映射、创建/查询/派单/解决/关闭四态接口与规范分层、联合索引 `EXPLAIN` | 真实 MySQL 跑通四态流转与 400/404/409 分支，完成 2 万行联合索引 `EXPLAIN` 实测 |
| A2 工程规范与交付（✅ 已通关） | 三角色列表隔离分页、`@Valid` + `LoginUser` + `Result<T>`、OpenAPI 3（10 接口）、SLF4J + MDC、Fat JAR / Tomcat 参数、50 线程并发测试与 Docker Compose 编排 | 多角色 `200/401/403/409`、并发派单 1 成功 49 冲突、Swagger 10 接口与四容器一键启动全实测通过 |
| M1 Redis 缓存与幂等（✅ 已通关） | 无状态 JWT + Redis 登出黑名单、设备/工单 Cache-Aside（防穿透/雪崩/删缓存）、`X-Request-Id` 防重幂等、20 并发压测对比 | 命中/失效/防穿透/幂等拦截与 `2246.8` vs `2143.8 req/s` 压测归因全实测 |
| M2 RabbitMQ 异步与死信（✅ 已通关） | `AFTER_COMMIT` 异步通知、15s TTL + 死信队列（DLX）超时未派单告警、Confirm + 手动 `basicAck` + Redis `messageId` 消费幂等 | 事务回滚不误发、超时告警/及时派单忽略与重复投递幂等去重全实测 |
| O 二期后置扩展（O01–O04） | 微服务演进拆分设计文档；独立 `ops-agent-py`（Python + FastAPI + LangGraph）服务对接本项目 | 不阻挡纯 Java 后端求职冲刺，后续直接复用 OpenAPI / JWT / Redis / RabbitMQ 形成跨语言闭环 |

## 第一版业务边界

设备来自虚构园区/实验室/工业检测终端记录，无真实硬件连接。只保留三种角色：

| 角色 | 首版职责 | 不可越过的边界 |
| --- | --- | --- |
| REPORTER 报修人 | 选启用设备、创建、查自己的工单与日志、验收关闭 | 不能冒充别人报修、查询别人记录或自行派单 |
| ENGINEER 工程师 | 查分给自己的工单与日志、提交处理结果 | 不能处理别人名下工单或代报修人验收 |
| ADMIN 管理员 | 查询全部工单与日志、给 OPEN 工单指定启用工程师 | 不能随意跳状态或代报修人验收 |

流程为 `OPEN → IN_PROGRESS → RESOLVED → CLOSED`。数据库包含 `device`、`app_user`、`ticket` 与 `ticket_action_log` 四张核心表（后续按需补通知/告警记录表）；状态更新与写审计日志在同一 `@Transactional` 事务内执行，状态变更通过前置状态与 `expectedVersion` 乐观锁保护。

具体实现与验收细节见[项目文档](/learning/project-docs/)、[需求](/learning/project-requirements/)、[设计](/learning/project-design/)、[验收](/learning/project-verification/)。

## 中间件与二期 Python Agent 衔接边界

1. **Redis**：服务于高频设备/工单读缓存、JWT 登录态/黑名单、创建工单 `X-Request-Id` 防重幂等；二期启动 Python Agent 时可直接复用同一套 Redis 承载 Agent 会话记忆与结果缓存。
2. **RabbitMQ**：服务于工单状态变更 `AFTER_COMMIT` 异步通知解耦与 TTL + DLX 工单 SLA 超时升级告警；二期启动 Python Agent 时可直接订阅同一工单事件队列触发异步分诊，无需改动 Java 核心业务代码。
3. **权限与安全护栏**：所有工单读写均受 Spring Security + 三角色归属隔离 + `expectedVersion` 乐观锁保护，为后续任何外部服务或 Agent 调用提供天然防越权、防覆盖底线。

## 技术与学习方式

沿用 **Java 21 / Spring Boot 4.1.2 / MyBatis 4.1.0 / MySQL 8.4.13**，通过 Docker Compose 统一编排 **Redis** 与 **RabbitMQ**。将“AI 辅助编程”和“项目本身能力”严格分开记录；采用里程碑驱动（不设固定每日时长），按最小可验证任务推进，完整阶段与求职冲刺安排见[阶段学习计划](/learning/schedule/)。
