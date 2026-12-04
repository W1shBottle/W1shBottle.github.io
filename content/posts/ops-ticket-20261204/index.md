---
title: "设备运维工单开发 — 23 Redis、JWT、RabbitMQ 死信告警与 Docker Compose：纯 Java 后端全线收官"
description: "合并记录 12 月 3 日至 4 日全天冲刺，全线打通里程碑 2（M1 Redis + JWT）、里程碑 3（M2 RabbitMQ 异步与 DLX 延迟告警）与里程碑 4（50 线程并发派单测试、缓存压测对比与 Docker Compose 四容器一键编排），纯 Java 后端项目圆满收官。"
date: 2026-12-04T23:20:00+08:00
draft: false
tags: ["Java", "设备运维工单", "Spring Boot", "Redis", "JWT", "RabbitMQ", "Docker", "学习笔记"]
learning_series: "ops-ticket"
series_title: "设备运维工单开发"
series_order: 23
chapter_title: "Redis、JWT、RabbitMQ 死信告警与 Docker Compose：纯 Java 后端全线收官"
---

> 接续[上一篇：工程规范收口与联合索引 EXPLAIN 实测](/posts/ops-ticket-20261202/)。12 月 3 日至 4 日连续冲刺，依次打穿了 **里程碑 2（M1 Redis 缓存、幂等与 JWT 黑名单）**、**里程碑 3（M2 RabbitMQ 异步通知与死信超时告警）** 以及 **里程碑 4（50 线程并发乐观锁测试、缓存压测对比与 Docker Compose 一键编排）**，纯 Java 后端主线开发与容器化交付正式收官。

## 1 里程碑 2（M1）：Redis 缓存、防重幂等与 JWT 登出黑名单

1. **Docker Redis 与设备列表 Cache-Aside（防雪崩）**：
   - 启动 `redis:7` 容器 `ops-redis`（`127.0.0.1:6379`，`redis-cli ping` 返回 `PONG`），引入 `spring-boot-starter-data-redis`；
   - `DeviceQueryService.findEnabledDevices()` 落地 `device:enabled:list` 读缓存（使用 Spring Boot 4 / Jackson 3 `tools.jackson.databind.ObjectMapper`），设置 **300 + 0~60 秒随机 TTL** 错开过期时间防缓存雪崩，实测首次回源、二次命中与 `redis-cli get`/`ttl` 正常。
2. **工单详情缓存（空值防穿透 + 写后删缓存）**：
   - `DatabaseTicketQueryService.findSummaryById()` 落地 `ticket:detail:{id}` 随机 TTL 缓存与 `"NULL"` **60 秒空值短缓存**防穿透；
   - `DatabaseTicketCommandService` 在 `assign`/`resolve`/`close` 更新 1 行后调用 `evictTicketCache(ticketId)` 删缓存。控制台完整链路实测：5 号工单回源→命中、`999999` 写空值→命中空值防穿透、6 号工单缓存→派单删缓存→回源读出最新 `IN_PROGRESS v1`。
3. **创建工单 `X-Request-Id` 防重幂等（SETNX）**：
   - `DatabaseTicketController.create(...)` 以 `setIfAbsent("idemp:ticket:create:{userId}:{reqId}", "1", 60s)` 拦截重复提交（异常时删 key 释放），Apifox 同 `X-Request-Id` 连续提交返回 `201` 与 `409`。
4. **JWT 无状态认证与 Redis 登出黑名单**：
   - 引入 `jjwt-api` / `jjwt-impl` / `jjwt-gson`（`0.12.6`，避开 Jackson 2/3 冲突），手写 `JwtUtil`、`LoginRequest`、`AuthController`（`POST /api/v1/auth/login` 与 `logout` 按 Token 剩余有效期写入 `auth:jwt:blacklist:{jti}`）及 `JwtAuthenticationFilter`（验签 + `Boolean.TRUE.equals(hasKey(...))` 查黑名单 + 还原 `LoginUser` 注入 `SecurityContextHolder`），`DemoSecurityConfig` 切换 `STATELESS` 并淘汰 HTTP Basic；
   - Apifox + `redis-cli` 全链路实测：错密码 `401`、正确登录 `200`、Bearer 访问 `/api/v1/tickets` `200` 且三角色隔离正常、`logout` 写黑名单后旧 Token 复访返回 `401`。

## 2 里程碑 3（M2）：RabbitMQ 异步通知、TTL + 死信告警与手动 ACK

下午至晚间正式接入消息队列 RabbitMQ，解决工单系统的**异步解耦**与**延迟 SLA 超时监控**：

1. **Docker 启动 RabbitMQ 与拓扑自动声明**：
   - 通过 `docker run -d --name ops-rabbitmq -p 5672:5672 -p 15672:15672 -e RABBITMQ_DEFAULT_USER=ops -e RABBITMQ_DEFAULT_PASS=ops123456 rabbitmq:3-management` 拉起带可视化管理台的 RabbitMQ（`3.13.7`），登录 `http://127.0.0.1:15672` 验证正常；
   - 引入 `spring-boot-starter-amqp`，新建 `config/RabbitMqConfig.java` 自动声明 Topic 交换机 `ops.ticket.exchange`、通知队列 `ops.ticket.notify.queue`（路由规则 `ticket.*`），启动后后台 `Connections: 1`、`Consumers: 1` 及队列自动创建成功。
2. **事务提交后再发 MQ（`@TransactionalEventListener(phase = AFTER_COMMIT)`）**：
   - 为避免数据库回滚后发出“假消息”，新建 `dto/TicketEventMessage.java` 与 `service/TicketEventPublisher.java`，在 `DatabaseTicketCommandService` 注入 `ApplicationEventPublisher` 并**给 `create(...)` 补上 `@Transactional`**（保证 `publishEvent` 处于活跃事务内，避免 `@TransactionalEventListener` 静默跳过）；
   - Apifox 实测：创建工单后 Tomcat 线程打印 `事务提交后已发送 MQ 事件`，紧接着 RabbitMQ 消费者线程打印 `【异步通知】收到工单事件`；故意传错版本号 `99` 派单返回 `409` 时确认**不发送** MQ 事件。
3. **TTL + 死信交换机（DLX）15 秒超时告警 + 手动 ACK + Redis 消费幂等**：
   - `application.properties` 开启 `acknowledge-mode=manual`、`publisher-confirm-type=correlated`、`publisher-returns=true`；
   - `RabbitMqConfig` 新增 15 秒延迟队列 `ops.ticket.sla.delay.queue`（故意无消费者，`x-message-ttl=15000`，到期路由至死信交换机 `ops.ticket.dlx.exchange` 与死信队列 `ops.ticket.sla.dlq`）；
   - `TicketEventPublisher` 在 `CREATED` 事件时顺手投递延迟消息（路由键 `ticket.sla.delay`，与两段式的 `ticket.*` 互不干扰）；
   - `TicketEventConsumer` 删掉旧单参监听方法（避免消息卡 `Unacked`），升级为 `Channel` + `@Header(AmqpHeaders.DELIVERY_TAG)` 手动 `channel.basicAck(deliveryTag, false)`，并分别以 `mq:notify:{messageId}` 与 `mq:sla:{messageId}` 做 Redis 24h 消费幂等防重；死信消费时直接通过 `TicketQueryRepository` 回查 MySQL 最新状态。
   - **两组 15 秒对比实测全绿**：
     - **9 号工单（15 秒不派单）**：15 秒到期自动打印 `【SLA 超时告警】工单创建超过 15 秒仍未派单！ticketId=9, title=SLA超时测试-不派单`；
     - **10 号工单（15 秒内及时派单）**：派单后自动删缓存、发 `ticket.assigned` 通知，15 秒到期回查打印 `【SLA 检查通过】工单已处理，无需告警: ticketId=10, currentStatus=IN_PROGRESS`。

## 3 里程碑 4：50 线程并发派单测试、缓存压测与 Docker Compose 一键编排

1. **50 线程并发乐观锁测试（JUC 实战）**：
   - 修复 `audit/DatabaseTicketTransactionTest.java` 适配 `DatabaseTicketCommandService` 新构造器（隔离测试传入 `null` Redis 与空 Lambda 事件发布器），并新增 `concurrentAssignOnlySucceedsOnce()`：用 `Executors.newFixedThreadPool(50)` + `CountDownLatch`（发令枪 `startGate` / 终点 `doneGate`）+ `AtomicInteger` 让 50 个线程同一毫秒抢同一张 `OPEN (v0)` 工单；
   - 运行结果：`DatabaseTicketTransactionTest` **5 / 5 全绿**（`TicketTest` **6 / 6 全绿**），严格验证并发抢单仅 **1 次成功、49 次版本冲突、`version=1`、`ticket_action_log` 仅 1 条**。（旧版无鉴权 `/api/db` 的 `DatabaseTicketHttpTest` 因当前 JWT 鉴权正常拦截 401 而未通过，属预期。）
2. **本机缓存前后真实压测对比（20 并发 × 1,000 次 `GET /api/v1/tickets/5`）**：
   - **开启 Redis 缓存**：1000/1000 成功，总耗时 `0.445 s`，**QPS `2246.8 req/s`**，平均延迟 **`8.48 ms`**（P50 `7.66 ms` / P95 `16.04 ms` / P99 `21.01 ms`）；
   - **临时绕开缓存直查 MySQL**：1000/1000 成功，总耗时 `0.466 s`，**QPS `2143.8 req/s`**，平均延迟 **`8.86 ms`**（P50 `7.91 ms` / P95 `17.63 ms` / P99 `23.05 ms`）；
   - **真实归因**：本机 `ticket` 表仅十余行且为主键单查，MySQL InnoDB Buffer Pool 已将热行缓存在内存，加上每次请求均经过 Tomcat 与 JWT 黑名单校验，本机提升约 5%；缓存真正价值在大表/复杂查询/高并发读下保护 MySQL 连接池与 CPU。压测后已立刻删除临时绕开行恢复原代码。
3. **`Dockerfile` + `docker-compose.yml` 四容器一键编排**：
   - 新建 `Dockerfile`（基于 `eclipse-temurin:21-jre` 打包最新 Fat JAR）与 `docker-compose.yml`（编排 `mysql:8.4` 自动挂载 `sql/01_schema.sql` 建表 + `redis:7` + `rabbitmq:3-management` + `app`，全配 `healthcheck` 与 `depends_on: service_healthy`，应用映射宿主机 `8081:8080` 零端口冲突）；
   - 实测 `docker compose up -d --build` 4 容器全绿启动，`docker compose ps` 与 `docker compose logs --tail=30 app` 正常，浏览器打开 `http://127.0.0.1:8081/swagger-ui/index.html` 完整展示全部 **10 个接口文档**，最后 `docker compose down` 5/5 干净清理。

## 4 验证边界与下一步

- **当前验证边界**：纯 Java 后端 4 大里程碑（A1/A2/M1/M2 与容器化交付）已全部实测跑通；技能清单中 `R01–R04`、`M01–M04`、`E06` 均已更新为“已跟练，继续验收”（主线 46 项中已验收保持 **6 项 `J01–J06`**，跟练中由 26 增至 **35 项**，待学 5 项）。
- **下一步（转入求职冲刺与复盘）**：完成 `JavaProject` 本地 Git 完整存档提交，进入 **力扣 Hot 100、八股核心原理、5–8 分钟项目脱稿表达与杭州 Java 后端日常实习投递准备**；二期独立 Python Agent（`O02–O04`）留待实习落定后按需拓展。完整进度见[学习看板与时间线](/learning/#progress)及[项目文档](/learning/project-docs/)。
