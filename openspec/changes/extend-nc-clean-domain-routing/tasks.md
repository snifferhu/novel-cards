# Tasks

## 1. 领域标签契约与参考文档（references/）

- [ ] 1.1 新建 `references/clean-domains.md`：定义素材领域标签集合（`nov/log/ref/int/rdr/ser` + `unc` 待标定态），每类的含义 / 典型来源 / deep 校验分支 / 入库去向；显式声明该标签维度**独立于** book-lineage 7 类谱系缩写白名单与 16+ 卡类型 id 前缀体系（三维正交），并给出 `ser` 标签携带 `lineage` 指向 `nc-谱系*` 的说明
- [ ] 1.2 在 `references/clean-domains.md` 写 LLM 对话语料专属清洗流水线（降噪 → 分片切割 → 自动打标 → 元信息挂载 source/origin_time/theme/lineage → 干净副本 + 差异对比），含混杂对话拆分为多条独立素材的判定规则与 `--no-split` 例外
- [ ] 1.3 在 `references/clean-domains.md` 写三级作用域（`--scope=global` / `--scope=project` / `--file=<path>`）解析链与就近路由铁则（产物落该作用域 `res/material`、`unc` 留原作用域 inbox、带 `lineage` 强制定向、不跨项目自动迁移），复用 multi-work 的「不静默猜测」解析链
- [ ] 1.4 在 `references/clean-domains.md` 写 simple/deep 模式按 domain 分化的校验矩阵（nov-deep/ref-deep/int-deep/ser-deep 各自检查项，非 nov 不套角色叙事校验）与可选开关语义（`--force-type`/`--force-nov`/`--no-split`/`--only-clean`/`--archive`）
- [ ] 1.5 在 `references/clean-domains.md` 写提案制边界（所有产出走草案由作者落盘）与向后兼容条款（无 `res/material`/无作用域 index 视为未启用，行为回退改造前，不报错不强迁）

## 2. 目录与数据分层约定（layout / data-layering）

- [ ] 2.1 修改 `references/layout.md`：在 v1.0 目录树新增 `res/material/`（已清洗素材落盘区，与 `res/inbox` 配对）+ 各作用域级素材登记 `index.yaml`；在「各目录职责速查」表加 `res/material` 行（`.md` 业务源头层定位）
- [ ] 2.2 在 `references/layout.md` 新增小节显式区分**两个 index.yaml**：书内谱系索引（每本书根 `SHZ/index.yaml`，`nc-lineage-*` 维护，7 类缩写）vs 作用域素材登记索引（全局根 / 各项目 `res/` 旁，`nc-clean` 维护，domain 标签），用不同小标题 + 定位语 + 对比表防混淆
- [ ] 2.3 修改 `references/data-layering.md`：在四层表中为 `res/material` 的 `.md` 素材补「业务源头层（干净未建卡素材）」归属说明，并一句话点明它与 `cards/corpus/` 语料卡的边界（material=未建卡，corpus=正式语料卡）
- [ ] 2.4 在 `references/layout.md` 的 install.sh 骨架段补 `res/material/.gitkeep` 行，与 §安装与迁移 的目录树保持一致

## 3. 技能清单与入口同步（skill-catalog / SKILL.md）——保持 33 计数

- [ ] 3.1 修改 `references/skill-catalog.md` A 组 #3 `nc-clean` 行：简要职责更新为「多类型素材领域路由清洗（LLM 对话语料分片 + 三级作用域就近落 res/material + 作用域 index 联动）」，OO 归属保持 `StoryWorld.clean_object()`
- [ ] 3.2 修改 `references/skill-catalog.md` §3 入参/产物表 `nc-clean` 行：入参补 `--scope global/project` / `--path` / `--file` / `--mode simple/deep` / `--force-type` / `--no-split` / `--only-clean` / `--archive` / `--work`；产物改为「干净素材副本（提案）→ 作者确认后落 `res/material` + 作用域 `index.yaml` 登记（unc 不入 index）+ 差异对比」
- [ ] 3.3 确认 `references/skill-catalog.md` 双语别名 JSON 中 `nc-clean`/`nc-清洗` 映射不变、技能总数仍 33、六组分类不变（本变更不新增技能）
- [ ] 3.4 修改 `SKILL.md` 速查表 A 组 `nc-清洗` 行职责描述 + 触发场景自然语言话术（补「多类型素材清洗 / LLM 对话导出语料 / 全局·项目·单文件三级粒度 / 识别存疑放 inbox 待标定」）
- [ ] 3.5 核对 SKILL.md / README / skill-catalog / USAGE / skill-reference-zh 五处技能计数仍为 33、六组分组一致（AGENTS.md §7 自检通过）

## 4. 联动技能职责分离说明（不新增技能，仅补入参/边界）

- [ ] 4.1 在 `references/skill-catalog.md` 或 clean-domains.md 补联动说明：`nc-query` 支持按 `domain` 标签过滤（如 `type:int theme:创作瓶颈`）；`nc-plan`/`nc-编排` 仅对 `nov` 触发剧情规划，`ref/log/int/rdr` 不触发；`nc-研判` 对 `int`/`ref` 做逻辑审校而非叙事审校；`ser` 由 `nc-谱系*` 承接
- [ ] 4.2 明确 `nc-clean` 与 `nc-素材` 的分工：`nc-素材` 管原始收纳入库（过通胀过滤器 gate），`nc-clean` 管清洗 / 分片 / 领域路由；非 `nov` 领域素材是否过三问的边界在 clean-domains.md 写明（建议：log/int/rdr/ref 默认跳过 Q3 否决项，nov 照旧过 gate）

## 5. 使用方工程骨架与运行时（install.sh / nc_validate.py）

- [ ] 5.1 修改 `install.sh`：`--project` 的 `mkdir -p` 列表与 `.gitkeep` 循环各新增 `"$PROJECT/res/material"`（幂等，不建任何素材文件，只建空目录 + .gitkeep）
- [ ] 5.2 修改 `tools/nc_validate.py`：新增对 `res/material` 素材 frontmatter 的纸面校验（domain 标签 ∈ 合法集合 / `unc` 素材 MUST NOT 出现在作用域 index.yaml / 必备字段），挂到 audit 子命令；保持零第三方依赖（仅标准库）、只读不写盘、缺失时降级纸面校验的铁律
- [ ] 5.3 在 `examples/` 下新增 `clean-domains-demo/`（假名占位，如 `chat-llm-demo.md` 混杂对话 + 期望分片输出 + 校验结果表），不写真实素材内容

## 6. 模板与用户手册（templates / USAGE.md）

- [ ] 6.1 修改 `templates/agents-zh.md` 与 `agents-en.md`：补 nc-clean 领域路由引导话术（中英节结构一一对应，占位符集合不变）
- [ ] 6.2 修改 `templates/quickstart-zh.md` 与 `quickstart-en.md`：在素材流程节点补一句 nc-clean 多类型 / 三级粒度提示（占位符集合不变）
- [ ] 6.3 修改 `templates/skill-reference-zh.md` 与 `skill-reference-en.md`：nc-clean 行补领域标签 / 三级 scope / 开关说明（auto_invokable 仍 false，33 技能全量备查表不变）
- [ ] 6.4 修改 `USAGE.md`：新增「nc-clean 多类型素材清洗」操作手册小节（定位 / 领域标签表 / 三级调用模式表 / 参数清单 / 联动说明 / 向后兼容声明），与 §3.x 既有结构对齐

## 7. 验证与一致性自检

- [ ] 7.1 跑 `openspec validate extend-nc-clean-domain-routing --strict` 通过
- [ ] 7.2 grep 自检：`res/material` 在 layout/data-layering/install.sh/USAGE 表述一致；两个 index.yaml 的区分在 layout.md 显式成立；领域标签集合在 clean-domains/skill-catalog/SKILL/USAGE/templates 五处一致
- [ ] 7.3 核对 AGENTS.md §7 自检清单逐项通过（frontmatter 三键 / 提案制无直接写盘措辞 / 33 技能计数 / 六组分类 / 双端兼容 / tools 只读铁律 / OO 透镜对齐）
- [ ] 7.4 `python3 -m py_compile tools/nc_validate.py` 编译通过；对 `examples/clean-domains-demo/` 跑一次 audit 子命令确认纸面校验行为符合预期
