# Tasks

## 1. SKILL.md（技能行 + 硬规则）

- [x] 1.1 `nc-初始化` 技能行补充：接管存量工程前先扫描工作空间、产出逐目录迁移规划表交作者确认；不可转写素材封存 `res/inbox/` 并提醒清洗
- [x] 1.2 硬规则区新增一条「初始化先扫描后接管」：skill 仅在归位后接管，绝不自动移动 / 重命名 / 改写存量文件，归位与转写走提案制由作者落盘
- [x] 1.3 自检 frontmatter 仍仅 `name/description/license` 三键，无 opencode 专属键混入

## 2. references/skill-catalog.md

- [x] 2.1 `nc-初始化` 入参列补 `--new-work`（既有工程追加书）语义不变；产物列补「存量工程：迁移规划表（源路径/建议目标目录/建议 type·id 前缀/处置动作四列）+ `res/inbox/` 封存清单 + 清洗提醒」
- [x] 2.2 多书作用域说明处补一句：扫描按 `works/<work-id>/` 子空间分别出带归属标签的规划表，单本工程为单张无标签表
- [x] 2.3 校验 29 技能计数、六组分类、auto_invokable 标记未被改动

## 3. references/layout.md

- [x] 3.1 新增「存量工程接入」小节：扫描范围（工程根共享物仅提示不逐行规划 + 每个纳入范围的 `works/<id>/` 子空间）、规划表形态（四列 + 四值处置动作枚举）、`res/inbox/` 封存约定与清洗提醒指向 `nc-清洗`/`nc-素材`
- [x] 3.2 明确「skill 只在归位后接管」边界：未归位存量 skill 不读取；规划表可重复生成、随时重扫
- [x] 3.3 多书分表与 `multi-work-management` 作用域解析链（显式 `--work` → `active_work` → `works[]` 恰一条 → 否则不静默猜测）对齐表述

## 4. templates/quickstart-zh.md 与 quickstart-en.md

- [x] 4.1 各补一句「老项目接入」指引：已有内容的工程先跑 `nc-初始化` 出迁移规划表再归位，历史设定 / 章节规划等无法直接转写的进 `res/inbox/` 待清洗
- [x] 4.2 校验中英两版节结构一一对应、占位符集合一致（`{{PROJECT_NAME}}`/`{{MODE}}`/`{{ENABLED_SKILLS}}` 不被破坏）

## 5. install.sh

- [x] 5.1 `--project` 分支：检测到目标目录已存在 `config/project.yaml` 或 `cards/` 下有 `.md` 时，打印一行「⚠️ 检测到存量内容，建议先运行 nc-初始化 生成迁移规划表再归位」；不改变幂等建骨架行为
- [x] 5.2 验证对空目录执行零提示（绿地不受影响）、对已有配置目录执行打印提示且保留原文件

## 6. 一致性自检（AGENTS.md §7 清单相关项）

- [x] 6.1 全仓 grep 确认无「AI 直接 edit/write 卡片/反思卡/图谱/练习稿」措辞被引入，新增内容全部走提案制表述
- [x] 6.2 五字段（id/type/status/created/updated）表述未被破坏；所有路径示例仍为使用方工程相对路径，无绝对路径 / `$HOME`
- [x] 6.3 OO 透镜一致性：本变更不新增 NcObject 子类，`works/` = StoryWorld 子容器表述与 `references/oo-model.md` 对齐
- [x] 6.4 `openspec validate --change init-legacy-scan-migration --strict` 通过（含 requirement 描述 ≤500 字符、scenario 用 4 个 `#`）

## Workflow follow-up

- apply 完成后运行 `/opsx-sync` 将 delta spec 同步进 `openspec/specs/init-legacy-scan-migration/`
- 归档走 `/opsx-archive`；若 Open Question（规划表是否附预估转写工作量）在 apply 中需定夺，先与作者确认再落文档
