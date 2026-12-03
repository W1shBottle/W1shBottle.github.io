---
title: "设备运维工单开发 — 23 Redis 实战全链路：Cache-Aside 缓存、X-Request-Id 防重幂等与 JWT 登出黑名单"
description: "合并整理 12 月 3 日至 4 日凌晨的里程碑 2（M1 Redis）全链路实战：Docker 启动 Redis 与接入 Spring Data Redis，落地设备与工单详情 Cache-Aside（随机 TTL 防雪崩、空值防穿透、写后删缓存），实现创建工单 X-Request-Id 防重幂等（201/409），并将认证升级为 JWT 无状态登录与 Redis 登出黑名单。"
date: 2026-12-04T01:10:00+08:00
draft: false
tags: ["Java", "设备运维工单", "Spring Boot", "Redis", "JWT", "Spring Security", "学习笔记"]
learning_series: "ops-ticket"
series_title: "设备运维工单开发"
series_order: 23
chapter_title: "Redis 实战全链路：Cache-Aside 缓存、X-Request-Id 防重幂等与 JWT 登出黑名单"
---

> 接续[上一篇：工程规范收口与联合索引 EXPLAIN 实测](/posts/ops-ticket-20261202/)。12 月 3 日至 4 日凌晨，一口气打穿了 **里程碑 2（M1 Redis 缓存、幂等与无状态认证）** 的全部 4 个核心步骤，项目认证也正式告别 HTTP Basic，切入 JWT + Redis 黑名单体系。

## 1 Docker 启动 Redis 与设备列表 Cache-Aside（防雪崩）

第一步先在本地搭好隔离的 Redis 环境并跑通第一个读多写少场景——启用设备列表 `GET /api/v1/devices`：

1. **Docker 基础设施**：安装并启动 Docker Desktop（WSL 2 后端），拉起 `redis:7` 容器 `ops-redis` 映射本机 `127.0.0.1:6379`，执行 `redis-cli ping` 返回 `PONG`；
2. **引入依赖与配置**：在 `pom.xml` 添加 `spring-boot-starter-data-redis`，在 `application.properties` 配置 `spring.data.redis.host=127.0.0.1`、`port=6379`、`timeout=2s`；
3. **Cache-Aside 读缓存**：在 `DeviceQueryService.findEnabledDevices()` 中注入 `StringRedisTemplate` 和 `ObjectMapper`（Spring Boot 4 / Jackson 3 下包名为 `tools.jackson.databind.ObjectMapper` 与 `tools.jackson.core.type.TypeReference`）：
   - 先查 Redis Key `device:enabled:list`，命中则反序列化为 `List<DeviceItem>` 直接返回；
   - 未命中则回源 `deviceMapper.findEnabledDevices()`，序列化为 JSON 写入 Redis，并设置 **300 秒 + 0~60 秒随机偏移 TTL**（`ThreadLocalRandom.current().nextLong(61)`），避免大量缓存同时过期引发**缓存雪崩**。

重启应用后实测两次 `GET /api/v1/devices`：第一次控制台打印未命中回源并写入 Redis（含随机 TTL），第二次直接命中缓存；终端执行 `redis-cli get device:enabled:list` 与 `ttl device:enabled:list` 均与预期一致。

## 2 工单详情缓存：空值防穿透 + 写操作后删缓存

接着给高频单条详情 `DatabaseTicketQueryService.findSummaryById(long id)` 加上 Cache-Aside，并补齐另外两个经典缓存问题——**缓存穿透**与**缓存一致性**：

- **空值短缓存防穿透**：查询 `ticket:detail:{id}` 未命中且回源 MySQL 返回 `null` 时，向 Redis 写入占位字符串 `"NULL"` 并设 **60 秒**短 TTL；后续再查同一不存在编号时直接命中 `"NULL"` 返回 `null`，不再穿透打到数据库；
- **正常值随机 TTL**：查到真实 `TicketSummary` 后序列化为 JSON 写入 Redis，TTL 为 `300 + 0~60s`；
- **写操作后主动删缓存（Write-Evict）**：在 `DatabaseTicketCommandService` 注入 `StringRedisTemplate`，在 `assign`、`resolve`、`close` 三条写操作确认数据库 `affectedRows == 1` 后调用 `evictTicketCache(ticketId)` 删除 `ticket:detail:{ticketId}`，防止读到旧状态/旧版本。

控制台完整实测链路全部按预期串联：
1. 首次查 5 号工单 → 未命中回源 MySQL 并写入 Redis；二次查 5 号工单 → 直接命中 Redis；
2. 首次查不存在的 `999999` → 写入 60s 空值缓存；二次查 `999999` → 命中空值缓存（防穿透）；
3. 首次查 6 号工单 → 写入缓存 → 管理员派单 `assign` 成功后打印 `已删除工单详情缓存: ticketId=6` → 再查 6 号工单未命中回源 MySQL，拿到最新 `IN_PROGRESS` 与 `version=1`。

## 3 创建工单 `X-Request-Id` 防重幂等（SETNX）

在网络抖动或前端超时重试场景下，同一个创建工单请求可能带着相同的 `X-Request-Id` 被发两次。为此在 `DatabaseTicketController.create(...)` 注入 `StringRedisTemplate`，结合请求头 `X-Request-Id` 实现创建防重：

- 若请求带了非空 `X-Request-Id`，拼出 Key `idemp:ticket:create:{userId}:{requestId}`，执行 `stringRedisTemplate.opsForValue().setIfAbsent(key, "1", Duration.ofSeconds(60))`（对应 Redis 原子命令 `SET key value NX EX 60`）；
- 返回 `false` 说明 60 秒内已处理过同一请求，直接抛出 `409 CONFLICT` 拦截重复创建；
- 若后续业务校验失败或抛出运行时异常，则在 `catch` 中主动 `delete(key)` 释放幂等键，避免把合法重试误锁死。

Apifox 实测：携带固定 `X-Request-Id` 连续发两次 `POST /api/v1/tickets`，第一次返回 `201` 创建成功，第二次立即返回 `409` 被幂等拦截。

## 4 JWT 无状态认证与 Redis 登出黑名单

最后把项目的认证方式从 HTTP Basic 升级为生产级 **JWT + Redis 登出黑名单**：

1. **依赖选型与 Spring Boot 4 兼容**：引入 `io.jsonwebtoken` 的 `jjwt-api`、`jjwt-impl`、`jjwt-gson`（`0.12.6`），选用 `jjwt-gson` 避开 Jackson 2 与 Spring Boot 4（Jackson 3）的冲突；在 `application.properties` 配置 `ops.jwt.secret`（≥32 字节）与 `ops.jwt.expire-seconds=7200`。
2. **签发与解析（`config/JwtUtil.java`）**：登录时把 `userId`、`username`（`subject`）、`role`、唯一编号 `jti`（UUID）和过期时间写入签名 Token；解析时验签并返回 `Claims`。
3. **登录与登出接口（`controller/AuthController.java`）**：
   - `POST /api/v1/auth/login`：接收 `@Valid LoginRequest`，查 `app_user` 并用 `PasswordEncoder` 核对 BCrypt 密码，失败抛 `401`，成功签发 JWT 并返回 `Result<Map<String, Object>>`（含 `token`、`tokenType: "Bearer"`、`expiresIn`）；
   - `POST /api/v1/auth/logout`：返回 `Result<Void>`（`Result.ok(null)`），解析 Header 中的 Bearer Token 取出 `jti` 与剩余有效期 `remainingMillis = expiration - now`，将 `auth:jwt:blacklist:{jti}` 写入 Redis，TTL 精确设为剩余寿命——Token 自然过期后黑名单自动清理，不浪费内存；同时 `catch (JwtException | IllegalArgumentException e)` 兼容空 Token 或已失效 Token。
4. **过滤器与无状态 Security 配置（`JwtAuthenticationFilter` + `DemoSecurityConfig`）**：
   - `JwtAuthenticationFilter extends OncePerRequestFilter` 从 `Authorization: Bearer <token>` 解析 `Claims`，用 `Boolean.TRUE.equals(stringRedisTemplate.hasKey(...))` 安全查 Redis 黑名单（防自动拆箱空指针）；未拉黑则通过 `claims.get("userId", Number.class).longValue()` 还原 `LoginUser`，构造 `UsernamePasswordAuthenticationToken` 写入 `SecurityContextHolder`（底层 `ThreadLocal` 保证请求线程间互不串台），最后 `filterChain.doFilter(request, response)` 放行；
   - `DemoSecurityConfig` 切换为 `SessionCreationPolicy.STATELESS`，放行 `/api/v1/auth/login` 与 Swagger 白名单，移除 `.httpBasic(...)`，配置未认证统一返回 `401`，并将 `jwtAuthenticationFilter` 注册在 `UsernamePasswordAuthenticationFilter` 之前。

### 全链路 Apifox + Redis 实测

1. `POST /api/v1/auth/login` 故意输错密码 → `401`（`"用户名或密码错误"`）；输入正确密码 → `200` 签发 JWT；
2. 携带 `Authorization: Bearer <token>` 访问 `GET /api/v1/tickets` → `200`，且 `@AuthenticationPrincipal LoginUser` 正常生效，返回对应角色隔离后的工单（不再查 `app_user` 表）；
3. 携带同一 Token 调用 `POST /api/v1/auth/logout` → `200`，终端 `redis-cli keys "auth:jwt:blacklist:*"` 可见黑名单 key 与倒计时；
4. 用已登出的旧 Token 再次访问 `GET /api/v1/tickets` → 过滤器打印 `拦截到已登出的 JWT` 并直接返回 **`401`**。

## 5 验证边界与下一步

- **当前验证边界**：里程碑 2 的 4 块 Redis 核心能力（`R01`、`R02`、`R03`）均已手写并在本机 Docker Redis + MySQL + Apifox 跑通实测，同步更新为“已跟练，继续验收”；既有 **6 项已验收（`J01–J06`）** 保持不变，主线 46 项中跟练中由 26 增至 **29 项**。缓存前后压测对比（`R04`）与老事务/HTTP 测试类构造器适配留待里程碑 4 统一收尾。
- **下一步（正式开启里程碑 3：M2 RabbitMQ 异步通知与延迟告警）**：Docker 启动带管理控制台的 RabbitMQ 并引入 `spring-boot-starter-amqp`，落地 `@TransactionalEventListener(phase = AFTER_COMMIT)` 异步通知解耦与 TTL + 死信队列（DLX）SLA 超时告警。完整进度见[学习看板与时间线](/learning/#progress)及[项目文档](/learning/project-docs/)。
