# Spec Delta

## Purpose

定义 `nc-clean`（清洗）技能把「小说角色叙事」解绑为**通用素材领域路由流水线**的契约：
对 LLM 对话语料与多类型日常素材做降噪、分片切割、领域标签识别，按三级作用域就近落盘到
`res/material` 并联动作用域 `index.yaml`，全程遵守提案制，且对未启用本能力的存量工程向后兼容。

## ADDED Requirements

### Requirement: nc-clean MUST 以领域标签路由替代默认角色叙事归类

`nc-clean` SHALL 引入一组**素材领域标签**（3 字符编码）作为清洗后的分类与路由依据，不再默认把
素材往角色 / 桥段 / pose / 动线体系里归类。首批固定 6 类：`nov`（小说叙事素材，沿用原有角色 /
pose / 桥段 / 感官标记 / 动线逻辑）、`log`（个人日志札记）、`ref`（论文 / 文献资料）、`int`
（自省札记：自我复盘 / 思路迭代 / 创作反思）、`rdr`（读者札记：书评 / 读者反馈 / 读者猜想）、
`ser`（系列丛书谱系：多卷 / 衍生 / 缩略稿 / 宣发物料）。该标签集合 MUST 独立于 book-lineage 的
7 类谱系缩写白名单（MAI/ABR/PRO/CAR/DRF/TST/REF），也独立于 16+ 卡类型的 id 前缀体系；
`ser` 仅作为指向既有 `nc-谱系*` 能力的标签，MUST NOT 新增任何谱系类型码或卡类型。识别置信度
不足的片段 MUST 标 `unc` 待人工标定，MUST NOT 静默归入任一具体领域。

#### Scenario: 非叙事素材走独立通路
- **WHEN** 作者清洗一篇纯写作自省札记（无角色 / 桥段 / 剧情元素）
- **THEN** `nc-clean` 将其标为 `int`，跳过角色叙事校验，不生成任何 `ac-*`/`pp-*`/`po-*`/`tl-*` 卡片，产物进入 `int` 领域索引

#### Scenario: 低置信片段标 unc 而非强行归类
- **WHEN** 某分片同时含小说构思与论文思路、无法判定主领域
- **THEN** 该片段标 `unc`，留在原作用域 inbox 等待作者手动指定类型，MUST NOT 被自动塞进 `nov` 或其他具体领域

#### Scenario: ser 标签只指向谱系能力不新增类型码
- **WHEN** 素材属于某套分多卷系列丛书的缩略稿 / 宣发物料
- **THEN** 标为 `ser` 并携带 `lineage` 谱系 ID，由 `nc-谱系*` 承接卷号 / 缩略稿 / 宣发稿关联；book-lineage 的 7 类缩写白名单保持不变

### Requirement: nc-clean MUST 支持 LLM 对话语料的降噪与分片切割

针对 LLM 对话导出语料「来回拉扯 / 试错 / 无效客套 / 中途换方向 / 混杂多类内容」的特点，
`nc-clean` SHALL 执行专属流水线：① 降噪（剔除无效客套、重复追问、模型空泛套话、格式碎块）；
② 分片切割（识别主题边界，一段对话若混杂多个领域 MUST 拆成多条独立素材，MUST NOT 强行塞进同一
分类）；③ 对每片打领域标签；④ 元信息自动挂载（`source` 来源如 Grok / 豆包 / 千问对话导出、
`origin_time` 原始对话时间、`theme` 一句话主题摘要、`lineage` 谱系 ID 若归属某系列丛书）；
⑤ 输出干净素材副本 + 一份差异对比（哪些被删、哪些被拆分）。`--no-split` 时 MUST 整段作为单条
素材不分片。

#### Scenario: 混杂对话被拆成多条独立素材
- **WHEN** 一段对话依次涉及 NPD 男主出场桥段构思、对爽文写法内核空洞的自省、一篇后 AI 时代孤独文献检索
- **THEN** `nc-clean` 分片输出 3 条独立素材，分别标 `type=nov` / `type=int` / `type=ref`，各带 source / origin_time / theme 元信息，并附差异对比说明拆分依据

#### Scenario: --no-split 整段保留
- **WHEN** 作者对一段完整复盘对话加 `--no-split`
- **THEN** 整段作为单条素材处理，不做主题分片，仅做降噪与打标

### Requirement: nc-clean MUST 支持三级作用域并按就近原则路由产物

`nc-clean` SHALL 支持三级清洗粒度：`--scope=global`（扫描顶层全局 `res/inbox/**`）、
`--scope=project`（扫描当前项目 / 经 `--path=<dir>` 显式指定的某项目 `res/inbox`）、
`--file=<path>`（仅处理单个指定文稿，自动判断其父目录属全局还是某项目）。清洗成功的干净素材
SHALL 就近存入**该作用域对应的 `res/material`**：全局清洗 → 全局 `res/material`；项目内清洗 →
该项目 `res/material`；`--file` 跟随文件所在 inbox 的作用域。带 `lineage:谱系ID` 的素材 MAY
强制定向到指定谱系目录。MUST NOT 自动跨项目迁移成品素材（定向迁移不在本技能范围，需作者另行
显式操作）。`unc` 待确认素材 MUST 放回**原作用域** inbox 并附标记，MUST NOT 跑到其他作用域。

#### Scenario: 项目内清洗产物不出项目
- **WHEN** 在 `proj-v02` 目录执行 `nc-clean --scope=project`，inbox 内含 vol2 剧情对话导出
- **THEN** 全部干净素材输出到 `proj-v02/res/material`，更新 `proj-v02` 自身 index；不确定片段留在 `proj-v02/res/inbox`，不跑到 `proj-v01` 或顶层全局目录

#### Scenario: 全局清洗按 lineage 定向
- **WHEN** 全局 `res/inbox` 中某素材自带 `lineage: SHZ`
- **THEN** 该素材定向输出到 SHZ 谱系对应目录，其余无归属零散素材进全局 `res/material`

#### Scenario: 单文件清洗跟随所在作用域
- **WHEN** 执行 `nc-clean --file=./proj-s01/res/inbox/chat-llm-20261030.md`
- **THEN** 仅处理该文件，产物进 `proj-s01/res/material`；其 `unc` 分片与原文件同目录存放

### Requirement: nc-clean 产物 MUST 落 res/material 并联动作用域 index.yaml

每个作用域（全局根 / 各项目）SHALL 拥有 `res/material`（已清洗干净素材落盘区，与 `res/inbox`
原始封存区配对）与一份作用域级 `index.yaml`（登记已入库素材：uid / 领域标签 / theme / source /
origin_time / file_path / status / lineage）。`nc-clean` 写入 material 后 SHALL 同步更新**当前
作用域**的 `index.yaml`：全局清洗 → 全局根 index.yaml；项目内清洗 → 该项目 index.yaml。
`unc` 标记素材 MUST NOT 写入 index，待作者人工标定类型后再入库登记。原始 inbox 文件默认保留
不动；`--archive` 时清洗成功后将原文件移入 `history/archive` 归档而非删除。

#### Scenario: 清洗后更新对应作用域索引
- **WHEN** 全局清洗产出 5 条干净素材
- **THEN** 5 条写入全局 `res/material` 并登记进全局根 `index.yaml`；其中 1 条 `unc` 不入 index，留全局 inbox 待标定

#### Scenario: --archive 归档原文件
- **WHEN** 作者加 `--archive` 完成一次项目清洗
- **THEN** 干净素材入项目 `res/material`，原始 inbox 源文件移入 `history/archive`，不在 inbox 残留

### Requirement: nc-clean MUST 保留 simple/deep 模式并按领域分化 deep 校验

`nc-clean` SHALL 保留 `simple` / `deep` 两档：`simple` 只做降噪、去重、分片、打标，轻量处理、
不做深度推演校验（适合 `log` / `rdr` 等）；`deep` 在清洗之后附加**领域专属**校验——
`nov-deep`（五感 / 空间 / 性格标尺 / 剧情冲突，照旧）、`ref-deep`（引文标注 / 逻辑断层 / 论点前后矛盾）、
`int-deep`（思路时序一致性，自省记录里前后观点冲突标红）、`ser-deep`（谱系一致性：卷号 / 前传后传设定 /
缩略稿与正文冲突）。`deep` 校验 MUST 按素材领域标签选择对应分支，MUST NOT 对非 `nov` 素材套用
角色叙事校验。

#### Scenario: int 素材走 int-deep 而非 nov-deep
- **WHEN** 对一篇 `int` 自省札记执行 `nc-clean --mode deep`
- **THEN** 附加 `int-deep` 思路时序一致性校验（前后观点冲突标红），不触发五感 / 性格标尺 / 剧情冲突等 `nov-deep` 检查

#### Scenario: simple 模式轻量处理
- **WHEN** 对一批 `log` 日志札记执行 `nc-clean --mode simple`
- **THEN** 仅做降噪 / 去重 / 分片 / 打标，不做任何深度推演校验

### Requirement: nc-clean MUST 提供作者可控开关且不改变技能计数

`nc-clean` SHALL 提供可选开关：`--force-type=<tag>`（强制覆盖自动分类，`--force-nov` 为其特例，
把全部素材当小说素材）、`--no-split`（禁止分片）、`--only-clean`（仅降噪，不自动分类不入库，
控制台预览干净文本）、`--archive`（清洗成功后原文件归档到 history）。本变更 MUST 仅扩展
`nc-clean` 一个技能的能力面，MUST NOT 新增独立技能；技能总数保持 33，六组分类不变。联动技能
复用既有能力：`nc-query` 支持按素材领域标签过滤（如 `type:int theme:创作瓶颈`）；`nc-plan` /
`nc-编排` 仅对 `nov` 类型触发剧情规划，`ref`/`log`/`int`/`rdr` 不触发；`nc-研判` 对 `int`/`ref`
做逻辑审校而非叙事审校；`ser` 由 `nc-谱系*` 承接。

#### Scenario: --only-clean 仅预览不落盘
- **WHEN** 作者执行 `nc-clean --only-clean <file>`
- **THEN** 仅输出降噪后的干净文本到控制台，不做分类、不写 material、不更新 index

#### Scenario: --force-nov 批量导入剧情素材
- **WHEN** 老用户批量导入一批确定是剧情的素材并加 `--force-nov`
- **THEN** 全部素材强制按 `nov` 路由，跳过自动领域识别

#### Scenario: 技能计数与六组分类不变
- **WHEN** 本能力落地后核对 SKILL.md / README / skill-catalog / USAGE / skill-reference 五处
- **THEN** 技能总数仍为 33，六组分组不变，`nc-clean` 仍在 A 工程初始化 & 素材资产组

### Requirement: nc-clean 全流程 MUST 遵守提案制并对存量工程向后兼容

`nc-clean` 的所有产出——干净素材副本、`res/material` 写入、作用域 `index.yaml` 更新、`--archive`
归档移动——SHALL 一律以完整草案形式输出到对话，由作者确认后自行落盘；AI MUST NOT 直接
`edit` / `write` 使用方工程的任何文件。存量工程无 `res/material` 目录 / 无作用域 `index.yaml` 时
SHALL 视为未启用本能力，`nc-clean` 行为与改造前完全一致（仍产出干净副本、原始素材不动）；
MUST NOT 因缺目录报错或强制迁移。

#### Scenario: 产物走提案制由作者落盘
- **WHEN** `nc-clean` 完成一次全局清洗
- **THEN** 它在对话中输出每条干净素材的完整 Markdown 草案 + 目标 `res/material` 相对路径 + 作用域 index.yaml 变更草案，作者确认后才落盘，AI 不执行写盘

#### Scenario: 存量工程未启用时行为不变
- **WHEN** 使用方工程无任何 `res/material` 与作用域 `index.yaml`
- **THEN** `nc-clean` 按改造前行为产出干净副本、原始素材保留不动，不报缺目录错误、不强制建目录
