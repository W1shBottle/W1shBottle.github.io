{
  "title": "Java 后端八股一站式资料导航",
  "description": "按面试高频优先级整理的 Java 后端日常实习八股直达入口（MySQL、Spring、Redis、RabbitMQ、JUC、JVM、计网与 OS），每个模块只精选最强 1–2 个免费站点与必看清单。",
  "date": "2026-12-07T23:55:00+08:00",
  "weight": 85,
  "group": "tools",
  "draft": false,
  "lastmod": "2026-12-07T00:00:00+08:00"
}

整理于 2026-12-07。本页把 Java 后端日常实习最常考的八股核心拆成 **R1 → R5（开投前必刷）** 与 **阶段 B（面试期 & 冲大厂加分）**，每个模块只精选全网最清晰、免费可直达的 1–2 个图文站点，并标明**必看章节、可跳过章节与结合项目的自测题**，避免在十几个网站之间重复内耗。

## 自学防内耗 3 条原则

1. **每块只看 1 个「主读」+ 1 个「速刷补充」**：不要同一道题在五六个网站里反复看五遍。
2. **先保 80% 面试高频，砍掉低频重型内容**：日常实习阶段先跳过分库分表、Netty 源码、Kafka 底层、Spring Cloud 全家桶源码，把项目直接用到的技术栈和常规必考区打成铁板。
3. **看完必须脱稿过一遍项目自测题**：合上网页，按「一句话结论 → 核心底层原理 → 结合项目落地与取舍」大声讲出来，卡壳的地方才记进个人精简笔记。

---

## 阶段 A：开投前必刷完（按 R1 → R5 顺序推进）

### R1 · MySQL 底层与高频 SQL 调优（第 1 优先级）

- **主读（图解最清晰）**：[小林 coding · 图解 MySQL](https://xiaolincoding.com/mysql/)
  - **必看章节**：基础篇（一条 SQL 执行流程）→ 索引篇（B+ 树、聚簇/二级索引、回表、覆盖索引、索引失效与优化）→ 事务篇（隔离级别、MVCC ReadView、幻读）→ 锁篇（行锁/间隙锁/临键锁、死锁）→ 日志篇（Undo/Redo/Binlog 两阶段提交）→ 内存篇（Buffer Pool 核心概念）
  - **日常实习可跳过**：主从复制源码细节、分库分表
- **考前速刷补充**：[JavaGuide · MySQL 常见面试题](https://javaguide.cn/database/mysql/mysql-questions-01.html) ｜ [二哥面渣逆袭 · MySQL 篇](https://javabetter.cn/sidebar/sanfene/mysql.html)
- **合上网页必须能脱口答出**：
  1. 联合索引 2 万行 `EXPLAIN` 实测里，为什么优化前是 `type=index, filtered=1`，优化后变成 `type=ref, filtered=100`？`type` 从好到坏怎么排？
  2. 为何在 `(reporter_id, status, id)` 等联合索引中把 `id` 放末尾？什么场景会回表、什么场景索引会失效？
  3. 多表写入与库存/状态并发更新（如工单派单或采购入库更新库存总量与可用量）如何保证事务一致与防覆盖？深分页怎么优化？

---

### R2 · Spring / Spring Boot / MyBatis(+Plus) / Spring Security（第 2 优先级）

- **主读（体系顺、口语化好背）**：
  - [二哥面渣逆袭 · Spring 篇（含 Spring Boot / MVC）](https://javabetter.cn/sidebar/sanfene/spring.html)
  - [二哥面渣逆袭 · MyBatis 篇](https://javabetter.cn/sidebar/sanfene/mybatis.html)
- **专题补充**：
  - [JavaGuide · Spring 常见面试题总结](https://javaguide.cn/system-design/framework/spring/spring-knowledge-and-questions-summary.html)
  - [JavaGuide · Spring 事务详解（重点看传播行为与失效场景）](https://javaguide.cn/system-design/framework/spring/spring-transaction.html)
- **必看章节**：IoC/DI、Bean 生命周期、循环依赖三级缓存、AOP（JDK 动态代理 vs CGLIB）、`@Transactional` 传播行为与 **8 大失效场景**、Spring MVC `DispatcherServlet` 流程、`@RestControllerAdvice` 统一异常、Spring Boot 自动装配（`AutoConfiguration.imports` + `@Conditional`）、MyBatis `#{}` vs `${}`、Mapper 动态代理、一二级缓存与分页插件原理。
- **可跳过**：Spring 源码逐行分析、WebFlux、Spring Cloud 源码。
- **合上网页必须能脱口答出**：
  1. MyBatis-Plus 分页插件底层如何拦截并改写 SQL？什么场景更适合手写 MyBatis XML 动态 SQL？
  2. `RequestIdFilter`、`JwtAuthenticationFilter`、`@PreAuthorize` 在一次请求中的先后顺序是什么？Filter 和 Interceptor 有什么区别？
  3. 工单状态更新与 `ticket_action_log` 写入绑定了 `@Transactional`，哪些写法会导致事务悄悄失效？

---

### R3 · Redis + RabbitMQ（第 3 优先级 · 核心中间件亮点区）

- **Redis 主读**：[小林 coding · 图解 Redis](https://xiaolincoding.com/redis/)
  - **必看章节**：数据类型与底层结构（重点 SDS、listpack、**跳表 SkipList**）→ 持久化（RDB COW / AOF 重写 / 混合持久化）→ 过期删除与 8 种内存淘汰策略 → **缓存穿透 / 缓存击穿 / 缓存雪崩** → **数据库与缓存一致性（Cache-Aside）** → 单线程模型与 6.0 多线程 IO → 主从/哨兵/Cluster 概念
  - **速刷补充**：[JavaGuide · Redis 常见面试题](https://javaguide.cn/database/redis/redis-questions-01.html) ｜ [二哥面渣逆袭 · Redis 篇](https://javabetter.cn/sidebar/sanfene/redis.html)
- **RabbitMQ 主读**：
  - [JavaGuide · RabbitMQ 常见面试题](https://javaguide.cn/high-performance/message-queue/rabbitmq-questions.html)
  - [JavaGuide · 消息队列通用面试题（含选型对比）](https://javaguide.cn/high-performance/message-queue/message-queue.html)
  - **必看章节**：Topic 路由（`*` vs `#`）、消息不丢失（Confirm/Return + 持久化 + 手动 ACK）、消费幂等、顺序性、消息积压、TTL + 死信队列（DLX）、RabbitMQ vs RocketMQ vs Kafka 选型对比。
- **合上网页必须能脱口答出**：
  1. Cache-Aside 除了空值防穿透和随机 TTL 防雪崩，热点 Key 失效引发的**缓存击穿**怎么解决（互斥锁 vs 逻辑过期）？
  2. 单机 20 并发压测中 Redis（`2246.8 req/s`）与直查 MySQL（`2143.8 req/s`）差距不大，原因是什么？真实高并发场景下 Redis 的核心价值在哪？
  3. 什么时候用数据库乐观锁，什么时候必须上 Redis 分布式锁（`SET NX EX` + Lua / Redisson WatchDog）？
  4. `@TransactionalEventListener(AFTER_COMMIT)` 投递 MQ 时如果 MQ 恰好故障怎么兜底（本地消息表 Outbox）？TTL + 死信队列在多档位超时场景下为何会出现队头阻塞、如何演进？

---

### R4 · Java 21 基础集合 + JUC 并发编程（第 4 优先级）

- **主读（Java 核心最强组合）**：
  - [二哥面渣逆袭 · Java 基础篇](https://javabetter.cn/sidebar/sanfene/javase.html)（只挑高频：`equals`/`hashCode`、String、泛型擦除、反射、异常体系）
  - [JavaGuide · Java 21 新特性速览](https://javaguide.cn/java/new-features/java21.html)（5 分钟了解虚拟线程、Record、Switch 模式匹配）
  - [二哥面渣逆袭 · Java 集合篇](https://javabetter.cn/sidebar/sanfene/collection.html)（重点死磕 **`HashMap`** 与 **`ConcurrentHashMap`**、`ArrayList`/`LinkedList`）
  - [二哥面渣逆袭 · Java 并发编程（JUC）篇](https://javabetter.cn/sidebar/sanfene/javathread.html)
- **速刷补充**：[JavaGuide · Java 并发常见面试题](https://javaguide.cn/java/concurrent/java-concurrent-questions-01.html)
- **JUC 必看章节**：线程状态、JMM 与 `volatile`、`synchronized` 锁升级 vs `ReentrantLock`、**`AtomicInteger`（CAS / ABA / `LongAdder`）**、**AQS 与 `CountDownLatch`**、**`ThreadPoolExecutor` 7 参数与拒绝策略**、**`ThreadLocal` 原理与内存泄漏**。
- **合上网页必须能脱口答出**：
  1. 50 线程并发派单测试里用到的 `CountDownLatch` 和 `AtomicInteger`，底层分别是怎么实现的？
  2. `ThreadLocal` 为什么会导致内存泄漏？这与 `RequestIdFilter` 中 `SLF4J MDC` 必须在 `finally` 里清理有什么直接关系？
  3. `HashMap` 为什么容量是 2 的幂？`ConcurrentHashMap` 1.7 和 1.8 分别是怎么保证线程安全的？线程池 7 参数与任务执行流程是什么？

---

### R5 · JVM 核心 + 计算机网络 + Docker / Linux 工具链（第 5 优先级）

- **JVM 主读**：[二哥面渣逆袭 · JVM 篇](https://javabetter.cn/sidebar/sanfene/jvm.html)
  - **必看章节**：运行时数据区与常见 OOM、对象创建与内存布局、GC Roots 可达性分析、三大回收算法与三色标记法、CMS/G1/ZGC 对比、双亲委派（含打破场景）、`jstack`/`jmap`/`jstat`/`Arthas` 排查 CPU 飙高与 Full GC。
  - **可跳过**：字节码指令集细节、大量冷门调优参数。
- **计算机网络主读**：[小林 coding · 图解网络](https://xiaolincoding.com/network/) ｜ 速刷：[二哥面渣逆袭 · 计算机网络篇](https://javabetter.cn/sidebar/sanfene/network.html)
  - **必看章节**：键入 URL / 发起 API 请求全过程、HTTP 状态码（重点 `400/401/403/404/409/500/502/503/504`）、HTTP 1.1/2.0/3.0、Cookie/Session/Token/JWT、**HTTPS TLS 握手**、**TCP 三次握手与四次挥手（`TIME_WAIT` 2MSL）**、可靠传输与拥塞控制。
- **Docker & Linux 速查**：
  - [JavaGuide · Docker 入门与高频](https://javaguide.cn/tools/docker/docker-intro.html)
  - [二哥面渣逆袭 · Linux 篇](https://javabetter.cn/sidebar/sanfene/linux.html)（重点掌握 `top`/`ps`/`ss`/`netstat`/`lsof`/`tail`/`grep`/`free`/`df`）

---

## 阶段 B：面试期自测 & 冲大厂加分

- **操作系统（大厂高频 `epoll` / 死锁 / 虚拟内存 / 零拷贝）**：[小林 coding · 图解系统](https://xiaolincoding.com/os/) ｜ 速刷：[二哥面渣逆袭 · 操作系统篇](https://javabetter.cn/sidebar/sanfene/os.html)
- **遇卡点查体系与源码**：[pdai · Java 全栈知识体系](https://pdai.tech/)
- **刷高频真题与场景题自测**：[面试鸭](https://www.mianshiya.com/)
- **查最新真实面经练口述**：[牛客网](https://www.nowcoder.com/)

---

## 站内关联入口

- [技能 To-do List 与验收记录](/learning/checklists/)：对照主线 `P01–P07` 核对算法、八股与项目表达进度。
- [阶段计划与求职冲刺](/learning/schedule/)：查看纯 Java 后端全线收官状态与当前求职冲刺安排。
- [设备运维工单项目文档](/learning/project-docs/)：结合真实接口、联合索引 `EXPLAIN`、并发测试与压测数据组织面试表达。
