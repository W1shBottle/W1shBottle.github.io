---
title: "设备运维工单开发 — 21 MyBatis 动态分页、设备接口与四层职责复盘"
description: "落地通用分页模型 PageResult<T> 与 MyBatis XML 动态 SQL，完成 GET /api/v1/tickets 组合筛选分页实测；零模板独立交付 GET /api/v1/devices 启用设备接口，并理清 Controller/Service/Repository/Mapper 分层边界。"
date: 2026-12-01T23:20:00+08:00
draft: false
tags: ["Java", "设备运维工单", "Spring Boot", "MyBatis", "Spring Security", "SQL", "架构分层", "学习笔记"]
learning_series: "ops-ticket"
series_title: "设备运维工单开发"
series_order: 21
chapter_title: "MyBatis 动态分页、设备接口与四层职责复盘"
---

> 接续[上一篇：接口路径收口与列表三角色隔离](/posts/ops-ticket-20261128/)。今天继续推进**第 14 周 A2 工程规范收口**：把 `GET /api/v1/tickets` 升级为带 `status`、`keyword`、`page`、`size` 的 MyBatis XML 动态筛选分页接口，零模板独立写出启用设备查询接口 `GET /api/v1/devices`，最后把困扰许久的 `Controller / Service / Repository / Mapper` 四层职责和接口意义彻底理通。

## 1 通用分页包装类 `PageResult<T>`

上一篇已经确定，加上分页后不能只返回 `List<TicketSummary>`，需要把当前页数据和分页信息打包在一起返回给前端：

- 在 `dto/` 下新建泛型类 `PageResult<T>`，包含 5 个字段：`items`（`List<T>`）、`page`、`size`、`total`、`totalPages`；
- `<T>` 是类型占位符：装工单就是 `PageResult<TicketSummary>`，以后装设备或其他列表直接复用同一个类；
- 总页数在构造器里用整数向上取整公式计算：`this.totalPages = total == 0 ? 0 : (total + size - 1) / size;`（例如 5 条数据每页 2 条，`(5 + 1) / 2 = 3` 页，刚好整除时也不会多算 1 页）。

## 2 MyBatis XML 动态 SQL 与组合筛选分页

以前 `TicketMapper` 里的 SQL 条件都是固定的，用 `@Select` 注解很顺手；但现在 `reporterId`、`assigneeId`、`status`、`keyword` 4 个条件都是**可选的**，用注解写死组合会爆炸，因此正式引入 MyBatis XML 动态 SQL：

1. **开启 XML 扫描**：在 `application.properties` 末尾加上 `mybatis.mapper-locations=classpath:mapper/*.xml`，告诉 MyBatis 启动时去 `src/main/resources/mapper/` 下加载 XML 并与同名 Mapper 接口方法配对。
2. **拆成两条查询**：在 `TicketMapper` 声明两个不带 `@Select` 的方法（多参数用 `@Param` 贴标签给 `#{...}` 对号入座，`reporterId`/`assigneeId` 用允许为 `null` 的包装类 `Long`）：
   - `searchSummaries(...)`：按 `LIMIT #{size} OFFSET #{offset}` 查当前页 `items`；
   - `countSummaries(...)`：执行 `SELECT COUNT(*)` 查满足同样筛选条件的总条数 `total`。
3. **编写 `TicketMapper.xml`**：
   - 用 `<sql id="ticketFilterWhere">` + `<where>` + 4 个 `<if>` 抽出公共过滤条件，其中关键词模糊搜索写成 `AND title LIKE CONCAT('%', #{keyword}, '%')`（继续用 `#{}` 预编译防 SQL 注入），`<where>` 会自动处理“无条件时不生成 WHERE”以及“删掉首条多余 AND”；
   - `searchSummaries` 和 `countSummaries` 通过 `<include refid="ticketFilterWhere"/>` 复用同一份条件，保证列表与总数口径完全一致。
   - **代码复核踩坑**：写 `countSummaries` 时复制粘贴把 `id` 写重成了 `searchSummaries`，还多留了 `ORDER BY id DESC` 和 `LIMIT #{size} OFFSET #{offset}`（查总数不需要排序，更不能加 `LIMIT` 且方法本身没有这两个参数），及时修正。

## 3 Service 短路优化、Controller 校验与 Apifox 实测

把 `searchSummaries` / `countSummaries` 透传过 `TicketQueryRepository` 与 `DatabaseTicketRepository` 后，在 `DatabaseTicketQueryService.searchSummaries(...)` 里完成分页编排：
- 先查 `total = countSummaries(...)`；
- 如果 `total == 0`，直接 `return new PageResult<>(List.of(), page, size, 0);` 短路返回空列表，省掉一次无意义的列表 SQL；
- 否则计算 `long offset = (long) (page - 1) * size;` 再查当页 `items` 并包装返回。

在 `DatabaseTicketController.findAllSummaries(...)` 里接入 4 个 `@RequestParam` 并做参数校验：
- 校验 `page < 1` 或 `size < 1 || size > 100` 返回 `400`；
- 对 `status` 清洗后借助 `TicketStatus.valueOf(normalizedStatus)` 校验合法性（非法状态自动抛 `IllegalArgumentException`，捕获后转 `400`）；
- **代码复核踩坑**：初版误把 `keyword` 也拿去调了 `TicketStatus.valueOf(...)`（`keyword` 是任意标题搜索词，只需 `trim()` 后空白当 `null`）、把 `normalizedStatus` 定义在 `if` 块内部导致外部不可见、用 `== ""` 比较字符串并漏了一个 `}`，且下方角色分流还留着返回 `List` 的旧方法。全部修正为给 `reporterId` / `assigneeId` 赋值后统一调用 `databaseTicketQueryService.searchSummaries(...)`。

重启应用后在 Apifox 实测全部符合预期：
- `admin_a` 请求 `GET /api/v1/tickets?page=1&size=2`：返回最新 2 条工单（`id: 6`、`id: 5`，`ORDER BY id DESC`），`page: 1`、`size: 2`、`total: 5`、`totalPages: 3`；
- 组合筛选 `?status=OPEN&keyword=打印机` 与不同角色隔离正常；
- 非法参数 `?page=0`、`?size=101`、`?status=INVALID` 均返回 `400`。

## 4 零模板独立交付 `GET /api/v1/devices`

为前端报修选择设备（以及下周 Redis 设备缓存）补上启用设备查询接口。这次在没有代码模板的情况下，自己独立新建了 4 个文件：
- `dto/DeviceItem.java`（`id`、`code`、`name`、`location`）；
- `mapper/DeviceMapper.java`（`SELECT id, code, name, location FROM device WHERE enabled = 1 ORDER BY id ASC`）；
- `service/DeviceQueryService.java`（构造器注入 `DeviceMapper`）；
- `controller/DeviceController.java`（`@RequestMapping("/api/v1/devices")` + `@PreAuthorize("hasAnyRole('ADMIN', 'REPORTER', 'ENGINEER')")`）。

Apifox 实测一次通过：
- `reporter_a` 请求 `GET /api/v1/devices` → `200`，只返回启用的 2 号空调和 3 号打印机（自动排除停用的 1 号投影仪）；
- 不带账号密码请求 → `401`。
（复核仅发现 `DeviceController` 有一行未使用的 `DeviceMapper` 导入待顺手清理。）

## 5 复盘四层职责与 `Repository` 接口的意义

写完 `DeviceQueryService → DeviceMapper` 后，顺带把项目中一直有点模糊的分层问题彻底理清：
- **`Mapper`**：只管发**单条 SQL**；
- **`Repository`（按需增加）**：管**底层数据存取封装**——比如 `DatabaseTicketRepository` 负责把 DTO 转换成带校验的领域对象 `Ticket`、封装创建回查，以及后续组合 Redis + MySQL 缓存；像 `DeviceMapper` 这种简单单表查，真实 Spring Boot + MyBatis 项目通常直接 `Service → Mapper`，不必硬套一层纯传话的 `Repository`；
- **`Service`**：管**业务流程编排、跨表 `@Transactional` 事务与业务规则**（例如今晚的“先 `count` 为 0 短路再查页”，以及之前的“更新工单 + 写审计日志同事务”）；
- **`Controller`**：只管 **HTTP 进出**（接参数、取登录身份、返回 JSON 与状态码）；
- **为什么 `Repository` 拆接口 + 实现类**：核心是**面向接口编程（解耦）**——替换底层存储（内存 → 文件 → 数据库 → 叠加缓存）时 `Service` 无需改代码；同时拆成读接口 `TicketQueryRepository` 与写接口 `TicketWriteRepository`，能在编译期就防止查询服务误调写方法。对于确定只有单一实现的简单类，则无需为凑模式硬建接口。

## 6 这次完成到哪里与下一步

- **本次亲手完成并验收**：通用泛型分页 `PageResult<T>`、`TicketMapper.xml` 动态 SQL 与 `GET /api/v1/tickets` 组合筛选分页实测；零模板独立交付 `GET /api/v1/devices` 并通过实测；理清四层职责与面向接口设计取舍。
- **尚未完成的边界**：`DatabaseTicketController` 仍直接注入 `UserMapper` 并存在重复判空与异常分支；尚未接入 `@Valid`、自定义 `LoginUser`、统一返回体 `Result<T>` 及联合索引 `EXPLAIN` 实测。
- **下一步（第 14 周 · Step 4）**：给 `DatabaseTicketController` 瘦身（自定义 `LoginUser` + `@Valid` + 统一返回体 `Result<T>`），随后补 `ticket` 高频联合索引并用 `EXPLAIN` 实测优化前后执行计划。

继续查看[学习进度](/learning/#progress)、[技能清单](/learning/checklists/)和[项目设计](/learning/project-design/)。
