# 任务总纲：借鉴 xiaoshuo wash/write 改进 novel-cards

> 来源：分析同级目录 `/home/usershare/workspace/xiaoshuo/SKH_skills手札/skills/` 下
> wash（洗稿）与 write（成稿）四件套（wash.md / write.md / wash-audit.md / write-audit.md
> + registered/*-SKILL.md 调用入口），把其成熟机制移植进 novel-cards skill。
> 本文件按「阶段」组织，每完成一个阶段的分析即压缩上下文一次。

## 背景对照（已完成的分析结论）

xiaoshuo wash/write 的核心设计资产：
1. **流水线分层 + 硬卡点**（L0→L4.5 / WF0→WF4；CP/WCP 不可逾越，每命令只做一层做完就停）
2. **先图纸后施工**（plan 只出规划不动手，签字后才执行）
3. **冲突 AI 只呈现不裁决**（列双方原文+冲突点后停下，禁止自行折叠）
4. **只审增量（delta 报告）**（🆕/✏️/🗑/✅ 四态，全量保持完整但不铺开）
5. **独立 sub-agent 对账**（终点层派 sub-agent 跑清单，只查不决）
6. **溯源链强制**（块ID→索引→源文件行号→原文；产物头部溯源头+文末附录）
7. **AI 缝合显形**（AI 新增文字一律【】包裹，不许无痕融入）
8. **三目录职责隔离**（res/wash/write 互不混放；下游发现上游问题走 upstream-issues，绝不顺手改）
9. **台账按日期归档**（proc/ledger/YYYY-MM-DD/W-*/ 工单体系 + index.md 活文件）
10. **裁决双写**（decisions.md 细记 + 作者自省手札归档）
11. **防审核成瘾告警**（连续两轮挖新缺口不交付 = 重度告警）
12. **消费不生产**（write 全部输入来自 wash 交付物，不重扫源、不新建术语）

novel-cards 现状差距：无流水线硬卡点语义、无 delta 审阅机制、无独立验收工序、
无任务台账、无正文段落级溯源链、nc-成稿 无 AI 缝合显形约定、提案确认无落盘归档。

---

## 阶段一：P0 文档层改造（高价值低成本，纯 SKILL.md/references 层）

目标：不新增技能、不改计数，把 wash/write 的纪律以「铁律 + reference 规范」形式落进现有 34 技能。

### 待分析项（本阶段完成后压缩上下文）
- [ ] A1 硬卡点语义：现有 loop.md 三场景矩阵 → 哪些节点升级为【硬停】？
      候选：nc-清洗-核验 FAIL 阻断登记 / nc-编排 计划未审核不得执行 /
      nc-成稿 初稿未经确认不得进 nc-定稿 / nc-素材 过滤器否决不得入库。
      需读 references/loop.md + hard-rules.md 现状，产出「卡点总表」（对标 wash 第六节）。
- [ ] A2 delta 报告规范：定义 🆕/✏️/🗑/✅ 四态格式；适用技能 = nc-编排 / nc-更名 /
      nc-清洗-核验 / nc-谱系修改。落地位置：新 references/delta-report.md 还是并入 hard-rules.md？
      需核对 nc-更名「先预览后替换」现有措辞如何对齐。
- [ ] A3 AI 缝合显形：nc-成稿 初稿中 AI 补写的过渡/衔接句用【】包裹。
      需读 SKILL.md §3.D nc-成稿 行 + references/loop.md 写稿分支，确定写入哪几处。
- [ ] A4 裁决双写/确认归档：每次提案被作者确认/否决 → 追加使用方工程
      reflections/decisions-log.md（时间+场景+结论+一句话为什么）。
      需核对 AGENTS.md「禁区」是否允许 skill 引导生成该文件（反思卡目录已有 reflections/）。

### 产出物
- [ ] P0-1 references/delta-report.md（或并入 hard-rules.md 的新规则条目）
- [ ] P0-2 references/loop.md 增补「人工卡点总表」小节
- [ ] P0-3 SKILL.md 硬规则摘要 + references/hard-rules.md 新增：缝合显形 / 裁决归档 两条
- [ ] P0-4 templates/reflections.md 或新模板 decisions-log 说明段

---

## 阶段二：P1 结构层改造（新增技能 + 台账 + 溯源）

目标：新增第 35 个技能 nc-验收；引入完整 ledger 工单体系；nc-成稿 溯源链增强。
⚠️ 影响面：34→35 技能计数全线联动（AGENTS.md / SKILL.md / skill-catalog /
skill-reference 双语模板 / README），必须与 in-flight 的 regenerate-usage-docs change 协调。

### 待分析项（本阶段完成后压缩上下文）
- [ ] B1 nc-验收 设计（对标 wash-audit + write-audit 合体）：
      三层审核 = ①溯源完整性（正文段落→卡→素材可追溯）②保真度（设定一致/冲突裁决传导/
      缝合显形合规）③思辨审视（立场偏移/逻辑线/递归打转告警）。
      子命令集：new/run/report/trace/status？卡点 WACP0/WACP1？
      产物落 reflections/audit/ 还是 graph/？只审不改铁律如何表述。
      需读 wash-audit.md + write-audit.md 全文提取可移植条款。
- [ ] B2 完整 ledger 工单体系（重量版）：使用方工程 history/ledger/（或 res/proc/）
      结构 = task-brief / plan / drafts / decisions / audit-report 按 YYYY-MM-DD/W-*/ 归档
      + index.md 活文件。nc-初始化 骨架生成时建目录；install.sh --project 同步。
      需核对 install.sh 骨架清单 + references/layout.md 目录树，确定落点目录名。
- [ ] B3 溯源链增强：nc-成稿 提案头部加溯源头（引用卡 id 清单 + 素材来源），
      文末加溯源附录表（段落→卡id→素材id）。是否预留 /nc-trace 查询接口（暂不做独立技能）。
      需读 SKILL.md nc-成稿 契约 + templates 是否需要新骨架。
- [ ] B4 计数联动方案：35 技能在六组中的归属（E 审计校验组？）、auto_invokable=false、
      英文别名 nc-acceptance、五处计数文件同步清单、与 regenerate-usage-docs 的 apply 顺序。

### 产出物
- [ ] P1-1 references/skill-catalog.md 新增 #35 nc-验收 行 + 别名映射 JSON
- [ ] P1-2 新 references/acceptance.md（nc-验收 完整契约）
- [ ] P1-3 新 references/ledger.md（工单体系契约）+ layout.md/install.sh 骨架同步
- [ ] P1-4 SKILL.md 速查表 E 组 + description 触发词 + 路由表
- [ ] P1-5 templates/skill-reference-zh/en.md 同步 35 技能
- [ ] P1-6 AGENTS.md 自检计数 34→35（含演进链注记）

---

## 阶段三：write × nc-成稿 深度融合 + 收尾验证

目标：把 write skill 的「规划→裁决→执行→逐章验收→修订轮」两段式流程真正融进
nc-成稿/nc-校阅 的执行语义；防审核成瘾告警；消费不生产边界显式化；全仓一致性验证。

### 待分析项（本阶段完成后压缩上下文）
- [ ] C1 nc-成稿 流程升级：现 nc-成稿 是「读卡出初稿」单步；融合 write 后变为
      「成稿规划（签字前不动笔）→ 逐章毛坯（一章一验）→ 修订轮（delta 确认制）」。
      是否拆为 nc-成稿 多子命令（plan/run/review/delta）还是保持单技能多模式？
      需权衡：novel-cards 是卡片 skill，成稿只是 D 组一环，过度流程化会拖慢短篇场景。
      决策点：short/mid/long 三档下流程深度分级（short 跳过规划直出初稿？）。
- [ ] C2 消费不生产铁律显式化：nc-成稿 只消费已备卡片，不回头改卡；缺卡 →
      走 nc-研判 补卡提案（而非成稿内脑补）。与防空炮铁律（规则 21）的关系表述。
- [ ] C3 防审核成瘾告警：nc-校阅/nc-验收 连续两轮只挖新问题不出交付建议 → 重度告警
      提示「考虑接受现状交付」。落点：references/review-rules.md 或 acceptance.md。
- [ ] C4 全仓一致性验证：grep 计数（35 技能/16+ 卡类型）五处一致；AGENTS.md 自检清单
      逐项过；openspec validate；与 regenerate-usage-docs change 的合并/顺序执行策略落地。

### 产出物
- [ ] P3-1 SKILL.md nc-成稿 契约重写（子命令/卡点/分级）+ loop.md 写稿分支同步
- [ ] P3-2 hard-rules.md 新增「消费不生产」「防审核成瘾」条目
- [ ] P3-3 全仓 grep 验证 + AGENTS.md 自检清单更新
- [ ] P3-4 OpenSpec change 归档/合并收尾

---

## 执行约束（全程有效）

1. 每完成一个阶段的分析 → 立即压缩上下文，下一阶段从 todo.md 恢复。
2. 规划先行：每个阶段先输出分析结论给用户裁决，再动手改文件。
3. 计数联动（阶段二起）必须与 regenerate-usage-docs change 协调，避免 README/AGENTS.md 撞车。
4. 遵守 AGENTS.md 禁区：本仓库不写真实卡片内容；所有改动限于 skill 定义文件。
5. frontmatter 三键铁律不变；新增技能描述走 body 自然语言。
