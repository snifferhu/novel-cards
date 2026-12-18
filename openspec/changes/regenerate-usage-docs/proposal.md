# Proposal

## Why

使用说明目前双写于 `README.md` 与 `USAGE.md`（合计约 1500 行），且 `merge-usage-into-readme` change 已停滞（0/27 任务完成）：README 只吸收了部分章节，USAGE.md 仍是 927 行完整正文，两个文件内容大量重叠、计数口径不一（README 已更新为 34 技能 / 16+ 卡类型，USAGE 停留在旧口径）。继续维护两份文档必然漂移。本 change 重新生成使用说明：以 README.md 为唯一权威单源，把 USAGE.md 收缩为重定向桩，并修正全仓引用面。

## What Changes

- **BREAKING**（对文档读者）：`USAGE.md` 不再承载使用说明正文，收缩为约 10 行重定向桩（首行声明 + 指向 README 各章节的锚点清单 + 顶层合规声明段原文保留）。
- `README.md` 按既定结构补全缺失章节：前置条件、三种使用场景操作路径、书内谱系管理、动线卡 vs 关系图、提案制铁律、批量操作场景、FAQ（Q1-Q17）、故障回滚、版本迁移、术语对照；六块双写主题（安装 / 触发方式 / 完整工作流 / 写作闭环 / 通胀过滤器 / 硬规则）合并去重，每个主题全文仅一份权威正文。
- 引用面修正：`AGENTS.md` 自检计数（技能集合五处→四处、触发词三处→两处）、`references/card-schema.md` FAQ 指路、`install.sh` 尾部「详细使用见 USAGE.md」、`templates/quickstart-zh.md` / `quickstart-en.md` 迁移指路 → 全部改指 README 对应章节。
- 全仓 grep 复核 `USAGE` 残留引用，逐条判定合法（指向桩 / 合规三处 / 历史 change / inbox）或需修正。
- 不改动任何 skill 行为、字段契约、install.sh 功能逻辑；纯文档层变更。

## Capabilities

### New Capabilities

- `usage-docs`: 使用说明文档体系契约——README.md 作为唯一权威单源（必备章节集、双写主题单权威、TOC 锚点完整性）、USAGE.md 重定向桩契约（无正文、含声明与锚点清单）、引用面收敛（AGENTS.md / install.sh / templates / references 的指路与计数口径一致）。

### Modified Capabilities

（无——`install-onboarding` 等既有 capability 的需求不变，其文档落点从「README + USAGE」收敛到「README」属于本次新 capability 覆盖的文档组织行为。）

## Impact

- 受影响文件：`README.md`（重排重写）、`USAGE.md`（收缩为桩）、`AGENTS.md`（两处自检计数）、`install.sh`（尾部指路一行）、`references/card-schema.md`（FAQ 指路）、`templates/quickstart-zh.md` / `quickstart-en.md`（迁移指路）。
- 不影响：`SKILL.md` frontmatter 三键、skill 行为、`tools/nc_validate.py`、registry/config 骨架、使用方工程约定。
- 与停滞中的 `merge-usage-into-readme` change 目标重叠：本 change 完成后应归档（archive）该旧 change，避免双份规划并存。
