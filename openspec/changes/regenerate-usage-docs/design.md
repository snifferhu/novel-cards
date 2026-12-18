# Design

## Context

当前使用说明双写于 `README.md`（571 行）与 `USAGE.md`（927 行）。`merge-usage-into-readme` change（2026-10-25 创建）已停滞：0/27 任务完成，README 仅吸收了部分章节（快速开始 / 技能速览 / 多本作品 / 图谱 / 闭环 / 过滤器 / 硬规则 / 触发场景 / 五步流程），USAGE.md 的 §0 前置条件、§3 三种使用场景、§3.6 书内谱系管理、§7 动线卡 vs 关系图、§10 提案制铁律、§12 批量操作、§13 FAQ（Q1-Q17）、§14 故障回滚、§14.5 版本迁移、§15 术语对照等章节仍未迁入。README 计数口径已更新为 34 技能 / 16+ 卡类型，USAGE 停留在旧口径（29 技能 / 18 卡类型表述）。本设计沿用旧 change 的 D2 映射表思路，但基于两文件当前实际状态重新生成。

## Goals / Non-Goals

**Goals:**
- README.md 成为使用说明唯一权威单源，覆盖 spec 必备章节集
- USAGE.md 收缩为重定向桩（约 10 行 + 合规声明段）
- 全仓引用面收敛：AGENTS.md 计数、install.sh / templates / references 指路
- 内容零丢失：USAGE 现有 17 个 `##` 节内容全部有归属

**Non-Goals:**
- 不改 SKILL.md frontmatter / skill 行为 / 字段契约
- 不改 install.sh 功能逻辑（仅改尾部指路一行文案）
- 不处理 openspec/changes/archive 与 inbox/ 中的历史材料
- 不引入新文档格式或工具链

## Decisions

### D1: 单源归 README 而非 USAGE

README 是 git 仓库默认入口页，GitHub 首屏即渲染；USAGE 作为独立文件只能靠链接触达。保留 README 为单源使「clone 后直接看 README」路径最短。备选（保留 USAGE 为正文、README 缩为摘要）被否：与 GitHub 阅读习惯相悖，且旧 change 已朝此方向走了半步。

### D2: 章节映射表（USAGE → README）

| USAGE 章节 | README 落点 | 处理方式 |
|---|---|---|
| §0 前置条件 | 「这个仓库是什么」之后新增「前置条件」二级节 | 原样迁入 |
| §1 获取与安装 | 并入「快速开始」第 1-3 步（已有主体） | 双写合并：README 保留 30 秒摘要 + 锚点，权威正文在快速开始区 |
| §2 初始化骨架 | 「快速开始」第 4 步（已有主体） | 补全 nc-初始化 交互细节 |
| §3 三种使用场景 | 新增「三种使用场景的操作路径」二级节 | 原样迁入 |
| §3.5 多本作品与署名 | 「多本作品并行创作与署名」（已有） | 对齐计数口径 |
| §3.6 书内谱系管理 | 新增「书内谱系管理（可选）」二级节 | 原样迁入 |
| §4 触发 skill | 「触发场景」（已有） | 双写合并择长，统一 34 前缀口径 |
| §5 完整工作流 | 「工作流程（五步）」（已有） | 双写合并 |
| §6 16+ 类卡提示语 | 「16+ 卡类型速览」（已有） | 补典型提示语列 |
| §7 动线卡 vs 关系图 | 新增「动线卡 vs 关系图」二级节 | 原样迁入 |
| §8 写作闭环 | 「写作闭环（Loop）」（已有） | 双写合并 |
| §9 通胀过滤器 | 「通胀过滤器（Filter）」（已有） | 双写合并，Q3 否决项措辞保持一致 |
| §10 提案制铁律 | 新增「提案制铁律」二级节 | 原样迁入 |
| §11 硬规则速查 | 「硬规则速览」（已有，保留 26→34 条版） | USAGE §11 删除 |
| §12 批量操作 | 新增「批量操作场景」二级节 | 原样迁入 |
| §13 FAQ | 新增「常见问题（FAQ）」二级节 | Q1-Q17 全量迁入 |
| §14 故障回滚 | 新增「故障回滚」二级节 | 原样迁入 |
| §14.5 版本迁移 | 并入「快速开始」的版本迁移 callout + 新增「版本迁移」二级节 | sed 命令等正文迁入 |
| §15 术语对照 | 新增「术语对照」二级节 | 原样迁入 |
| §16 合规声明 | 「合规声明」（已有） | 三处同文校验（SKILL/README/USAGE 桩） |

### D3: TOC 置于 README 顶部

在「这个仓库是什么」之前插入二级目录，覆盖全部 `##` 节，锚点按 GitHub CJK slug 规则（小写、空格转 `-`、保留 CJK、去标点）生成并逐条核对。

### D4: 计数口径统一为 34 技能 / 16+ 卡类型

以 `references/skill-catalog.md` 与 `references/card-schema.md` 当前真值为准；README 技能表 / 卡表 / AGENTS.md 自检 / USAGE 桩锚点描述全部对齐。AGENTS.md 自检中「五处」→「四处」、「三处」→「两处」。

### D5: 旧 change 处置

本 change 实施完成后，将 `merge-usage-into-readme` 标记废弃并从 changes/ 移入 archive（附注 superseded-by: regenerate-usage-docs），避免双份规划并存误导后续 agent。

## Risks / Trade-offs

- [README 变长（预计 ~1100 行）影响首屏可读性] → TOC + 折叠式「快速开始」摘要缓解；GitHub 对长 README 无渲染惩罚
- [手工搬运 17 个章节可能遗漏细节（sed 命令、FAQ 条目）] → tasks 设「内容保全抽检」关卡：迁移前快照 USAGE 全部 `##` 节标题清单，迁移后逐节 diff 确认存在
- [锚点失效（CJK slug 计算错误）] → 用脚本按 GitHub slug 规则批量生成 TOC 并逐一验证，不手写
- [引用面漏改导致死链] → 全仓 grep `USAGE` 收尾复核，合法清单外零命中才通过

## Migration Plan

1. 快照 USAGE.md 现状（git 已跟踪，天然可回滚）
2. 按 D2 映射表重排重写 README.md
3. USAGE.md 覆写为桩
4. 修正 AGENTS.md / install.sh / templates / references 引用面
5. grep 复核 + openspec validate
6. 归档 merge-usage-into-readme

回滚策略：所有改动均为受 git 跟踪的文本文件，`git checkout -- <file>` 即可整体回退；无数据迁移、无可执行物变更。

## Open Questions

（无——章节映射、计数口径、桩结构均已由 spec 与 D2-D5 锁定。）
