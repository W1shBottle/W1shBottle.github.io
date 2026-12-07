{
  "title": "设备运维工单项目文档",
  "description": "纯 Java 后端（Spring Boot + MyBatis + MySQL + Redis + RabbitMQ）当前实现、接口与第 1–17 周统一进度。",
  "date": "2026-10-21T00:00:00+08:00",
  "lastmod": "2026-12-05T00:00:00+08:00",
  "weight": 160,
  "group": "project-docs",
  "draft": false
}

> 本组文档对应项目当前实现，与[总体规划](/learning/project/)配合阅读。后续功能以各页的实现状态为准。

面向园区与实验室设备运维场景的 Java 后端服务，围绕 **报修 → 派单 → 处理 → 验收关闭** 四态工单闭环构建，完整覆盖 RBAC 资源归属隔离、乐观锁并发控制、事务审计回滚、Redis 缓存与幂等、无状态 JWT 认证、RabbitMQ 异步事件与死信延迟告警，以及 Docker Compose 容器化部署。

## 核心特性

- **四态业务闭环与数据安全**：支持 `REPORTER` / `ENGINEER` / `ADMIN` 三角色权限模型与 SQL 级数据归属隔离；状态流转（`OPEN → IN_PROGRESS → RESOLVED → CLOSED`）通过 `expectedVersion` 乐观锁防止并发覆盖（冲突返回 `409`），并与 `ticket_action_log` 审计流水绑定在同一 `@Transactional` 事务内。
- **Redis 缓存、防重幂等与无状态认证**：
  - 设备列表与工单详情采用 **Cache-Aside** 模式，配置 `300–360s` 随机 TTL 防雪崩、`60s` `"NULL"` 空值缓存防穿透，写操作完成后主动删除详情缓存；
  - 工单创建通过 `X-Request-Id` + Redis `SETNX` 实现请求防重幂等；
  - 基于 `jjwt` 实现无状态 JWT 认证，登出时按 Token 剩余有效期写入 Redis 黑名单（`auth:jwt:blacklist:{jti}`）实现即时失效。
- **RabbitMQ 异步解耦与 SLA 超时告警**：
  - 使用 `ApplicationEventPublisher` + `@TransactionalEventListener(phase = AFTER_COMMIT)` 保证仅在数据库事务提交后投递 Topic 事件，杜绝事务回滚误发消息；
  - 基于 **TTL 延迟队列 + 死信交换机（DLX）** 实现工单超时未派单 SLA 自动检测与告警；
  - 生产端开启 Publisher Confirm / Return，消费端采用手动 ACK（`channel.basicAck`）并结合 Redis `messageId` 实现消费幂等。
- **工程规范与可观测性**：标准 8 子包分层架构、MyBatis XML 动态条件分页、针对高频查询的联合索引优化、`@Valid` 请求校验与统一响应体 `Result<T>`、`OncePerRequestFilter` 注入 SLF4J MDC `requestId` 链路日志（`finally` 清理防线程池串台）、SpringDoc OpenAPI 3（OAS 3.1）在线文档与内嵌 Tomcat 线程参数配置。

## 技术栈

| 分类 | 技术选型 |
| --- | --- |
| 运行时与框架 | Java 21、Spring Boot 4.1.2、Spring MVC、Spring Security、Maven |
| 持久层与数据库 | MyBatis Spring Boot Starter 4.1.0、MySQL 8.4 LTS、H2（测试隔离） |
| 缓存与消息队列 | Redis 7（Spring Data Redis）、RabbitMQ 3（Spring AMQP） |
| 认证、文档与观测 | JJWT 0.12.6、Bean Validation、SpringDoc OpenAPI 3、SLF4J + MDC |
| 测试与部署 | JUnit 5、Fat JAR、Dockerfile、Docker Compose |

## 核心 API 概览

所有接口均返回统一结构 `Result<T>(code, message, data, requestId)`，完整契约可在启动后访问 `/swagger-ui/index.html` 查看。

| 方法与路径 | 访问权限 | 说明 |
| --- | --- | --- |
| `POST /api/v1/auth/login` | 公开 | 校验用户名与 BCrypt 密码，签发包含 `jti` / `userId` / `role` 的 Bearer JWT |
| `POST /api/v1/auth/logout` | 已认证 | 解析当前 Token 并将 `jti` 按剩余有效期写入 Redis 登出黑名单 |
| `GET /api/v1/devices` | 全角色 | 查询已启用设备列表（接入 Redis Cache-Aside 随机 TTL 缓存） |
| `POST /api/v1/tickets` | `REPORTER` / `ADMIN` | 从登录主体绑定报修人并创建工单，支持 `X-Request-Id` Redis SETNX 幂等防重 |
| `GET /api/v1/tickets` | 全角色 | MyBatis XML 动态条件筛选（`status` / `keyword`）与分页，强制三角色数据归属隔离 |
| `GET /api/v1/tickets/{id}` | 全角色 | 查询工单详情（归属校验 + Redis Cache-Aside 随机 TTL 与空值防穿透） |
| `POST /api/v1/tickets/{id}/assign` | `ADMIN` | 校验 `OPEN` 状态、启用工程师与 `expectedVersion`，更新为 `IN_PROGRESS`、写日志、删缓存并提交后发 MQ |
| `POST /api/v1/tickets/{id}/resolve` | `ENGINEER` | 校验指派归属与 `expectedVersion`，更新为 `RESOLVED`、写日志并删缓存 |
| `POST /api/v1/tickets/{id}/close` | `REPORTER` | 校验原报修人归属与 `expectedVersion`，更新为 `CLOSED`、写日志并删缓存 |
| `GET /api/v1/tickets/{id}/logs` | 全角色 | 按归属权限查询指定工单的完整操作审计流水 |

## 测试与性能基准

- **自动化测试（11/11 通过）**：
  - `TicketTest`（6 项）：领域对象标题合法性、状态与处理人不变式校验；
  - `DatabaseTicketTransactionTest`（5 项）：基于隔离 H2 与真实 MyBatis Mapper 验证创建事务回滚、审计日志外键约束失败触发工单状态自动回滚，以及 **50 线程 `CountDownLatch` 并发派单乐观锁竞争测试**（严格 1 次成功、49 次版本冲突、`version = 1`、`logCount = 1`）。
- **MySQL 联合索引执行计划验证**：
  - 在 `ticket` 表建立 `idx_ticket_reporter_status_id`、`idx_ticket_assignee_status_id`、`idx_ticket_status_id` 3 条联合索引；
  - 基于 20,000 行隔离基准表执行 `EXPLAIN` 验证高频列表查询（`WHERE reporter_id = ? AND status = ? ORDER BY id DESC`），执行计划由 `type=index, possible_keys=NULL, filtered=1` 优化为 `type=ref, key=idx_bench_reporter_status_id, ref=const,const, filtered=100`。
- **缓存读写基准对比**：
  - 本机 20 并发 × 1,000 次请求 `GET /api/v1/tickets/{id}`：开启 Redis Cache-Aside 吞吐量为 **`2246.8 req/s`**（平均 `8.48 ms`，P95 `16.04 ms`，P99 `21.01 ms`），直查 MySQL 为 **`2143.8 req/s`**（平均 `8.86 ms`，P95 `17.63 ms`，P99 `23.05 ms`）；
  - 本机单表主键热数据常驻 InnoDB Buffer Pool，故单机点查 QPS 差距约 5%；在生产复杂查询与高并发写入争抢场景下，缓存层主要承担削减数据库读压、防穿透/防雪崩及护库职责。

## 快速开始

### 方式一：Docker Compose 一键启动（推荐）

前置依赖：JDK 21、Maven、Docker。

```bash
# 1. 构建可执行 Fat JAR
mvn -DskipTests package

# 2. 启动 MySQL 8.4（自动初始化 sql/01_schema.sql）+ Redis 7 + RabbitMQ 3 + 应用服务
docker compose up -d --build

# 3. 检查容器健康状态
docker compose ps
```

- **Swagger UI（OAS 3.1）**：`http://127.0.0.1:8081/swagger-ui/index.html`
- **RabbitMQ 管理台**：`http://127.0.0.1:15672`
- **停止并清理**：`docker compose down`

### 方式二：本地运行与测试

本机运行需先启动 MySQL 8.4（建库 `ops_ticket_dev` 并执行 `sql/01_schema.sql`）、Redis 7 与 RabbitMQ 3，按需配置以下环境变量：

| 环境变量 | 说明 | 默认行为 |
| --- | --- | --- |
| `OPS_TICKET_DB_PASSWORD` | MySQL 连接密码 | 本机运行必填；Docker Compose 默认演示口令 `ops123456` |
| `OPS_TICKET_JWT_SECRET` | JWT HMAC 签名密钥（≥ 32 字节） | 未配置时使用开发占位值，生产环境必须替换 |
| `OPS_TICKET_MQ_USERNAME` / `OPS_TICKET_MQ_PASSWORD` | RabbitMQ 认证凭据 | 默认 `ops` / `ops123456` |

```bash
# 运行全部自动化测试（含 50 线程并发派单与事务回滚测试）
mvn clean test

# 本地启动应用（默认端口 8080，Swagger 地址 http://127.0.0.1:8080/swagger-ui/index.html）
mvn spring-boot:run
```

仓库根目录另提供 `tickets.http`，支持在 IDE HTTP Client 中按顺序完成登录、创建、分页、流转、审计与登出全链路联调。

## 目录结构

```text
ops-ticket-backend/
├── pom.xml
├── Dockerfile                                        # eclipse-temurin:21-jre 运行时镜像
├── docker-compose.yml                                # MySQL + Redis + RabbitMQ + App 一键编排
├── tickets.http                                      # /api/v1 全链路 HTTP 调试脚本
├── sql/                                              # 核心建表脚本（01_schema.sql）与查询示例
├── docs/                                             # 需求规格、架构设计与验证记录
└── src/
    ├── main/
    │   ├── java/cn/wishbottle/opsticket/
    │   │   ├── OpsTicketApplication.java             # 应用启动入口（@EnableMethodSecurity）
    │   │   ├── config/                               # Security、JWT、RabbitMQ、RequestId MDC 过滤器
    │   │   ├── controller/                           # Auth / Device / Ticket REST 控制器
    │   │   ├── domain/                               # 领域模型 Ticket、状态枚举与转换器
    │   │   ├── dto/                                  # 统一响应 Result、分页 PageResult 与请求/事件 DTO
    │   │   ├── exception/                            # GlobalExceptionHandler 全局异常映射
    │   │   ├── mapper/                               # MyBatis Mapper 接口
    │   │   ├── repository/                           # 读写仓库接口隔离与持久化实现
    │   │   └── service/                              # 查询/命令服务、Redis 缓存与 MQ 发布/消费
    │   └── resources/
    │       ├── application.properties                # 数据源、Tomcat 线程池、Redis 与 RabbitMQ 配置
    │       └── mapper/TicketMapper.xml               # 动态条件分页 SQL
    └── test/java/
        ├── audit/DatabaseTicketTransactionTest.java  # 事务回滚与 50 线程并发派单测试
        └── cn/wishbottle/opsticket/TicketTest.java   # 领域规则单元测试
```

## 设计文档与演进方向

- 详细规格与设计记录见：[需求规格说明](/learning/project-requirements/) · [系统设计与数据约定](/learning/project-design/) · [测试与验收记录](/learning/project-verification/)；相关工程沉淀同步记录于 [wishbottle.cn](https://wishbottle.cn/)。
- **架构演进预留**：当前以高内聚单体交付以控制运维复杂度；模块边界已按设备域、工单核心域与通知告警域清晰解耦，并预留了基于 OpenAPI / JWT / Redis / RabbitMQ 对接外部独立微服务或 Python（FastAPI + LangGraph）智能分诊 Agent 服务的扩展能力。

<!-- 核对日期：2026-12-05 -->
