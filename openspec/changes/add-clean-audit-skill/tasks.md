# Tasks

## 1. 技能契约核心落地（references/skill-catalog.md）

- [x] 1.1 在 `references/skill-catalog.md` 顶部把「33 个 `nc-` 技能」改为「34 个」，并在 E 审计校验组表格新增一行：`| 34 | nc-清洗-核验 | nc-clean-audit | 清洗后置物料完整性审计（subagent 4 角色交叉复核）：分片/元数据/目录路由/内容边界；--strict 深度模式；只读，仅产出 audit-report.md，不改文件；FAIL 阻断 index.yaml 登记 | false | StoryWorld.audit() 的 clean 投影 | nc-clean 配套后置质检，user_trigger_only |`，验证：grep 到该行且 auto_invokable 列为 false
- [x] 1.2 在 skill-catalog 双语别名映射 JSON 中追加 `"nc-清洗-核验": "nc-clean-audit", "nc-clean-audit": "nc-清洗-核验"` 双向条目，验证：JSON 仍可被解析且含该双向键对
- [x] 1.3 在 skill-catalog §3「每技能入参与产物约定」表新增行：入参 = `--scope global/project` / `--file` / `--path` / `--last-clean` + `--strict`/`--fix-suggest`/`--unc-only`/`--silent`；产物 = `history/audit/audit-report.md`（六段结构，自带批次 ID），验证：表格含该行且产物路径为相对使用方工程根
- [x] 1.4 在 skill-catalog §4「技能职责不重叠原则」补一条：nc-clean-audit（物料质检）vs nc-校阅（成品叙事质检）分工，及「审计类技能铁律」扩列 nc-clean-audit，验证：grep 到 nc-clean-audit 出现在职责不重叠段与审计铁律段

## 2. SKILL.md 同步（速查表 / 路由 / 硬规则 / 触发场景）

- [x] 2.1 在 `SKILL.md` frontmatter description 的技能列举处补入 `nc-清洗-核验`（保持三键不变、无 opencode 专属字段），验证：YAML frontmatter 解析仍仅 name/description/license 三键
- [x] 2.2 在 SKILL.md §3.E 审计校验组速查表新增 `nc-清洗-核验 | nc-clean-audit` 行，并把正文「33 技能」相关计数表述改为 34，验证：E 组表格含新行
- [x] 2.3 在 SKILL.md §5 路由规则表新增行：`nc-清洗-核验 → references/skill-catalog.md（clean-audit 契约）、references/hard-rules.md（审计只读铁律）`，验证：路由表含该行
- [x] 2.4 在 SKILL.md §4 硬规则摘要「审计类技能只读」条扩列 `nc-清洗-核验`（与 nc-校阅/nc-节奏/nc-守卫 并列），验证：该条列出四个只读审计技能
- [x] 2.5 在 SKILL.md「触发场景」统一前缀触发的 E 组列表与自然语言触发示例补入 nc-clean-audit（如「清洗完帮我核验一下这批素材收集全没」→ nc-清洗-核验），验证：触发场景段含该技能

## 3. hard-rules 与 agents-guide 引导文案

- [x] 3.1 在 `references/hard-rules.md` 规则 12「审计类技能只读」的枚举中扩列 `nc-清洗-核验`，验证：规则 12 文本含四技能
- [x] 3.2 在 `references/agents-guide.md` 意图匹配表新增一行：作者说「洗完想确认素材没丢/没放错地方」→ 推荐 `nc-清洗-核验`，验证：意图表含该行
- [x] 3.3 在 `templates/agents-zh.md` 与 `templates/agents-en.md` 各追加一段 nc-clean-audit 引导文案（中文调用名 nc-清洗-核验 / 英文 nc-clean-audit，说明只读+4 subagent+FAIL 不入库），中英节结构一一对应，验证：两模板均含该段且占位符集合一致

## 4. README / USAGE / skill-reference 模板同步

- [x] 4.1 在 `README.md` 技能速览 E 组表新增 nc-clean-audit 行，并把「33 个 nc- 技能」计数表述改 34、分组列表 E 组补入，验证：README E 组含新行且计数一致
- [x] 4.2 在 `USAGE.md` 技能表 / 分组 / 触发词前缀清单补入 nc-clean-audit（33→34），验证：USAGE 含该技能且计数一致
- [x] 4.3 在 `templates/skill-reference-zh.md` 与 `skill-reference-en.md` 备查总表 E 组新增 nc-clean-audit 行（auto_invokable=false），中英对应，验证：两模板均含该行

## 5. nc-clean 侧 --auto-audit 串联契约（文档层）

- [x] 5.1 在 skill-catalog 的 nc-clean 入参/产物描述补注可选 `--auto-audit`（清洗完成自动拉起 nc-clean-audit，FAIL 则跳过 index.yaml 登记并提示作者），验证：nc-clean 行提及 --auto-audit
- [x] 5.2 在 SKILL.md §6 三场景流程概览的 long 流程串里于 `[nc-清洗]` 后标注可选后置 `nc-清洗-核验`，验证：流程概览含该后置节点

## 6. 一致性 grep 自检（收尾验证）

- [x] 6.1 跑 `grep -c 'nc-clean-audit' SKILL.md README.md USAGE.md references/skill-catalog.md templates/skill-reference-zh.md templates/skill-reference-en.md`，验证：六个文件均 ≥1 命中
- [x] 6.2 校验技能计数五处相等：`grep -oE '3[34] 个' SKILL.md README.md references/skill-catalog.md USAGE.md templates/skill-reference-zh.md` 输出彼此一致（均为 34），验证：无 33/34 混用残留
- [x] 6.3 校验 auto_invokable 仍仅三项：`grep -n 'auto_invokable' references/skill-catalog.md` 确认 nc-clean-audit 未列入 true 集，验证：true 集仍为 nc-量化/nc-图谱/nc-节奏
- [x] 6.4 校验双语别名双向映射完整：`grep -n 'nc-clean-audit\|nc-清洗-核验' references/skill-catalog.md` 同时命中中英文两个方向，验证：双向键对齐全
- [x] 6.5 校验 SKILL.md frontmatter 三键：用 YAML 解析器 dump 头部确认仅 name/description/license，验证：无 opencode 专属键混入

## Workflow follow-up

- 全部任务完成后，由用户独立决定是否 `/opsx-archive` 本变更（不在 apply 阶段代为归档）。
- 若需在使用方工程实际启用，经 `install.sh` 重装或 `--link` 软链使新 SKILL.md/references/templates 生效，再在使用方工程跑 `nc-clean-audit --last-clean` 验证端到端。
