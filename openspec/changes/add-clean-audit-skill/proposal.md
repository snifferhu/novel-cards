# Proposal

## Why

`nc-清洗`(nc-clean) 把原始素材降噪、分片、分类后落盘，但**没有任何后置关卡确认这批产物是否收集完备**：段落漏切 / 截断、分片编号断裂、元数据（类型标签 / 来源 / theme 摘要 / lineage 谱系 ID）缺失、素材被路由到错误项目目录、`index.yaml` 登记与磁盘文件不一致（漏登记 / 幽灵条目）——这些缺陷会静默流入下游 `nc-检索` / 建卡 / 成稿，且单点人工复查极易漏检。需要一个**只读、多 subagent 交叉复核**的清洗后置审计技能，作为 nc-clean 的可选质检关卡，在素材入库前拦截物料完整性问题。

## What Changes

- **新增技能 `nc-清洗-核验`(nc-clean-audit)**：清洗后置物料完整性审计，由 **4 个并行 subagent 角色**交叉复核——① 分片审计（源文件↔分片，查漏切/截断/重复/空分片/编号连续性）② 元数据审计（类型标签合法性 nov/ref/int/log/rdr/ser/unc、来源/时间/theme 摘要/lineage 谱系 ID 缺失、跨项目错挂谱系）③ 目录路由审计（A 项目 inbox 产物误入 B 项目 material、unc 误入库、index.yaml 与磁盘文件数量匹配）④ 内容边界审计（仅 `--strict` 深度模式启用：同源多分片上下文矛盾、ser 谱系卷号/前后传/缩略稿/宣发冲突、nov 五感/空间硬冲突、ref 引文标记/论点断层、int 时序冲突）。
- **作用域对齐 nc-clean**：支持 `--scope=global|project`、`--file=<path>`、`--path=<dir>`、`--last-clean`（跟随上一次 nc-clean 批次，最高频）；开关参数 `--strict`（simple→deep）、`--fix-suggest`（出修复建议清单，不改文件）、`--unc-only`、`--silent`。
- **只读铁律 + fail 策略**：subagent 只发现/举证/写报告/给建议，MUST NOT 修改任何素材文件；结论 `PASS/WARN/FAIL`，**FAIL 时素材不写入 `index.yaml`**，卡住入库流程等待人工修复。
- **输出产物**：`history/audit/audit-report.md`（固定六段结构：基础信息含批次 ID / ✅通过 / ⚠️告警 / ❌错误 / 修复建议 / PASS-WARN-FAIL 结论），报告自带与 nc-clean 一一对应的批次 ID 便于回溯。
- **流水线接入**：方式 A 手动后置（`nc-clean --scope=project` 后 `nc-clean-audit --last-clean --strict`）；方式 B 自动串联（`nc-clean --scope=project --auto-audit`，清洗完成自动拉起本技能，FAIL 弹窗提示且不写 index）。
- **上下文收敛铁则**：subagent 复核只加载本次批次的清洗源文件 + 输出分片，不加载全库海量资产，控制算力开销、防止越查越发散。
- **与既有体系边界**：与 `nc-校阅`(nc-review) 区分——本技能是「清洗流水线物料质检」（管分片/目录/元数据/索引），nc-校阅 是「成品叙事/逻辑深度校阅」；本技能不做降噪/拆分/改写，兼容全部素材类型（不再只绑定小说素材）。
- **同步更新文档层**：`SKILL.md`（3.E 审计校验组速查表 + 路由规则 + 硬规则摘要追加一条只读审计铁律 + 触发场景）、`references/skill-catalog.md`（技能计数 33→34、六组 E 组新增行、双语别名映射 JSON、入参/产物表、auto_invokable 仍为 false）、`references/hard-rules.md`（审计类只读铁律扩列 nc-clean-audit）、`README.md` / `USAGE.md` 技能表与分组、`templates/skill-reference-zh.md` / `skill-reference-en.md` 备查总表、使用方工程 `agents.md` 引导文案（经 `nc-初始化` 模板 `templates/agents-zh.md` / `agents-en.md` 注入）。
- **无 BREAKING**：纯新增技能 + 文档/模板同步，存量工程与既有 33 技能行为不变；`--auto-audit` 为 nc-clean 新增可选参数，缺省不触发，旧调用行为逐字一致。

## Capabilities

### New Capabilities

- `clean-audit`: 新增 `nc-清洗-核验`(nc-clean-audit) 技能的完整契约——4 subagent 角色分工、5 种作用域解析、simple/deep 双模式、只读铁律、fail 策略（FAIL 不写 index.yaml）、audit-report.md 六段结构、批次 ID 关联、上下文收敛铁则、与 nc-校阅 的职责边界、流水线两种接入方式。

### Modified Capabilities

（无——本变更不改动既有 capability 的 requirement 语义。`skill-catalog` / `consumer-project-layout` 等现有 spec 若存在对应 requirement 需扩列新技能行，将在 specs 阶段以 delta 形式补充；当前 `openspec/specs/` 下仅有 book-lineage / install-onboarding / multi-work-management / repo-sync 四个 capability，均不涉及本技能行为契约。）

## Impact

- **文档/模板层（主要）**：`SKILL.md`（速查表/路由/硬规则摘要/触发场景）、`references/skill-catalog.md`（计数+分组+别名 JSON+入参产物表）、`references/hard-rules.md`（只读铁律扩列）、`README.md` / `USAGE.md`（技能表+分组+触发词）、`templates/skill-reference-zh.md` / `skill-reference-en.md`（备查总表）、`templates/agents-zh.md` / `agents-en.md`（使用方 agents.md 引导文案，经 nc-初始化 注入）。
- **技能集合计数**：面向用户六组技能从 33 → 34（E 审计校验组新增 nc-clean-audit）；auto_invokable 仍仅 `nc-量化`/`nc-图谱`/`nc-节奏` 三项，本技能为 `user_trigger_only`。
- **行为层**：nc-clean 新增可选 `--auto-audit` 参数（缺省关闭，向后兼容）；新增一个只读审计技能，不改任何既有检查语义、无存量数据迁移。
- **不受影响**：`.json` 图森林真值结构、`.html` 图谱、16+ 卡类型 schema、提案制铁律、其他 33 技能、`tools/nc_validate.py` 运行时（本技能走 subagent 纸面复核，不依赖该运行时）。
