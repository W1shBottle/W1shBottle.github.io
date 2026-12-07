{
  "title": "Java 设备运维工单后端阶段学习计划",
  "description": "统一第 1–17 周纯 Java 后端路线：第 1–13 周业务与权限闭环，第 14–17 周工程收口、Redis、RabbitMQ 与部署交付（二期独立 Python Agent 后置）。",
  "date": "2026-10-12T12:00:00+08:00",
  "weight": 20,
  "group": "start",
  "draft": false,
  "lastmod": "2026-12-04T00:00:00+08:00"
}

更新于 2026-12-04。全站统一采用 **第 1–17 周** 单一阶段编号体系作为材料索引（不再区分新旧周号）；**执行节奏已改为纯里程碑驱动，不再固定每日小时数或按周卡死日程**，按可验收的最小任务推进。

**唯一主线：起步（J01–J10）→ A1（数据库与 HTTP 业务闭环 S/W）→ A2（工程规范与交付 E01–E10）→ M1（Redis 缓存与幂等 R01–R04）→ M2（RabbitMQ 异步解耦与死信 M01–M04）→ 求职冲刺与表达（P01–P07，P05 按需）。**

## 定稿边界与架构取舍（2026-11-28）

- **纯 Java 后端做透**：围绕 **Java 21 / Spring Boot 4.1.2 / MyBatis 4.1.0 / MySQL 8.4 / Redis / RabbitMQ** 落地完整企业级后端工程，覆盖权限隔离、事务回滚、乐观锁、联合索引、Cache-Aside 缓存、防重幂等、死信延迟告警、OpenAPI 接口文档、Tomcat 参数与 Docker Compose 一键部署。
- **不采用 Spring AI，二期独立 Python Agent**：不在 Java 侧编写大模型调用与离线评测；未来拓展 Agent 应用方向时直接以市场主流的 **Python（FastAPI + LangGraph）** 另起独立服务（`O02–O04`），复用本项目的 OpenAPI 接口、JWT 权限边界、乐观锁、Redis 与 RabbitMQ，两边解耦零返工。
- **不盲目硬拆微服务**：当前阶段保持高内聚单体工程，在架构文档中完整梳理设备域/工单域/通知域/AI 域的微服务拆分演进设计（`O01`），理解 Nacos、Gateway、OpenFeign 与最终一致性。完整验收口径见[技能 To-do List 与验收记录](/learning/checklists/)。

## 当前进度与实测证据（2026-12-04 · 纯 Java 后端全线收官）

- **4 大里程碑（A1 / A2 / M1 Redis / M2 RabbitMQ / 并发测试与 Docker Compose 交付）已全线通关**：截至 2026-12-04，已全面完成并实测 Redis Cache-Aside（随机 TTL + 60s 空值 + 写后删缓存）、`X-Request-Id` SETNX 幂等、JWT 无状态认证 + Redis 黑名单、RabbitMQ `AFTER_COMMIT` 异步通知 + TTL/DLX 15 秒未派单 SLA 超时告警 + 手动 ACK + Redis `messageId` 消费幂等、50 线程并发派单乐观锁测试（`DatabaseTicketTransactionTest` 5/5 绿）、20 并发×1000 次缓存对比压测（`2246.8` vs `2143.8 req/s`）及 `Dockerfile` + `docker-compose.yml` 四容器一键编排（`8081` 端口 10 接口 Swagger 与 `down` 清理通过）；**正式转入算法、八股与实习投递冲刺**。
- **验收口径**：主线 46 项中已正式验收保持 **6 项（`J01–J06`）**，跟练待巩固增至 **35 项**（新增 `R01–R04`/`M01–M04`/`E06`），待学 **5 项**（另设 5 项按需/后置不计入分母）。

## 统一阶段与求职冲刺总览（第 1–17 周已收官 → 求职冲刺）

| 阶段索引 | 阶段 | 核心内容与亲手交付 | 当前状态 / 达标证据 |
| --- | --- | --- | --- |
| **第 1–6 周** | **起步 + A0**（J / S / W01） | Java 对象封装、集合/异常、Maven、MySQL 表约束、JOIN/统计/事务与 JDBC 练习（见[第 1 至 6 周](/learning/java-sql/)） | **✅ 已走完主体**（J01–J06 已验收，其余沿途巩固） |
| **第 7–13 周** | **A1 + A2 前半**（W / E01–E05） | Spring Boot Web、MyBatis 映射、四态闭环、Spring Security 数据库登录、三角色归属隔离、乐观锁与操作日志事务（见[第 7 至 13 周](/learning/web-security/)） | **✅ 已通关**（真实 MySQL 四态闭环 + H2 外键回滚测试全绿） |
| **第 14 周** | **A2 工程规范收口**（E01/E03/E07/E08/E09 + S06） | `/api/v1/tickets` 动态条件分页与 `/api/v1/devices`；3 条联合索引 2 万行 `EXPLAIN` 实测；`LoginUser` + `@Valid` + `Result<T>`；OpenAPI 3（10 接口）、SLF4J + MDC、35.42 MB Fat JAR 与 Tomcat 参数 | **✅ 已通关**（Apifox 多角色实测、`EXPLAIN` `filtered 1→100`、Swagger 可调） |
| **第 15 周** | **M1 Redis 缓存与幂等**（R01–R04 + E02/E05） | Docker Redis 7 + `StringRedisTemplate`；无状态 JWT + Redis 登出黑名单；设备/工单 Cache-Aside（随机 TTL 防雪崩、60s 空值防穿透、写后删缓存）；`X-Request-Id` SETNX 幂等与缓存压测对比 | **✅ 已通关**（缓存命中/删缓存/防穿透/JWT 登出 401/幂等 409 实测通过） |
| **第 16 周** | **M2 RabbitMQ 异步与死信**（M01–M04） | Docker RabbitMQ 3 + Spring AMQP；`@TransactionalEventListener(AFTER_COMMIT)` 异步通知解耦；15s TTL + DLX 死信工单 SLA 超时告警；Confirm/Return + 手动 `basicAck` + Redis `messageId` 消费幂等 | **✅ 已通关**（409 不误发、超时告警/及时派单检查与消费幂等实测通过） |
| **第 17 周** | **并发测试与容器化交付**（E06/E08/E09） | 50 线程 `CountDownLatch` 并发派单乐观锁测试（5/5 绿，1 成功 49 冲突）、20 并发×1,000 次缓存对比压测、`Dockerfile` + `docker-compose.yml` 四容器一键健康编排与本地 Git 清理提交 | **✅ 已通关**（纯 Java 后端 4 大项目里程碑于 12 月 4 日提前全线收官） |
| **当前阶段（里程碑驱动）** | **求职冲刺与面试表达**（P01–P04 / P07 / E10） | 项目开源整理与 10 道深度防追问、`E10` Git 冲突实操；独立八股线打穿 MySQL / Spring / Redis / MQ / JUC / JVM / 计网核心；力扣 Hot 100 高频 40 题 Java 盲敲 + ACM 模式；1 页纸简历、模拟面试与杭州日常实习投递 | **🔥 当前全速推进**（取消固定每日小时数，有空就推下一格） |

> **求职冲刺并行重点（P01–P07）**：项目开发已收官，全部精力集中到力扣 Hot 100 高频盲敲、[Java 后端八股一站式资料导航](/learning/bagu-guide/)（MySQL/Spring/Redis/RabbitMQ/JUC/JVM/计网核心口述复盘），以及 5–8 分钟脱稿项目表达与真实面试迭代。

## 按阶段看网课与做练习

学习方式：遇到卡点再针对性看 1–2 集短视频并对照官方文档，看完立刻回到工单项目写最小变体并验证，不刷完大课再动手。

1. **第 14 周（事务、索引与 A2 收口）**：事务代理与回滚边界对照 [Spring 事务官方文档](https://docs.spring.io/spring-framework/reference/data-access/transaction/declarative/annotations.html) 及黑马 JavaWeb [P101 事务管理](https://www.bilibili.com/video/BV1yGydYEE3H/?p=101) / [P102 Spring 事务](https://www.bilibili.com/video/BV1yGydYEE3H/?p=102)；索引与执行计划对照 [MySQL 8.4 EXPLAIN 文档](https://dev.mysql.com/doc/refman/8.4/en/using-explain.html)；安全与内嵌 Tomcat 配置参考 [Spring Security 文档](https://docs.spring.io/spring-security/reference/index.html) 与 [Spring Boot Embedded Web Servers](https://docs.spring.io/spring-boot/reference/web/servlet.html#web.servlet.embedded-container)。
2. **第 15 周（M1 Redis 缓存与幂等）**：按需观看黑马 Redis [P4 认识 Redis](https://www.bilibili.com/video/BV1cr4y1671t/?p=4)、[P9–P13 常用类型](https://www.bilibili.com/video/BV1cr4y1671t/?p=9)、[P35–P38 缓存与更新策略](https://www.bilibili.com/video/BV1cr4y1671t/?p=35)，结合 [Spring Data Redis 官方文档](https://docs.spring.io/spring-data/redis/reference/) 直接落到设备/工单缓存与防重幂等。
3. **第 16 周（M2 RabbitMQ 异步与死信）**：对照 [RabbitMQ 官方 Tutorials](https://www.rabbitmq.com/tutorials) 与 [Spring AMQP 官方文档](https://docs.spring.io/spring-amqp/reference/) 落地 Direct/Topic Exchange、`AFTER_COMMIT` 通知、TTL + DLX 超时告警与手动 ACK 幂等。

## 历史路线归档说明

2026-11-14 至 11-24 曾短暂规划“Python + Redis + LangGraph”双栈并行方案；2026-11-25 曾短暂规划“纯 Java 侧 `B01–B09` / `C01–C04`”轻量 AI 方案；2026-11-28 结合实际岗位需求与技术栈分工，正式收口为**第 1–17 周统一编号的纯 Java 后端（含 Redis + RabbitMQ）**主线，AI / Agent 留待二期采用 Python 独立服务推进，旧草案条目已归档备查，不再作为当前执行计划。
