# Design

## Context

`nc-初始化` 与 `install.sh --project` 当前只服务绿地工程：`mkdir -p` 建空目录树 + `.gitkeep`（已存在则跳过）+ 占位 `config/project.yaml` / `registry/pen-names.yaml` / `config/skills.yaml`，幂等、绝不覆盖既有文件。但 skill 的读写铁律是「只读已存在路径、不创建不移动不重命名」——于是存量工程接入时出现断点：作者有一堆旧卡片 / 章节规划 / 设定集，skill 既不迁移也不告诉该往哪放。本设计在**不改 skill 只读边界**的前提下，给初始化流程加一个纯只读的「扫描 → 规划表」前置阶段，把归位的决策权完整交还作者。

约束（来自 AGENTS.md 硬规则，逐字继承）：
- 提案制：AI 回写一律出 Markdown 草案到对话，用户确认后由用户落盘；指令中禁止出现「直接 edit/write 卡片文件」。
- skill 不创建目录、不移动不重命名文件；`res/inbox/` 等目录由使用方工程预先建好（`install.sh --project` 生成）。
- 双端兼容铁律：frontmatter 仅 `name/description/license` 三键；触发词 / 工具白名单写 body 不写 frontmatter。
- 29 技能集合、六组分类、auto_invokable 标记、OO 透镜（`works/` = StoryWorld 子容器，不新增 NcObject 子类）全部不变。

## Goals / Non-Goals

**Goals:**
- `nc-初始化` 接管存量工程前，先产出**逐目录迁移规划表**（源路径 / 建议目标目录 / 建议 type·id 前缀 / 处置动作四列），交作者逐条确认。
- 无法机械转写的历史素材统一标为「封存 `res/inbox/` 待清洗」并附清洗提醒（指向 `nc-清洗` / `nc-素材`）。
- 多本工程按 `works/<work-id>/` 子空间分别出带归属标签的规划表；单本工程行为与引入前一致。
- 绿地工程零额外交互（扫描为空即退化为现有建骨架流程）。

**Non-Goals:**
- 不做任何自动文件移动 / 重命名 / 改写——归位与转写全部走提案制由作者落盘。
- 不改 `tools/nc_validate.py`（其 `works/` 感知是独立缺口，另行处理）。
- 不新增卡类型、不新增技能、不改 OO 类层次与方法映射。
- 不实现真正的「转写引擎」（type/前缀转换的具体规则仍由 `nc-清洗` / `nc-素材` 承载，本变更只负责识别 + 规划 + 封存）。

## Decisions

### D1. 扫描是纯只读的阶段，产物是「表」不是「动作」
扫描阶段只 `ls` / 读 frontmatter 做启发式归类，输出 Markdown 表格到对话，**不产生任何磁盘写入**。理由：守住 skill 只读铁律；规划表本身即提案载体，作者确认后才进入「出归位/转写草案」的下一步（仍由作者落盘）。
- 备选：扫描后自动生成 `migration-plan.md` 落盘文件 → 否决，违反「AI 不主动写盘、走对话提案」边界。

### D2. 启发式归类信号（识别疑似 v1.0 资产）
按以下信号打分归类，置信度低的行处置动作默认落「需人工判定」并入规划表让作者定夺，绝不猜测执行：
- **有 frontmatter**：读 `type` / `id` 前缀，直接对到 card-schema 类型与前缀总表（如 `type: actor`+`ac-` → 直接归位 `cards/characters/`；`type: character`+`ch-` → 需转写）。
- **无 frontmatter 但有目录名线索**：`characters/`→actor、`items/`→item、`scenes/`→scene、`chapters/` 或 `正文/`→manuscript、`worldbuilding/`/`设定/`→大概率封存 inbox。
- **纯散文 / 大纲 / 设定集**（无结构、无 frontmatter、非单一对象）→ 封存 `res/inbox/` 待清洗。
- 归类不确定 → 表中处置动作写「需人工判定」，列出候选 type，交作者选。

### D3. 处置动作四值枚举，与现有语义对齐
`直接归位`（已是现行标准，仅需换目录）/ `需转写为现行标准`（内容可用但 type·前缀·字段要改，走 `nc-清洗`）/ `封存 res/inbox 待清洗`（无法机械映射，原样封存 + 清洗提醒）/ `忽略`（作者明确不要）。四值封闭，避免自由文本导致后续不可执行。

### D4. 多书分表复用 multi-work-management 作用域解析
沿用「显式 `--work` → `active_work` 指针 → `works[]` 恰好一条 → 否则不静默猜测」的解析链。扫描范围 = 工程根共享物（registry/tools/build，仅提示不逐行规划）+ 每个纳入范围的 `works/<id>/` 子空间各出一张表。单本工程（无 `works[]`）= 隐式 work-id 为工程根，单张无标签表。

### D5. install.sh 侧只加「提示」不加「逻辑」
`install.sh --project` 保持幂等建骨架不变；仅在检测到目标目录已有 `config/project.yaml` 或 `cards/` 下存在 `.md` 时，打印一行「⚠️ 检测到存量内容，建议先运行 nc-初始化 生成迁移规划表再归位」。脚本层不实现扫描（扫描是 skill 的 AI 判断职责，shell 做不了启发式归类）。

## Risks / Trade-offs

- [启发式误判] 目录名 / frontmatter 线索不足时归类错误 → 缓解：低置信度一律落「需人工判定」，把决定权交作者；规划表只是建议，执行前必经确认。
- [大工程扫描慢 / 噪声多] 存量文件极多时表过长 → 缓解：按目录聚合（同目录同类合并为一行 + 计数），而非逐文件成行；超阈值时提示作者可指定子目录缩小范围。
- [作者不确认就手动移文件] 绕过规划表直接自己挪 → 缓解：文档明示「skill 只在归位后接管」，未归位的存量 skill 不会读取，不影响安全；规划表是可重复生成的，随时可重扫。
- [inbox 堆积] 大量素材封存后忘记清洗 → 缓解：封存时强制附清洗提醒 + 指向 `nc-清洗`/`nc-素材`；后续可由 `nc-检索` 扫 `res/inbox/` 提醒（属既有能力，不在本变更强制）。
- [与「skill 不创建目录」冲突] 若 `res/inbox/` 不存在 → 缓解：`install.sh --project` 骨架已含 `res/inbox/`；纯手工工程缺失时，规划表提示作者先补目录，skill 不自建。

## Migration Plan

纯文档 / 指令层变更，无运行时数据迁移：
1. 更新 SKILL.md（`nc-初始化` 技能行 + 硬规则区一条）→ 2. references/skill-catalog.md（入参/产物列）→ 3. references/layout.md（新增「存量工程接入」小节）→ 4. templates/quickstart-zh/en.md（一句指引）→ 5. install.sh（检测提示一行）。
回滚 = `git revert` 对应提交，无状态残留。

## Open Questions

- 规划表是否需要给出「每行的预估转写工作量」（如字段数差异）？倾向不给，保持表精简，工作量由 `nc-清洗` 实际执行时体现。可在 apply 阶段按反馈定。
