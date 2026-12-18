# Design

## Context

`nc-clean` 当前在 `references/skill-catalog.md`（A 组 #3，入参「目标素材 id」→ 产物「独立干净副本，
原始素材不动」）、`references/layout.md`（`res/inbox` 封存约定与清洗提醒）、`restructure-v1-pipeline`
的 pipeline-flows spec（三场景流程里 nc-clean 是「杂乱才走」的可选节点）中被定义为**小说角色叙事
流水线的附属预处理**。它没有自己的主 spec，行为散落在上述文档中。本变更给它一个独立的 `nc-clean`
能力契约，并把它的定位从「小说清洗器」提升为「通用素材领域路由流水线」。

关键既有约束（不可破坏）：
- **提案制铁律**（hard-rules #1/#2）：AI 绝不 `edit`/`write` 使用方工程的卡片 / 素材 / 图谱文件，只出草案由作者落盘。
- **book-lineage 7 类谱系缩写白名单**（lineage.md §1.2 / hard-rules 30）：MAI/ABR/PRO/CAR/DRF/TST/REF，MUST NOT 自造新缩写。
- **16+ 卡类型 id 前缀体系**（card-schema.md）。
- **33 技能 / 六组分类一致性**（SKILL/README/skill-catalog/USAGE/skill-reference 五处 + AGENTS.md §7 自检）。
- **四层数据分层**（data-layering.md）：`.md` 业务源头 / `.json` 图森林真值 / `.yaml` 配置白名单 / `.html` 展示投影。
- **双端兼容 frontmatter 三键**（name/description/license）。
- **tools/nc_validate.py 只读零依赖铁律**。

## Goals / Non-Goals

**Goals:**
- 让 `nc-clean` 对 LLM 对话语料与多类型日常素材（日志 / 文献 / 自省 / 读者札记 / 系列丛书）都能正确清洗、分片、归类、落盘，不再被角色叙事逻辑绑架。
- 引入一套**独立于谱系 7 类与卡类型前缀**的素材领域标签维度，作为清洗路由与后续校验 / 检索的单一依据。
- 建立 `res/material`（已清洗素材落盘区）+ 作用域 `index.yaml`（已入库素材登记）的目录与索引机制，支持全局 / 项目 / 单文件三级作用域的就近路由。
- 全程遵守提案制；对未启用本能力的存量工程完全向后兼容。

**Non-Goals:**
- 不新增任何 `nc-*` 技能（保持 33），不新增卡类型、不扩展 book-lineage 7 类缩写白名单。
- 不实现跨作用域 / 跨项目的成品素材自动迁移（设计稿提到的 `nc-move` 在本仓库不存在，本变更不发明它；定向迁移留给作者显式操作或未来独立变更）。
- 不改变 `cards/` 卡片建模、`manuscript/` 成稿、审计校验组的任何行为。
- 不在本仓库写任何真实素材 / 卡片数据（examples 只用假名占位）。
- 不实现 GUI 可视化（远期 TODO，仅文字输出）。

## Decisions

### D1. 领域标签是「第三套独立枚举」，与谱系 7 类、卡类型前缀正交

**决策**：`nov/log/ref/int/rdr/ser`（+ `unc` 待标定态）是一套**素材来源领域标签**，存于 `res/material`
素材文件的 frontmatter 字段（如 `domain: int`），只用于清洗路由、deep 校验分支选择、`nc-query` 过滤。
它**不进入** `cards/` 卡类型、**不改** book-lineage 的 7 类谱系缩写、**不复用** 16+ 卡类型 id 前缀。

**理由**：用户明确选定「独立于谱系 7 类的新维度」。若并入谱系 7 类会直接违反 lineage.md 铁律 1
（MUST NOT 自造新缩写）并触发 book-lineage 主 spec 的需求级变更；若复用卡类型前缀则把「素材领域」
与「卡片建模类型」两个不同抽象层耦合。三维正交最干净：同一份素材既可标 `domain: nov` 又可在后续
经 `nc-角色` 落成 `ac-*` 卡，互不干扰。

**备选（弃）**：① 扩展谱系 7 类缩写——破坏铁律、波及 book-lineage spec；② 复用 corpus(co-) 等卡类型
作过滤维度——把领域语义塞进卡片建模层，且非叙事素材（log/int/rdr）根本没有对应卡类型。

**ser 的特殊处理**：`ser` 标签携带 `lineage: <IP短码>` 指向既有 `nc-谱系*` 能力，本身不新增谱系类型码；
`ser` 素材的卷号 / 缩略稿 / 宣发稿关联仍由 book-lineage 的 7 类缩写（ABR/PRO 等）表达。即 `domain`
是「这是系列丛书相关素材」的路由提示，真正的谱系结构仍落在 index.yaml 的 7 类条目上。

### D2. 所有写盘动作走提案制，material/index 也不例外

**决策**：用户明确选定「全部走提案制」。`nc-clean` 的干净副本、`res/material` 写入、作用域
`index.yaml` 更新、`--archive` 归档移动，**一律**以完整 Markdown / YAML 草案输出到对话，作者确认
后才落盘。AI 绝不直接 `edit`/`write`。

**理由**：这是本仓库最高优先级铁律（hard-rules #1/#2），且用户在澄清环节明确否决了「material/index
属机器层可自动写」的折中方案。一致性优先于自动化便利。

**与 book-lineage 的差异说明**：book-lineage 的 `index.yaml` 由 `nc-lineage-*` 自动维护（人勿手改），
那是谱系技能的既有契约；而 `nc-clean` 产出的作用域 `index.yaml`（素材登记）走提案制，二者是**不同的
index 文件**（前者是每本书根的谱系 `index.yaml`，后者是各作用域的素材登记 `index.yaml`），命名上需在
文档中显式区分以免混淆（见 D4）。

**备选（弃）**：material 自动写 + index 提案的分级方案——用户未选，且会让「哪些能自动写」的边界模糊，
削弱提案制的可预期性。

### D3. `res/material` 是 `res/inbox` 的配对落盘区，归 `.md` 业务源头层

**决策**：新增 `res/material/` 目录，存放「已清洗干净的素材」（`.md`，带 `domain`/`source`/`origin_time`/
`theme`/`status`/`lineage` frontmatter）。它与 `res/inbox/`（原始封存区，原样不动）配对：inbox 是
「待洗」，material 是「已洗」。每个作用域（全局根 / 各项目 `works/<id>/` 或独立项目根）各有一份
`res/material`。在四层数据分层中，`res/material` 的 `.md` 素材归**业务源头层**（同 `res/inbox` 的
原始格式定位，但已是结构化干净副本）。

**理由**：用户的目录路由规则要求「清洗出来的内容放到各自对应目录的素材目录中去」。`res/` 前缀天然
表达「素材资产区」，与 `cards/`（结构化卡片）区分开——material 是「干净但未建卡的素材」，避免与
`cards/corpus/` 的语料卡概念重叠。

**备选（弃）**：把干净素材直接写进 `cards/corpus/`——会把「未过建卡门槛的干净素材」与「正式语料卡」
混在一起，且非叙事素材（log/int/rdr）不该进 cards/。

### D4. 作用域 `index.yaml` 与书内谱系 `index.yaml` 显式区分

**决策**：`nc-clean` 维护的是**作用域素材登记索引**（全局根一份、各项目一份），记录该作用域下
`res/material` 里已入库素材的清单（uid / domain / theme / source / origin_time / file_path / status /
lineage）。它与 book-lineage 的**书内谱系索引**（每本书根 `SHZ/index.yaml`，由 `nc-lineage-*` 维护，
7 类缩写）是**两个不同文件、不同职责**。文档（layout.md / data-layering.md）MUST 用不同小标题与一句
定位语区分二者，防止作者 / AI 混淆。`unc` 素材不入任一 index。

**理由**：两个 `index.yaml` 同名极易混淆（一个管「素材登记」、一个管「书内卷章谱系」）。显式区分是
防止体系崩坏的关键（呼应 lineage.md §7 边界铁律的精神）。

### D5. 三级作用域解析复用 multi-work 的「不静默猜测」链

**决策**：`--scope=global` → 顶层 `res/inbox`；`--scope=project` → 当前项目（或 `--path=<dir>` 显式指定）
的 `res/inbox`；`--file=<path>` → 按文件父目录判定作用域。缺省（不带 scope/file）时，复用
multi-work-management 的作用域解析链（显式 → active_work → works[] 恰好一条 → 否则提示），
**绝不静默猜错作用域**。产物就近落该作用域 `res/material`，`unc` 留原作用域 inbox。

**理由**：与既有 `--work` 解析链一致，避免引入第二套作用域心智模型；「不静默猜测」是本仓库既定铁律。

### D6. deep 校验按 domain 分发，nov-deep 沿用既有审计逻辑

**决策**：`--mode deep` 时按素材 `domain` 选择校验分支：`nov`→五感/空间/性格标尺/剧情冲突（复用
`nc-校阅`/`nc-节奏` 既有检查项）；`ref`→引文标注/逻辑断层/论点矛盾；`int`→思路时序一致性；
`ser`→谱系一致性（卷号/前后传/缩略稿与正文冲突，复用 book-lineage 校验）。`simple` 不分发深度校验。
非 `nov` 素材 MUST NOT 套用角色叙事校验。

**理由**：用户明确要求 deep 按领域分化。复用既有审计逻辑而非新写，符合「技能职责不重叠、跨技能显式引用」原则。

### D7. 向后兼容：无 res/material / 无作用域 index 即视为未启用

**决策**：存量工程缺 `res/material` 或缺作用域 `index.yaml` 时，`nc-clean` 回退到改造前行为（产出干净
副本、原始素材不动、不做领域路由与 index 联动），MUST NOT 报错或强制建目录。`install.sh --project`
与 `nc-初始化` 生成的新骨架才包含 `res/material` + `.gitkeep`。

**理由**：与 book-lineage（无 index.yaml 视为未启用）、multi-work（无 works[] 视为隐式单本）的兼容策略
完全对齐，保证升级零摩擦。

## Risks / Trade-offs

- **两个 index.yaml 同名易混淆** → 缓解：D4 强制文档显式区分（不同小标题 + 定位语 + 表格对比），并在
  layout.md 目录树注释里写明各自职责；`nc-clean` 的作用域索引文件名仍叫 `index.yaml`（遵循用户设计稿），
  靠所在目录（作用域根 vs 书内 IP 根）与文档区分。
- **提案制降低批量清洗效率**（一次全局清洗可能产出几十条草案要逐条确认）→ 缓解：草案可按作用域 / 领域
  分组批量呈现，作者可整组确认；`--only-clean` 提供「只看结果不落盘」的轻量路径。这是用户明确选择的
  一致性代价，接受。
- **领域识别置信度不足时的 unc 堆积** → 缓解：unc 留原作用域 inbox 附标记，作者可随时手动标定后重跑；
  `--force-type` 提供人工兜底。unc 不入 index 避免污染登记。
- **res/material 与 cards/corpus 边界可能被作者误用**（把该建卡的素材一直堆在 material）→ 缓解：文档
  明确 material 是「干净未建卡素材」，建卡走 `nc-角色`/`nc-素材` 等；`nc-query` 可同时检索 material 与
  cards 但结果带来源标签。
- **design 稿引用的 `nc-move` 在本仓库不存在** → 已在 Non-Goals 显式声明本变更不实现跨作用域迁移、不发明
  新技能；定向迁移（带 lineage 的强制定向）仅在 D3/D5 的「同次清洗内按 lineage 定向落盘」范围实现，跨
  作用域的事后迁移留给作者显式操作。
