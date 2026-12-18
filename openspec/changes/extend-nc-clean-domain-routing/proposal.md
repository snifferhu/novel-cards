# Proposal

## Why

`nc-clean`（清洗）当前被设计成「小说角色叙事」的附属预处理：它默认把素材往角色 / 桥段 /
pose / 动线体系里归类，原始料杂乱时只产出一份干净副本。但作者的 LLM 对话语料与日常素材
早已远超小说创作——个人日志札记、论文文献、写作自省札记、读者札记、分多卷系列丛书都在同一
条流水线上混着进来。围绕「角色推进」的清洗逻辑对这些非叙事素材乏力：一段对话里上一句聊小说、
下一句聊论文思路，却被强行塞进同一个角色叙事分类；日志 / 自省 / 读者反馈根本没有对应的卡片通路。
痛点根源：**清洗是通用素材流水线，角色只是小说分支的资产，不是全部素材的根。**

## What Changes

- **领域标签路由**：把清洗逻辑与「小说角色叙事」解绑。引入一组**素材领域标签**（3 字符编码，
  独立于 book-lineage 的 7 类谱系缩写白名单，也独立于 16+ 卡类型 id 前缀体系），由素材类型决定
  后续分类、校验、入库模板，不再默认往角色 / 桥段卡片走。首批 6 类：`nov`（小说叙事，原有逻辑）/
  `log`（个人日志札记）/ `ref`（论文文献）/ `int`（自省札记）/ `rdr`（读者札记）/ `ser`（系列丛书谱系，
  指向既有 `nc-谱系*` 能力）。识别置信度不足的片段标 `unc` 待人工标定。
- **LLM 对话语料专属清洗流程**：针对对话原始料「来回拉扯 / 试错 / 无效客套 / 中途换方向 / 混杂多类」
  的特点，新增 降噪 → 分片切割（按主题边界拆成多条独立素材，不强行塞同一分类）→ 自动打标 →
  元信息挂载（source / origin_time / theme / lineage）→ 干净副本 + 差异对比 的专属流水线。
- **三级作用域 + 目录就近路由**：`--scope=global`（顶层 `res/inbox`）/ `--scope=project`（某项目
  `res/inbox`）/ `--file=<path>`（单篇文稿）。清洗产物**就近**归到该作用域对应的 `res/material`，
  不跨项目乱跑；带 `lineage:谱系ID` 的素材可强制定向到指定谱系目录。
- **新增 `res/material` 目录层**：作为「已清洗干净素材」的落盘区，与 `res/inbox`（原始封存区）配对；
  每个作用域（全局 / 各项目）各有一份，并配一份作用域级 `index.yaml` 登记已入库素材（`unc` 不写 index）。
- **simple / deep 模式保留并按领域分化**：`simple` 只做降噪 / 去重 / 分片 / 打标；`deep` 在清洗后附加
  领域专属校验（`nov-deep` 五感 / 空间 / 性格标尺 / 剧情冲突；`ref-deep` 引文标注 / 逻辑断层 / 论点矛盾；
  `int-deep` 思路时序一致性；`ser-deep` 谱系一致性）。
- **联动技能复用（不新增技能）**：`nc-query` 支持按素材领域标签过滤；`nc-plan`/`nc-编排` 仅对 `nov`
  触发剧情规划；`nc-研判` 对 `int`/`ref` 做逻辑审校而非叙事审校；`ser` 类型由 `nc-谱系*` 承接。
  **技能总数保持 33，六组分类不变。**
- **可选开关**：`--force-type=<tag>`（强制覆盖自动分类，含 `--force-nov`）/ `--no-split`（整段不分片）/
  `--only-clean`（仅降噪预览，不分类不入库）/ `--archive`（清洗成功后原文件移入 `history/archive`）。
- **全程遵守提案制**：`nc-clean` 的所有产出（干净副本、`res/material` 写入、作用域 `index.yaml` 更新、
  `--archive` 归档移动）一律以完整草案形式输出到对话，由作者确认后落盘；AI 绝不直接 `edit`/`write`
  使用方工程文件。
- **向后兼容**：存量工程无 `res/material` / 无作用域 `index.yaml` 时视为未启用本能力，`nc-clean` 行为
  与改造前一致（仍产出干净副本、原始素材不动）；MUST NOT 因缺目录报错或强制迁移。

## Capabilities

### New Capabilities
- `nc-clean`: 定义 `nc-clean`（清洗）技能的完整契约——领域标签路由、LLM 对话语料分片清洗流水线、
  三级作用域与目录就近路由、`res/material` 落盘与作用域 `index.yaml` 联动、simple/deep 领域分化校验、
  可选开关、联动技能职责分离、全程提案制与向后兼容边界。

### Modified Capabilities
<!-- 无：本变更只扩展 nc-clean 一个技能的能力面，不改动 book-lineage / multi-work-management /
     install-onboarding / repo-sync 等既有主 spec 的需求级行为。技能计数（33）、六组分类、
     双端兼容铁律、四层数据分层均保持不变。 -->

## Impact

- **文档（skill 定义仓库本体）**：`SKILL.md`（速查表 nc-clean 行 + 触发场景 + 自然语言话术）、
  `references/skill-catalog.md`（nc-clean 入参/产物行 + 双语别名 JSON 不变）、
  `references/layout.md`（新增 `res/material` 目录 + 作用域 `index.yaml` 约定 + 三级 scope 路由表）、
  `references/data-layering.md`（`res/material` 归属说明）、`references/filter.md`（领域标签与通胀过滤器
  gate 的关系：非 nov 领域是否过三问）、`USAGE.md`（操作手册补 nc-clean 多类型 + 三级粒度小节）。
- **模板**：`templates/agents-{zh,en}.md` / `quickstart-{zh,en}.md` / `skill-reference-{zh,en}.md`
  补 nc-clean 领域路由引导话术（占位符集合不变）。
- **install.sh**：`--project` 骨架新增 `res/material` 空目录 + `.gitkeep`（幂等，不建任何素材文件）。
- **tools/nc_validate.py**：可选只读运行时新增对 `res/material` 素材 frontmatter（领域标签合法性 /
  `unc` 不入 index）的纸面校验子命令扩展；缺失时降级纸面校验，零第三方依赖、只读不写盘铁律不变。
- **不影响**：book-lineage 7 类谱系缩写白名单、16+ 卡类型 id 前缀体系、33 技能计数与六组分类、
  双端兼容 frontmatter 三键铁律、四层数据分层铁律、`cards/` 卡片提案制。
