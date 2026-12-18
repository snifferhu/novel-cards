# Spec Delta

## Purpose

定义 novel-cards 使用说明文档体系的组织契约：README.md 为唯一权威单源（必备章节集、双写主题单权威、TOC 锚点完整性），USAGE.md 收缩为重定向桩，全仓引用面（AGENTS.md / install.sh / templates / references）指路与计数口径收敛一致，杜绝两份正文漂移。

## ADDED Requirements

### Requirement: README.md MUST 作为使用说明唯一权威单源

`README.md` SHALL 承载全部日常使用说明正文，且 MUST 覆盖以下必备章节集：前置条件、获取与安装、初始化使用方工程骨架、三种使用场景操作路径、多本作品并行创作与署名、书内谱系管理、触发方式（统一前缀 + 自然语言）、完整工作流（五步）、16+ 类卡典型提示语、动线卡 vs 关系图、写作闭环、通胀过滤器、提案制铁律、硬规则速览、批量操作场景、FAQ、故障回滚、版本迁移、术语对照、合规声明。技能速览表与卡类型速览表 MUST 与 `references/skill-catalog.md` / `references/card-schema.md` 的当前计数口径一致（34 技能 / 16+ 卡类型）。

#### Scenario: 新读者端到端路径
- **WHEN** 首次使用的读者只读 README.md
- **THEN** 能走通「获取来源 → 放置约定 → 安装 skill → nc-初始化 → 第一条创作指令建出第一张卡」的完整路径，无需查阅其他文件

#### Scenario: 章节集完备性
- **WHEN** 对照必备章节集逐一检查 README.md 二级标题
- **THEN** 每个主题都有对应章节；原 USAGE.md 的每个 `##` 节内容都能在 README 找到归属章节，无内容丢失

### Requirement: 双写主题 MUST 全文仅一份权威正文

对六个双写主题（安装、触发方式、完整工作流、写作闭环、通胀过滤器、硬规则），仓库内 SHALL 每主题仅保留一份权威正文（位于 README.md 对应章节）；其余位置 MUST 以锚点或一句话重定向指向该权威章节，MUST NOT 复制清单或表格。README 快速开始区 MAY 保留 30 秒摘要，但 MUST 以锚点指向权威章节。

#### Scenario: 重复检测
- **WHEN** 在仓库内 grep 任一主题的核心清单（如六组技能分组名、三问 Q1/Q2/Q3、五步流程步骤名）
- **THEN** 命中位置中至多一处是完整正文，其余均为锚点 / 重定向 / 合规声明等合法引用

### Requirement: README TOC MUST 覆盖全部二级节且锚点有效

`README.md` SHALL 含二级目录（TOC），覆盖全部 `##` 级章节；每个 TOC 条目 MUST 使用 GitHub CJK slug 规则生成锚点并逐条核对可跳转。新增 / 删除 / 改名任何二级章节时 MUST 同步更新 TOC。

#### Scenario: TOC 一致性
- **WHEN** 解析 README 全部 `##` 标题并按 GitHub CJK slug 规则计算锚点
- **THEN** 与 TOC 列出的锚点一一对应，无缺失、无失效、无多余条目

### Requirement: USAGE.md MUST 收缩为重定向桩

`USAGE.md` SHALL 收缩为约 10 行重定向桩：首行声明「正文已合并入 README.md」+ 指向 README 安装 / 使用说明 / FAQ / 迁移 / 回滚的锚点清单 + 顶层合规声明段原文保留。桩 MUST NOT 含技能表、触发词表、FAQ 条目、迁移命令正文；合规声明段文字 MUST 与 SKILL.md / README 所存为同一段文字（合规三处不变）。

#### Scenario: 桩契约验证
- **WHEN** 读取 USAGE.md 全文
- **THEN** 不含任何使用说明正文（无技能表 / 触发词表 / FAQ 条目 / 命令正文），且含首行声明、锚点清单、合规声明段三部分

### Requirement: 全仓引用面 MUST 收敛指向 README

`AGENTS.md` 自检中的技能集合计数 MUST 由五处收敛为四处（SKILL.md / README / `references/skill-catalog.md` / `templates/skill-reference-zh.md`），触发词一致性 MUST 由三处收敛为两处（SKILL.md / README）；`install.sh` 尾部「详细使用见 USAGE.md」、`references/card-schema.md` FAQ 指路、`templates/quickstart-zh.md` / `quickstart-en.md` 迁移指路 MUST 改指 README 对应章节。全仓 grep `USAGE` 残留引用 MUST 逐条判定：合法（指向桩 / 合规三处 / 历史 change / inbox）或需修正，修正后合法清单外零命中。

#### Scenario: 引用复核
- **WHEN** 全仓 grep `USAGE`（排除 openspec/changes/archive 与 inbox/ 历史材料）
- **THEN** 每条命中都属于合法清单（指向桩本身、合规声明三处之一、历史 change 记录），不存在仍指向已迁走内容的失效指路
