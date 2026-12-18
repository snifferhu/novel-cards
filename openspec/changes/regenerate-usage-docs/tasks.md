# Tasks

## 1. 迁移前快照与口径校准

- [x] 1.1 快照 USAGE.md 全部 `##` 节标题清单（17 节）到 change 目录 `migration-checklist.md`，作为内容保全基准；验证：清单含 §0-§16 全部节标题且与 `grep '^## ' USAGE.md` 输出逐行一致
- [x] 1.2 校准计数真值：从 `references/skill-catalog.md` / `references/card-schema.md` 提取当前技能数（34）与卡类型数（16+），记录到 `migration-checklist.md`；验证：提取值与 README 现有「34 技能速览」「16+ 卡类型速览」标题一致

## 2. README.md 重排重写（单源主体，按 design D2 映射表搬运）

- [ ] 2.1 建立新 README 骨架：定位段 + TOC（D3，置于「这个仓库是什么」之前）+ 分区顺序（前置条件 → 快速开始 → 目录结构 → 技能/卡速览 → 数据分层 → 使用场景 → 谱系 → 多本作品 → 图谱 → 动线 vs 关系图 → 闭环 → 过滤器 → 提案制 → 合规 → 硬规则 → 触发场景 → 五步流程 → 批量操作 → FAQ → 故障回滚 → 版本迁移 → 术语对照 → 使用方工程约束 → 贡献 → License）；验证：`grep '^## '` 输出与骨架分区一一对应
- [ ] 2.2 原样迁入缺失章节：前置条件（§0）、三种使用场景（§3）、书内谱系管理（§3.6）、动线卡 vs 关系图（§7）、提案制铁律（§10）、批量操作（§12）、FAQ Q1-Q17（§13）、故障回滚（§14）、版本迁移（§14.5）、术语对照（§15）；验证：migration-checklist.md 中对应节的正文块在 README 可全文检索到关键命令 / 表格行
- [ ] 2.3 六块双写合并去重：安装（快速开始保留 30 秒摘要 + 锚点，权威归快速开始区）、触发方式（README 触发场景 + USAGE §4 择长合并，统一 34 前缀）、完整工作流（五步 + §5）、写作闭环、通胀过滤器（Q3 否决项措辞对齐）、硬规则（保留 README 版，USAGE §11 内容删除）；验证：每主题 grep 核心清单（分组名 / Q1-Q3 / 步骤名）全文至多一处完整正文
- [ ] 2.4 计数口径统一：技能表 / 卡表 / 多本作品节全部对齐 34 技能 / 16+ 卡类型；验证：README 内 grep 不到旧口径数字（29 技能 / 18 卡类型表述）
- [ ] 2.5 TOC 生成与核对：用脚本按 GitHub CJK slug 规则从全部 `##` 标题批量生成 TOC，替换手写条目；验证：TOC 条目数 = `##` 节数，每个锚点按 slug 规则计算后与目标标题匹配

## 3. USAGE.md 收缩为重定向桩

- [ ] 3.1 覆写 USAGE.md 为约 10 行桩：首行「正文已合并入 README.md」声明 + 指向 README 安装 / 使用说明 / FAQ / 迁移 / 回滚的锚点清单 + 顶层合规声明段原文保留；验证：`wc -l USAGE.md` ≤ 25 行，且不含技能表 / 触发词表 / FAQ 条目 / 迁移命令正文
- [ ] 3.2 合规三处同文校验：SKILL.md / README / USAGE 桩中的合规声明段逐字 diff；验证：三段文字完全一致

## 4. 引用面修正（计数与指路）

- [ ] 4.1 更新 `AGENTS.md` 两处自检：技能集合五处→四处（SKILL/README/skill-catalog/skill-reference-zh）、触发词三处→两处（SKILL/README）；验证：与 spec「全仓引用面 MUST 收敛指向 README」逐字一致
- [ ] 4.2 更新内容指路三类：`references/card-schema.md` FAQ 指路、`install.sh` 尾部「详细使用见 USAGE.md」、`templates/quickstart-zh.md` + `quickstart-en.md` 迁移指路 → 全部改指 README 对应章节锚点；验证：`install.sh` 复制行逻辑（L355 附近）未动，仅文案变更
- [ ] 4.3 全仓 grep 复核 `USAGE` 残留引用：排除 openspec/changes/archive 与 inbox/ 后逐条判定合法（指向桩 / 合规三处）或需修正；验证：合法清单外零命中

## 5. 验证

- [ ] 5.1 `openspec validate --change regenerate-usage-docs` 通过；对照 spec 四 requirement 走查：README 单源（必备章节集 + 双写单权威 + TOC）、桩契约（无正文 + 三部分齐全）、引用收敛（四处/两处 + 零死链）、计数一致（34/16+）；验证：validate exit 0 且走查清单逐项打勾
- [ ] 5.2 内容保全抽检：migration-checklist.md 17 节逐一确认 README 对应内容存在（重点抽 §1 sed 命令、§13 FAQ Q1-Q17、§15 术语表完整）；模拟新读者路径「获取→放置→安装→nc-初始化→第一张卡」在 README 内部闭环可走通；验证：17/17 节命中，路径无断点

## Workflow follow-up

- 归档 `merge-usage-into-readme`（superseded-by: regenerate-usage-docs），移入 openspec/changes/archive/
- 本 change 实施完成后执行 `openspec archive regenerate-usage-docs`
