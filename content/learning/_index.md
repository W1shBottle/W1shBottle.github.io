{
  "title": "学习",
  "description": "基于 Java / Spring Boot / MyBatis / MySQL / Redis / RabbitMQ 的设备运维工单后端路线：A1 → A2 → M1 Redis → M2 RabbitMQ，二期独立 Python Agent 后置。",
  "date": "2026-10-12T12:00:00+08:00",
  "lastmod": "2026-12-07T00:00:00+08:00",
  "draft": false
}

以现有 **Java 21 / Spring Boot / MyBatis / MySQL / Redis / RabbitMQ** 设备运维工单系统作为纯 Java 后端主线（**A1 业务闭环 → A2 工程规范与交付 → M1 Redis 缓存与幂等 → M2 RabbitMQ 异步解耦与死信队列**）：先把权限、事务、乐观锁、索引、缓存、消息队列、接口文档与部署压测彻底打透，不采用 Spring AI；AI / Agent 能力留待二期直接以独立 **Python（FastAPI + LangGraph）** 服务对接本项目的 OpenAPI、JWT、Redis 与 RabbitMQ。

此前 11-25 草案中的 Java 侧 AI 条目（`B01–B09`、`C01–C04`、`D01–D02`）已归档暂不执行，既有全部验收勾选（`J01–J06`）与跟练记录保持不变。

**纯 Java 后端 4 大里程碑（A1/A2/M1 Redis/M2 RabbitMQ/并发压测与 Docker Compose）已全线通关收官**：已完成 Redis Cache-Aside/幂等/JWT 登出黑名单、RabbitMQ `AFTER_COMMIT` 异步通知与 TTL+DLX 15 秒未派单 SLA 超时告警（手动 ACK + Redis 消费幂等）、50 线程并发派单乐观锁测试（5/5 全绿）、20 并发×1000 次缓存对比压测及 `Dockerfile` + `docker-compose.yml` 四容器一键编排实测；接下来转入力扣 Hot 100、八股原理与杭州 Java 后端日常实习投递准备。

[八股资料导航](/learning/bagu-guide/) · [技能清单](/learning/checklists/) · [阶段计划与求职冲刺](/learning/schedule/) · [12 月 4 日纯 Java 后端全线收官](/posts/ops-ticket-20261204/) · [项目文档](/learning/project-docs/) · [连续阅读版](/learning/downloads/reader.html) · [下载自学包](/learning/downloads/java-internship-self-study.zip)
