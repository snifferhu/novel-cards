# Spec Delta

## MODIFIED Requirements

### Requirement: 合并后 MUST 通过跨契约一致性 grep 自检

rebase 与手工调和完成后，MUST 运行一组全仓 grep 验证两套契约在六个重叠文件中一致落地，且既有铁律未被破坏。

#### Scenario: baseline_prototype 六处一致
- **WHEN** 运行 `grep -rl 'baseline_prototype' AGENTS.md README.md SKILL.md references/card-schema.md references/skill-catalog.md references/data-layering.md`
- **THEN** 六个文件 MUST 全部命中（每个文件至少一处提及该字段或其关联措辞），证明远端契约在六处均落地

#### Scenario: OO 透镜引用六处仍在
- **WHEN** 运行 `grep -l 'oo-model.md' AGENTS.md README.md SKILL.md references/card-schema.md references/skill-catalog.md references/data-layering.md`
- **THEN** 本地 OO 透镜交叉引用 MUST 在六处仍完整存在（合并未误删本地侧注解）

#### Scenario: 铁律未被破坏
- **WHEN** 合并后校验
- **THEN** ① `SKILL.md` frontmatter 仍仅三键；② 技能计数在 SKILL / README / skill-catalog 三处一致（本变更引入 `nc-清洗-核验`(nc-clean-audit) 后为 34，若该变更尚未并入则维持 33——以「三处数值彼此相等」为判定标准，不锁死单一数字）；③ auto_invokable=true 仍仅 `nc-量化` / `nc-图谱` / `nc-节奏` 三个（`nc-clean-audit` 为 user_trigger_only，不计入）；④ `tools/nc_validate.py` 仍为零第三方依赖单文件
