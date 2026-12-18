# Spec Delta

## Purpose

定义 `nc-清洗-核验`(nc-clean-audit) 技能：作为 `nc-清洗`(nc-clean) 的可选后置只读质检关卡，由 4 个并行 subagent 角色交叉复核清洗产物的物料完整性（分片 / 元数据 / 目录路由 / 内容边界），输出结构化审计报告与修复建议，在素材入库前拦截收集不完备、放错位置、索引不一致等缺陷。本能力只发现与举证，绝不修改任何素材文件。

## ADDED Requirements

### Requirement: nc-clean-audit MUST 提供 5 种作用域解析且与 nc-clean 对齐

`nc-清洗-核验`(nc-clean-audit) SHALL 接受以下作用域入参之一，解析规则与 `nc-清洗`(nc-clean) 保持一致作用域：

- `--scope=global`：全局 inbox + 全局 material。
- `--scope=project`：当前项目 inbox + material（多书工程按 `--work <id>` 或 `active_work` 解析到指定作品子空间）。
- `--file=<path>`：指定单个素材文件核验。
- `--path=<dir>`：指定目录核验（如 `xxx/res/material`）。
- `--last-clean`：跟随上一次 `nc-clean` 批次，仅核验该批次输出的素材集合（最高频用法）。

MUST NOT 在多种作用域同时给出时静默合并；冲突时 fail-loud 提示作者显式二选一。

#### Scenario: 对上一轮清洗批次核验

- **WHEN** 作者执行 `nc-clean --scope=project` 后运行 `nc-clean-audit --last-clean`
- **THEN** 本技能仅加载该批次的清洗源文件与输出分片进行复核，不扫描全库其他素材

#### Scenario: 作用域冲突被拦截

- **WHEN** 作者同时传 `--scope=project --file=a.md`
- **THEN** 本技能报错要求显式选择单一作用域，不静默执行

### Requirement: nc-clean-audit MUST 以 4 个 subagent 角色并行交叉复核

`nc-清洗-核验` SHALL 将复核拆分为 4 个独立 subagent 角色并行执行（分片 / 元数据 / 目录路由 / 内容边界），由编排者汇总去重，避免单 agent 顺序跑导致的确认偏误与单点漏检。各角色的具体检查项见后续独立 requirement。

#### Scenario: 四角色并行分发

- **WHEN** 编排者解析出本批次文件清单后启动核验
- **THEN** 4 个 subagent 各自只拿自己维度的检查清单 + 收敛后的上下文并行执行，编排者汇总成 audit-report.md

### Requirement: nc-clean-audit 分片审计代理 MUST 核对源文件与分片完整性

分片审计代理 SHALL 核对原始源文件 ↔ 分片素材：段落丢失 / 截断 / 漏切、重复分片 / 空分片 / 碎片内容、分片编号连续性与命名规范。

#### Scenario: 检测到漏切

- **WHEN** 源文件某段落在所有分片中均未出现
- **THEN** 分片审计代理在报告 ❌ 错误清单中标记该段落漏切并给出源文件定位

### Requirement: nc-clean-audit 元数据审计代理 MUST 校验标签与谱系字段

元数据审计代理 SHALL 校验：类型标签合法性（nov/ref/int/log/rdr/ser/unc）、来源 / 时间 / theme 摘要 / lineage 谱系 ID 是否缺失、跨项目素材是否错误挂载谱系 ID。

#### Scenario: 类型标签非法

- **WHEN** 某分片 frontmatter 的 type 不在合法枚举内
- **THEN** 元数据审计代理标记该标签非法并列入 ⚠️/❌ 清单

### Requirement: nc-clean-audit 目录路由审计代理 MUST 校验落盘位置与索引匹配

目录路由审计代理 SHALL 检查：A 项目 inbox 产物是否误入 B 项目 material、unc 素材是否留在原 inbox 未误入库、`index.yaml` 登记条目与磁盘文件数量是否匹配（漏登记 / 幽灵条目）。

#### Scenario: 幽灵条目

- **WHEN** `index.yaml` 存在某条目但对应磁盘文件不存在
- **THEN** 目录路由审计代理标记为幽灵条目并列入 ❌ 错误清单

### Requirement: nc-clean-audit 内容边界审计代理 MUST 仅在 strict 模式启用且只做硬冲突

内容边界审计代理 SHALL 仅在 `--strict` 深度模式启用，检查同源多分片上下文矛盾 / 信息冲突、ser 谱系卷号 / 前后传 / 缩略稿 / 宣发素材信息冲突、nov 基础五感 / 空间硬冲突、ref 引文标记 / 论点断层、int 自省记录时序冲突。simple 模式下该代理 MUST NOT 执行，且 nov 类即便在 deep 模式也只做硬事实校验，MUST NOT 做性格标尺 / 剧情推演（属 nc-校阅 职责）。

#### Scenario: simple 模式跳过深度一致性

- **WHEN** 作者运行 `nc-clean-audit --last-clean`（默认 simple）
- **THEN** 仅运行分片 / 元数据 / 目录路由三类审计，内容边界审计代理不启用

#### Scenario: strict 模式追加深度审计

- **WHEN** 作者运行 `nc-clean-audit --last-clean --strict`
- **THEN** 额外启用内容边界审计代理，对同源分片做上下文矛盾与谱系 / 五感 / 引文 / 时序冲突校验

### Requirement: nc-clean-audit MUST 保持只读且 FAIL 时阻断入库

`nc-清洗-核验` 及其全部 subagent MUST 只读：只发现、举证、写报告、给建议，MUST NOT 直接修改、删除、移动任何素材文件或 `index.yaml`。所有修复动作仍交由 `nc-清洗` / 作者手动确认后执行。

结论为 `FAIL` 时，本技能 MUST 阻止对应素材写入 `index.yaml`（卡住入库流程），等待人工修复；`PASS` / `WARN` 时正常放行。`--fix-suggest` 仅输出绑定文件路径的修复建议清单，MUST NOT 自动应用。

#### Scenario: FAIL 阻断索引登记

- **WHEN** 审计结论为 FAIL（如检测到分片断裂或路由放错目录）
- **THEN** 本技能提示作者且该批素材不写入 `index.yaml`，直至修复后重新核验通过

#### Scenario: 修复建议不自动落盘

- **WHEN** 作者加 `--fix-suggest` 运行核验
- **THEN** 报告含逐条修复建议（每条绑定文件路径），但无任何文件被改动

### Requirement: nc-clean-audit MUST 输出固定结构的 audit-report.md

`nc-清洗-核验` SHALL 在当前作用域的 `history/audit/` 下产出 `audit-report.md`，固定六段结构：

1. 基础信息：核验时间、作用域、核验模式（simple/deep）、对应原始清洗批次 ID。
2. ✅ 校验通过清单。
3. ⚠️ 告警清单（低风险：摘要过短、标签缺失等）。
4. ❌ 错误清单（高风险：内容丢失、路由放错目录、分片断裂、谱系冲突）。
5. 修复建议（每条绑定对应文件路径，可直接复制给 `nc-清洗` 执行修正）。
6. 核验结论：`PASS` / `WARN` / `FAIL`。

报告 MUST 自带与 `nc-清洗` 一一对应的批次 ID，便于回溯历史哪一批素材出问题。`--silent` 时仅输出问题清单（⚠️/❌/修复建议/结论），省略 ✅ 通过段。

#### Scenario: 报告含批次 ID 关联

- **WHEN** 对某 `nc-clean` 批次运行核验
- **THEN** `audit-report.md` 基础信息段记录该批次 ID，与 `nc-clean` 批次一一对应

#### Scenario: silent 模式精简输出

- **WHEN** 作者加 `--silent` 运行核验
- **THEN** 报告仅含告警 / 错误 / 修复建议 / 结论四段，不含 ✅ 通过清单

### Requirement: nc-clean-audit MUST 收敛复核上下文至本批次

`nc-清洗-核验` 的 subagent 复核上下文 SHALL 仅加载本次批次的清洗源文件 + 输出分片，MUST NOT 加载全库海量资产，以控制算力开销并防止越查越发散。

#### Scenario: 不扫描全库

- **WHEN** 以 `--last-clean` 核验
- **THEN** subagent 仅读取该批次的源文件与分片，不遍历工程内其他无关素材

### Requirement: nc-clean-audit MUST 与 nc-校阅 职责分离且兼容全部素材类型

`nc-清洗-核验` SHALL 定位为「清洗流水线物料完整性审计」（管分片 / 目录 / 元数据 / 索引一致性），与 `nc-校阅`(nc-review) 的「成品叙事 / 逻辑深度校阅」明确区分；本技能 MUST NOT 做降噪 / 拆分 / 改写。本技能 SHALL 兼容全部素材类型（nov/ref/int/log/rdr/ser/unc），不再只绑定小说素材。

#### Scenario: 非小说素材亦可核验

- **WHEN** 对 rdr（读者反馈）/ log（日志）类素材运行核验
- **THEN** 本技能正常执行分片 / 元数据 / 目录路由审计，不因非小说类型而拒绝
