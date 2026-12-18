# Design

## Context

本仓库是 **skill 定义仓库**（非小说工程本身），交付物为 `SKILL.md` + `references/` + `templates/` + `install.sh`。新增 `nc-清洗-核验`(nc-clean-audit) 技能意味着在多个文档/模板文件中同步落地同一份契约，并引入「多 subagent 并行交叉复核」这一新的执行编排模式。约束：

- **双端兼容铁律**：`SKILL.md` frontmatter 仅 `name`/`description`/`license` 三键；触发词 / auto_invokable 等一律写进 body，不写 opencode 专属字段。
- **提案制铁律**：本技能只读、只出报告与建议，绝不 `edit`/`write` 使用方工程的素材文件；与既有审计类技能（nc-校阅/nc-节奏/nc-守卫）同属「只出意见」一族。
- **技能集合一致性**：33→34 的计数、六组分组、双语别名映射、auto_invokable 取值必须在 SKILL.md / README / skill-catalog / USAGE / skill-reference 模板五处完全一致（AGENTS.md §7 自检清单）。
- **本技能不依赖 `tools/nc_validate.py` 运行时**：走 subagent 纸面复核，缺失该运行时不影响本技能。

## Goals / Non-Goals

**Goals:**
- 把 nc-clean 后置质检从「人工肉眼复查」升级为「4 subagent 角色并行交叉复核」，覆盖分片 / 元数据 / 目录路由 / 内容边界四个维度。
- 用 simple/deep 双模式控制算力开销：默认 simple 跑三类基础审计，`--strict` 才启用第四类深度一致性审计。
- 用「批次 ID 关联 + 上下文收敛至本批次」防止越查越发散、控制 token 成本。
- FAIL 阻断 `index.yaml` 登记，把物料完整性问题拦在入库前。
- 全部文档/模板层同步落地，保持五处技能集合一致性。

**Non-Goals:**
- 不做降噪 / 拆分 / 改写（那是 nc-clean 的职责）。
- 不实现自动修复——只出建议，落盘交作者 / nc-clean。
- 不改 `tools/nc_validate.py`、不动 `.json` 图森林真值结构、不动 16+ 卡类型 schema。
- 不把本技能设为 auto_invokable（保持 user_trigger_only，与普通作者可见的六组分类一致）。
- 不在本仓库内生成任何真实卡片 / 素材 / 报告文件（本仓库只放 skill 定义，真实产物在使用方工程运行时生成）。

## Decisions

### D1. 技能归入 E 审计校验组，而非 A 素材资产组

虽然本技能紧贴 nc-clean（A 组），但其本质是「只读审计、只出意见」，与 nc-校阅/nc-节奏/nc-守卫 同族。归入 **E 审计校验组** 让「审计类只读铁律」（hard-rules 规则 12）自然覆盖它，避免在 A 组里开一个只读特例。**替代方案**：放 A 组贴近 nc-clean——被否，因为会破坏「审计类技能统一只读」的分组语义，且 AGENTS.md 自检要求审计只读铁律扩列时归属清晰。

### D2. 命名 `nc-clean-audit`（连字符复合）而非独立 `nc-audit`

用户明确要求更名以「一眼看出是 nc-clean 配套后置质检」。英文调用名 `nc-clean-audit` 直接含 `clean` 子串，中文 `nc-清洗-核验` 用连字符串接，调用链路感知顺滑。**代价**：比 `nc-audit` 长，但换来零记忆成本——使用者看到 `clean-audit` 即知它是清洗的尾巴。原 `nc-audit` 别名废弃，不再对外暴露。

### D3. 4 subagent 角色 = 4 个独立 task 并行分发，而非单 agent 顺序跑 4 项检查

交叉对审的价值在于「不同视角独立发现 → 汇总去重」，单 agent 顺序跑会受前序结论锚定（confirmation bias）。设计为编排者（主 agent）按作用域解析出「本批次源文件 + 输出分片」清单后，**并行**拉起 4 个 subagent（每个只拿自己维度的检查清单 + 收敛后的上下文），各自产出结构化发现，编排者汇总成 audit-report.md。**替代方案**：单 agent 四段式——被否，漏检率高且无法交叉验证。

### D4. 上下文收敛：编排者预切片，subagent 不自行扫库

由编排者在分发前完成「本批次文件清单」解析（来自 `--last-clean` 的批次记录 / `--scope` 的目录枚举 / `--file`/`--path` 的直接给定），把**具体文件路径列表**塞进每个 subagent 的 prompt。subagent MUST NOT 自行 glob 全库——这是防发散的核心机制。批次 ID 由 nc-clean 落盘时写入（如 `history/clean/<batch-id>.json` 记录源文件→分片映射），`--last-clean` 读取最近一份。

### D5. simple/deep 通过「是否分发第 4 个 subagent」实现，而非改前 3 个的行为

simple = 分发角色 ①②③；deep（`--strict`）= 额外分发角色 ④。前三个角色的检查项在两种模式下完全一致，避免「同一角色在不同模式下行为漂移」带来的不可预测性。nov 类素材在 simple 下只做硬事实校验（五感/空间），性格标尺/剧情推演这类深校验本就属于 nc-校阅 职责，本技能 deep 模式也不做——保持与 nc-校阅 的边界。

### D6. FAIL 阻断 index.yaml 的实现 = 报告结论 + 编排者提示，而非锁文件

本技能只读，不能真的去改 index.yaml。所谓「FAIL 不写入 index」是指：当经 `--auto-audit` 串联时，nc-clean 在写 index.yaml 前先读本技能的 audit-report 结论，FAIL 则跳过登记并弹窗提示作者。这是**流程约定**（写在 nc-clean 的 `--auto-audit` 分支），不是本技能主动加锁。手动后置方式 A 下，本技能只出报告，是否入库仍由作者看报告后决定。

### D7. 文档同步采用「五处一致性 grep 自检」收尾

落地后必须跑 AGENTS.md §7 的自检：技能计数 34 在 SKILL/README/skill-catalog/USAGE/skill-reference 五处相等、auto_invokable 仍仅三项、双语别名 JSON 含 `nc-clean-audit`↔`nc-清洗-核验` 双向映射、E 组表格新增行。tasks.md 末节固化这组 grep。

## Risks / Trade-offs

- **[4 subagent 并行成本高]** → simple 模式只起 3 个、deep 才起 4 个；上下文收敛到本批次小文件集，token 可控。低频技能（清洗后才跑），可接受。
- **[`--last-clean` 依赖 nc-clean 落盘批次记录]** → 若存量工程从未跑过带批次记录的 nc-clean，`--last-clean` 无批次可读。缓解：fail-loud 提示「未找到最近清洗批次记录，请改用 --scope/--path」，不静默回退到全库扫描。
- **[内容边界审计（角色④）误报]** → ser 谱系冲突 / nov 五感冲突的判断带主观性。缓解：deep 模式发现一律标 ⚠️ 告警级（除非硬矛盾如卷号数字冲突才升 ❌），交作者裁决，不自动判 FAIL。
- **[五处文档计数漂移]** → 33→34 易漏改某处。缓解：tasks.md 末节强制 grep 自检 + repo-sync spec 已改为「三处数值彼此相等」判定，不锁死单一数字。
- **[命名 `nc-clean-audit` 触发解析]** → 需确认触发器能匹配含两个连字符的复合前缀。缓解：双语别名 JSON 显式登记 `nc-clean-audit` ↔ `nc-清洗-核验`，触发解析走映射表而非前缀猜测。

## Migration Plan

纯新增技能 + 文档/模板同步，**无存量数据迁移、无 BREAKING**：

1. 部署：随 skill 更新（copy 重装或 `--link` 软链即时生效）发布新 SKILL.md / references / templates。
2. 存量使用方工程：无需改动——本技能是可选后置关卡，不跑则一切照旧；想启用时直接 `nc-clean-audit --last-clean`。
3. 回滚：revert 本次文档/模板提交即可回到 33 技能状态；nc-clean 的 `--auto-audit` 参数缺省关闭，回滚后旧调用行为逐字一致。
4. 使用方工程 `agents.md` 引导文案：经 `nc-初始化` 重新生成或作者手动追加一段（模板 `templates/agents-zh.md`/`agents-en.md` 已含该段占位）。

## Open Questions

- `--auto-audit` 串联时，nc-clean 读取 audit-report 结论的**确切信号格式**（读 report 文件的结论行 vs nc-clean 直接调本技能拿返回值）——可在 apply 阶段定，不影响本变更的 spec 契约与任务拆解。
- 批次记录文件的确切路径与 schema（`history/clean/<batch-id>.json` 的字段）——属 nc-clean 侧实现细节，本变更只约定「存在可被 `--last-clean` 读取的最近批次记录」，具体 schema 留给 nc-clean 的后续 change。
