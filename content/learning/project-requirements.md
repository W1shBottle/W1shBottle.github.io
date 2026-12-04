{
  "title": "工单项目需求与开发计划",
  "description": "三角色四态业务闭环、工程规范与 Redis/RabbitMQ 演进计划（二期独立 Python Agent 后置）。",
  "date": "2026-10-21T00:00:00+08:00",
  "lastmod": "2026-12-04T00:00:00+08:00",
  "weight": 170,
  "group": "project-docs",
  "draft": false
}

[返回项目首页](/learning/project-docs/) · [设计](/learning/project-design/) · [运行与验收](/learning/project-verification/)

核对日期：2026-12-04。截至 2026-12-04，项目已**全线通关纯 Java 后端全部 4 大里程碑（A1/A2/M1 Redis/M2 RabbitMQ/并发压测与 Docker Compose 一键编排）**：真实 MySQL 四态闭环、`LoginUser` + `@AuthenticationPrincipal`、`@Valid` + `Result<T>`、`RequestIdFilter` + MDC、OpenAPI 3（10 接口）、3 条联合索引 `EXPLAIN`、Redis Cache-Aside + `X-Request-Id` 幂等 + JWT 登出黑名单、RabbitMQ `AFTER_COMMIT` 异步通知 + TTL/DLX 15 秒超时告警 + 手动 ACK + Redis `messageId` 消费幂等、50 线程并发派单乐观锁测试（5/5 全绿）、本机缓存对比压测及 `Dockerfile` + `docker-compose.yml` 四容器一键部署均已实测通过。历史章节保留当时的学习快照。

## 1. 项目背景与目标用户

以园区或实验室的设备故障为场景：报修人提交故障，管理员派给工程师，工程师处理后交给报修人验收。使用模拟数据，不接入真实硬件。

| 后续 Web 角色 | 计划权限 |
| --- | --- |
| 报修人 REPORTER | 提交工单、查看自己的工单、验收通过（评论与驳回延后） |
| 工程师 ENGINEER | 查看分给自己的工单、提交处理结果 |
| 管理员 ADMIN | 查看工单、派单（首版设备使用初始化数据） |

Java 当前没有用户实体、登录或权限检查；SQL 已有 app_user 表，不能据此认定已实现认证。文件版 `Ticket.assign` 接受正整数工程师编号，不验证目标用户是否存在或具有工程师角色；数据库派单 SQL 会检查目标用户的工程师角色与启用状态，但尚无操作人认证授权。

## 2. 当前需求及验收口径

| 编号 | 需求 | 当前状态与验收口径 |
| --- | --- | --- |
| R01 | 创建工单 | 已实现；显式编号必须 > 0；标题非 null，trim 后非空且 length ≤ 50；初始 OPEN、处理人 null |
| R02 | 修改标题 | 已实现；复用创建时的标题规则；失败保留原标题，已有 6 个 JUnit 场景 |
| R03 | 服务管理工单 | 已实现；拒绝 null 和重复编号，重复添加不能覆盖旧工单 |
| R04 | 编号查询 | 已实现；当前 Service 找到返回工单引用，找不到返回 null；新 Repository 使用 Optional 表示查询结果 |
| R05 | 状态筛选 | 已实现；拒绝 null 状态；无匹配返回空列表；结果按插入顺序排列 |
| R06 | 派单 | 已实现；工程师编号 > 0，仅 OPEN 可派单；成功修改处理人和状态；失败保留原值 |
| R07 | 多张工单写文件 | 已实现；UTF-8 保存 count 和四个字段；空列表存为 count=0 |
| R08 | 文件读回列表 | 已实现；读取必要字段，检查数字、状态、非负 count 和重复编号；错误包含字段或记录信息 |
| R09 | 校验并恢复工单 | 已实现；Ticket.restore 复用编号标题校验，检查状态与处理人一致性；恢复失败会补充 ticket.i 上下文 |
| R10 | 恢复服务 | 已实现演示；完整加载后逐张加入新服务；出错不返回部分列表，没有整体替换已有服务的专用接口 |
| R11 | 自动接续编号 | 已实现 create(String title)；空服务从 1 开始，否则最大现有编号加 1；先构造再加入，非法标题不增加记录 |
| R12 | 首次启动与坏存档处理 | 已接入 ConsoleApp；缺文件使用空仓库；其他读取或内容错误提示并停止启动，不保存覆盖坏档 |
| R13 | 完整重启与原文件保护 | 第二周验收完成；恢复字段、状态、筛选、特殊字符并新建编号 4；坏档启动前后哈希一致，证据范围见验收文档 |
| R14 | 通过接口组织存储 | Service 已通过构造器接收 TicketRepository；内存、文件两种实现复用业务规则 |
| R15 | 自动保存与恢复 | 文件仓库构造时读取；add/update 修改内存后保存全部工单；重新创建仓库可恢复最终数据 |
| R16 | 控制台交互 | 已实现创建、查看全部、改标题、派单、关键词查询、退出；数字或业务输入错误提示后返回菜单 |
| R17 | 关键词查询 | 拒绝 null 和 trim 后空白；标题包含匹配，区分大小写；无结果返回空列表 |
| R18 | 可执行 JAR | 已配置 ConsoleApp 入口；Java 21 构建，支持 java -jar；运行存档相对于工作目录 |
| R19 | Web问候与查询参数 | 已作为入门练习完成；2026-11-15 按学习者要求移除 HelloController，历史学习记录保留 |
| R20 | HTTP工单查询 | Web已接文件仓库；详情200/未知404、列表与可选关键词筛选；非法关键词400，课堂GET已验 |
| R21 | HTTP创建工单 | DTO接JSON标题，Service校验与文件自动保存，成功201；空白标题400且数量不变由学习者反馈 |
| R22 | 基础统一错误响应 | ErrorResponse与GlobalExceptionHandler已实现；请求体转换错误400、空白标题400、未知工单404和方法参数类型错误400均有学习者反馈，带message；尚未覆盖全部异常分支 |
| R23 | MyBatis只读查询与对象映射 | 已接通单列、`TicketSummary`多列与列表、`assigneeId`自动映射、`Ticket.restore`领域转换；学习者反馈列表200与编号1/3 JSON。正式业务仍走文件仓库，领域接口以源码核对为主 |
| R24 | 数据库创建 | `POST /api/db/tickets` 已接通 DTO、命令 Service、仓库与 MyBatis INSERT；学习者曾请求得到自增编号 9，助手另做请求矩阵。11 月 13 日补充创建事务保护；完整状态流及独立验收仍待完成，派单成功路径见 R25 |
| R25 | 数据库派单 | Mapper、仓库/Service、请求 DTO 和 Controller 源码已写；SQL 含工程师角色及启用条件，0 行按工单存在性返回 404 或 409；学习者已在隔离 H2 验证成功路径，操作人权限、完整版本冲突和真实 MySQL 隔离集成验证待完成 |

标题长度按 Java `String.length()` 的 UTF-16 代码单元计数，不按用户感知字符数计数。文件版自动编号面向单线程练习；数据库创建已有自增编号，但业务级并发和重复请求保护尚未完成。

## 3. 状态规则

| 操作 | 前置状态 | 成功后 | 实现状态 |
| --- | --- | --- | --- |
| 创建 | 无 | OPEN | 已实现（自动取登录人 `reporterId`） |
| 派单 | OPEN | IN_PROGRESS | 已实现（`ADMIN` + `expectedVersion` + 审计日志事务） |
| 提交处理结果 | IN_PROGRESS | RESOLVED | 已实现（指定 `ENGINEER` + `expectedVersion` + 审计日志事务；处理说明 `note` 第 14 周补齐） |
| 验收通过 | RESOLVED | CLOSED | 已实现（原 `REPORTER` + `expectedVersion` + 审计日志事务） |
| 验收驳回 | RESOLVED | IN_PROGRESS | 延后，首版不做 |

`RESOLVED`、`CLOSED` 已定义，恢复入口可以重建这两种状态，但相应的业务流转方法尚未实现。`rename` 当前仅校验标题，完整的关闭后变更限制尚未实现。后续通过有业务含义的方法流转状态，再引入操作者权限和日志。

## 4. 仓库接口约定

| 方法 | 约定 | 实现与验证范围 |
| --- | --- | --- |
| add | 拒绝 null、重复编号；不得覆盖原记录 | 两种实现通过内存仓库执行校验；内存新增、重复和 null 已有 JUnit |
| findById | 存在返回包含对象的 Optional，不存在返回空 Optional | 内存已有 JUnit；Service 用 orElse(null) 保留原调用约定 |
| findAll | 返回按插入顺序排列的新列表 | 内存列表结构隔离已有 JUnit；元素仍共享引用，修改后需显式 update |
| update | 仅替换已有编号；拒绝 null 和不存在编号 | 内存成功替换、未知编号拒绝已有 JUnit；update(null) 作为已理解的同类练习跳过，未计入测试 |

FileTicketRepository 查询复用内部内存仓库，新增/更新后保存文件。构造器只在缺文件时以空仓库继续，其他 IOException 向外抛出，内容错误以 IllegalArgumentException 抛出。保存时 IOException 包装为 UncheckedIOException；ConsoleApp 提示并退出。

文件写入失败不保证内存回滚，不能把这一实现解释成事务仓库。共用流程 Demo 已验证两种实现创建、查询、改标题和派单的结果一致，并验证新文件仓库恢复；这不代表所有仓库契约都有双实现自动测试。

## 5. 本次现状审查与取舍

| 内容 | 实际证据 | 调整 |
| --- | --- | --- |
| 对象、集合、异常、仓库接口、文件恢复、ConsoleApp | 原控制台业务保留，新增Web启动类与两个Controller练习 | 保留原业务，Web已注入Service/文件仓库，数据库实现仍待学 |
| 测试 | 25 项 JUnit：原有 17 项与助手本次新增的 8 项事务、接口、边界测试 | H2 为隔离测试库，不代表真实 MySQL 已再次验证；后续补业务风险，不机械重复断言 |
| MySQL / JDBC | 三表、SQL/JDBC跟练；数据库查询和创建已有 HTTP→Service→Repository→MyBatis 链路 | 正式 `/api/tickets` 仍用文件；数据库完整业务流未完成 |
| 主流程 | 当前只有创建、改名、派单；RESOLVED/CLOSED 只是枚举/恢复支持 | 补 resolve 与 accept；不因枚举存在而标完成 |
| Web、认证、事务、并发 | 文件版及数据库版查询/创建已接通；数据库创建由助手补事务；version已做SQL/JDBC实验 | 授权、完整业务事务和并发能力仍待实现及学习 |
| AI、RAG、Agent | 无实现、无已验证模型配置 | Y做Python基础，B做真实模型调用，G做只读工具Agent，C做检索评测；均尚未实现 |

现有结构规模适合继续学习。复杂度主要来自旧计划范围，不需要把控制台重写成多个服务。项目具备功能与学习者掌握必须分别记录：助手曾修复 Service 接线，需独立修改确认；用户已解释引用、Map 覆盖、最大编号和路径等，不等于已掌握事务或后端框架。

## 6. 第一版最小功能范围（计划，尚未实现）

一条闭环：**报修人创建 → 管理员派单 → 指定工程师提交处理说明 → 原报修人验收关闭**。主状态仍是 OPEN→IN_PROGRESS→RESOLVED→CLOSED。

- 三角色固定，种子用户/设备；无公开注册、复杂组织、设备维护后台。
- 创建绑定启用设备，身份来自会话；标题、描述分别校验；不能冒充报修人。
- 详情/列表按当前用户可见范围查询；支持必要的标题、状态筛选及有限分页。
- 派单检查管理员身份、工程师存在/角色/启用状态、OPEN 和期望版本。
- 处理说明非空且有长度上限，只能由该工单当前工程师提交；验收只能由原报修人执行。
- 状态变更与必要操作日志同事务；仅合法迁移，CLOSED 不再变更。
- 必要登录、参数错误、无权访问、不存在、重复请求和版本冲突均有可解释的响应。
- 先通过接口工具演示；可随后增加登录、列表/创建、详情/操作三个简洁页面，不要求学习大型前端框架才接 AI。

最小表结构为现有 app_user、device、ticket，随后增加 **ticket_action_log**。处理说明存 resolve 操作记录的 note，详情读取操作记录；暂不新增 ticket_comment 或 ticket_resolution。现有 SQL 不在本次重建或自动执行。

创建用 requestKey 防止重复提交：同一用户、同一动作、同一个 key 的相同输入返回原 ticketId；不同输入返回 409。存请求摘要用于比较，不以“标题相同”判重。并发重复日志唯一约束冲突必须回滚本次新工单，再查已完成操作。其他状态操作先以 expectedVersion＋前置状态条件更新；重复/竞争失败返回 409、不新增重复日志。具体设计见 design.md 第 10 节。

## 7. Java工单＋Python Agent阶段计划（2026-11-14）

Java工单后端（A）与Python基础（Y）并行 → Python模型调用（B）→ 只读Agent（G）→ 知识检索与评测（C）→ 按条件与Java联调。

| 阶段 | 亲手交付 | 达标证据 |
| --- | --- | --- |
| A Java工单业务 | 读懂现有事务与数据库创建；逐步完成派单、状态与必要鉴权 | 能独立画请求链并解释回滚；派单接口、失败分支及授权按实际结果记录 |
| Y Python基础 | venv、数据结构、函数/异常、JSON/HTTP；用虚构工单写查询小程序 | 自己写并调试按ID查询和空结果；解释Java Map/List与Python dict/list的区别 |
| B Python模型调用 | 先用虚构数据请求一个模型，返回摘要和待补充信息；模拟错误 | 保存真实调用与模拟测试各一份证据，校验结构、超时与错误；没有API时仅标契约测试 |
| G Python只读Agent | 先对假数据接查询工具，完成查找→追问/详情→回答，记录步骤 | 真实模型发出工具调用、Python执行；无结果、坏参数、超时和步数限制可复现 |
| C 资料与评测 | 维护少量自编设备资料，检索并引用；用固定任务集改进 | 引用可定位；区分检索、工具、生成错误，记录真实样本数、耗时与用量 |
| L 安全联调 | Java提供经授权的只读工单接口，Python通过HTTP调用 | 隔离演示数据、真实身份与授权已验证；无权请求不能读取；超时/故障可解释 |

A/Y可以并行；Python虚构数据实验可提前，真实工单联调必须先完成认证和资源授权。

## 8. 接续任务与已有进展

截至2026-11-14核对源码与学习记录：文件版Web已有查询和创建；MyBatis数据库练习接口已有查询、创建和自增主键回填。学习者11月9日跟练并亲自POST得到id=9；11月13日助手为创建过程补事务，并在隔离H2环境运行25项JUnit与17个Demo，这不代表本人已独立掌握，也不等于真实MySQL复测。派单Mapper条件UPDATE、仓库和Service方法已有部分代码，但Controller派单接口、状态冲突与端到端验收未完成。认证授权、解决/验收、Python Agent与真实模型调用均未完成。

先用已看过的Python课程少量复习字典和函数，再用2—3条虚构工单写find_ticket查询和查无结果；根据实际卡点回看对应章节。随后复用或按需要搭建模型客户端，让模型请求只读工具、程序执行并回传结果。Java线继续理解数据库创建事务与派单，不接入真实敏感数据。

Python前几项：配置venv→使用虚构工单练list/dict与状态筛选→写查询函数/错误处理→JSON/HTTP→FastAPI最小只读接口。具体单元与验收见学习阶段计划；先不对真实数据库做Python写入。

## 9. Python模型、Agent与Java联调（计划）

模型客户端由Python实现，先发送自编虚构工单并生成结构化summary/category/missingInformation。校验字段、超时和错误，模型配置通过环境变量提供；模拟服务与真实模型调用分开记录。模型建议不自动写回，模型调用不放在数据库写事务内。

Agent先对假数据使用 `list_tickets`/`find_ticket` 等有限只读工具，从单次调用到多步追问，控制调用次数、时间、结果条数并记录步骤；不允许任意SQL或系统命令。按需引入LangChain/LangGraph，随后加入虚构资料检索与引用，固定案例评测。

联调先使用隔离演示数据、本机HTTP；访问真实用户工单前由Java执行认证、角色与归属授权，并建立可信服务间身份传递，不能以模型输出或用户自报ID作为授权。写操作、MCP、多Agent与模型训练后置。

AI辅助编程与产品AI是不同能力：本人追踪调用链、独立改一个小需求并验证；代码存在和助手测试不自动代表掌握。

## 10. 延后项和验收记录

评论、验收退回、独立处理记录表、统计看板、完整设备用户管理、缓存、MQ、微服务、Kubernetes、本地模型训练/部署、多Agent都不阻挡Python原型；Python Agent服务是本路线后续目标。线程/集合/算法仍作为短时基础训练；遇到真实并发问题再深入。

最新构建和阶段检查表见 [运行与验收](/learning/project-verification/)。保留旧 Demo 和学习记录；不为了新路线删除成果，也不把尚未实施的 Web/AI 任务标为已掌握。

## 19. 2026-11-09 数据库创建 POST

`POST /api/db/tickets` 的链路为：

```text
POST /api/db/tickets
→ CreateDatabaseTicketRequest
→ DatabaseTicketCommandService
→ TicketWriteRepository.create
→ TicketMapper.insertTicket
→ INSERT + @Options 自增主键
→ 回查 Ticket
→ 201 JSON
```

- 请求字段为 `title`、`deviceId`、`reporterId`，后两者对应数据库 `NOT NULL` 外键；
- 命令服务校验标题与编号后委托写仓库；
- `@Options(useGeneratedKeys=true, keyProperty="id", keyColumn="id")` 把自增主键回填到 `TicketInsert.id`；
- `affectedRows` 与 `insert.getId()` 分别表示影响行数和生成主键；
- 回查 `Ticket` 获取数据库默认状态与字段；
- 外键/标题 CHECK 错误由 `DataIntegrityViolationException` 统一转 400。

下一步：数据库派单 UPDATE（`WHERE id=? AND status='OPEN'`），并区分 404/409。

## 20. 2026-11-13 审查与学习接续

本次修复数据库创建的插入与回查事务、拒绝 JSON 小数转整数编号、文件存档重复编号、两数之和整数溢出，以及加载 Demo 的空指针提示。详见[全面检查记录](/learning/project-verification/#20-2026-11-13-隔离审查验证)。

先学习本次 `@Transactional` 为什么加在 `DatabaseTicketRepository.create`，自己沿 HTTP→Service→Repository→Mapper 解释一次成功与失败的路径，再继续数据库派单。助手写好的事务和测试不算个人验收。

## 2026-11-15 数据库查询分层整理

数据库查询统一经 `TicketQueryRepository → DatabaseTicketRepository → TicketMapper`；保留摘要 DTO 和领域对象两种已有形式，不删除练习接口或更改返回格式。摘要按原约定返回，领域对象仍经 `Ticket.restore` 校验。文件版和数据库版接口分别使用文件和 MySQL，不能因名称相近认定两者已可互换。

当前数据库派单 SQL 按工单编号、OPEN 状态和目标用户的工程师角色及启用状态条件更新，并递增版本；Controller 已提供成功与 400/404/409 分支。学习者已在隔离 H2 验证成功路径；本人失败分支练习、expectedVersion 比较、登录授权与真实 MySQL 隔离集成验证仍待完成。

## 21. 2026-11-25 至 11-28 四态闭环、安全事务落地与纯 Java 路线定稿

- **11-25 至 11-27 实测落地**：完成 `AppUser`、`UserMapper`、`DatabaseUserDetailsService`（MySQL `app_user` + BCrypt 登录）与 `@PreAuthorize` 角色限制；贯通 `expectedVersion` 乐观锁并落地指定工程师 `resolve` 与原报障人 `close`，在真实 MySQL 跑通四态闭环；清理早期文件/控制台旧代码并归位至标准 8 子包；补齐单条详情与日志查询三角色归属隔离、`POST` 创建自动取登录人，并新建 `ticket_action_log` 表在 `assign`/`resolve`/`close` 绑定 `@Transactional` 与 H2 外键失败回滚单测（4 项全绿）。
- **11-28 路线定稿**：明确不采用 Spring AI，取消原 Java 侧大模型与离线评测草案，全站统一采用 **第 1–17 周** 编号，接下来第 14–17 周收口纯 Java 后端：
  1. **第 14 周（A2 工程收口）**：收口 `/api/v1/tickets` 列表三角色归属隔离分页与 `/api/v1/devices`、补 `ticket` 高频联合索引与 `EXPLAIN`、瘦身 Controller（`@Valid`/`LoginUser`/`Result<T>`）、接入 OpenAPI 3 / Knife4j、SLF4J + MDC 与 Fat JAR / Tomcat 参数；
  2. **第 15 周（M1 Redis）**：JWT + Redis 登录态与黑名单、设备/工单 Cache-Aside 缓存（穿透/雪崩/删缓存）、`X-Request-Id` 防重幂等与限流、分布式锁对比；
  3. **第 16 周（M2 RabbitMQ）**：`AFTER_COMMIT` 状态变更异步通知、TTL + 死信队列（DLX）工单超时未派单告警、Publisher Confirm + 手动 ACK + `messageId` 消费幂等；
  4. **第 17 周（并发验证与部署交付）**：真实 MySQL 多线程并发派单测试与回滚测试、Docker Compose 一键编排、缓存前后压测对比与架构设计文档（含微服务演进方案）。
- **二期独立 Python Agent（后置）**：未来拓展 Agent 方向时另起独立 Python（FastAPI + LangGraph）服务，直接复用本 Java 项目的 OpenAPI、JWT、乐观锁、Redis 与 RabbitMQ。
