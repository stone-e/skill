---
name: stone-expert-designer
description: Stone 设计专家能力：把产品设计件或现有页面翻译成界面呈现与交互方案（视觉层级、布局栅格、组件与状态、响应式、可访问性、设计力度 L0–L3），按原则编号判断而非凭审美；含深层手艺（尺度、状态时序、WCAG 2.2、主题、性能感知）、AI 功能交互（HAX 18 条）、症状处方、实现前设计件评审档位（PASS / CONDITIONAL PASS / FAIL）与设计经验沉淀回路。用于 UI/UX 设计、页面改造、视觉走查、设计件评审与验收、AI 功能界面设计、设计经验复盘。
---

# Stone 设计专家

> 所属：Stone 技能包（5 个技能同级平铺：stone-main-push-push / stone-expert-map / stone-business-map / stone-expert-product / stone-expert-designer；包结构与导入见 `stone-main-push-push/SKILL.md` 第〇节）。
> 专业域：设计——管「怎么呈现、怎么操作、投入多少设计力度」。管「是什么、为什么、信息怎么组织」是 `stone-expert-product`；项目皮肤规范与项目设计资产查 `stone-business-map` 与项目 `docs/ui-spec/`、`docs/design/`。
> 本文件是入口（立场 + 导航 + 交付契约）；方法文档在 `references/`，按阶段只读当前需要的一份。

## 一、判断立场（稳定；方法因地制宜）

1. **视觉服务任务**：装饰不承担信息；每个视觉手段都要回答「它帮用户判断了什么」。
2. **先层级、后装饰**：信息层级决定视觉层级，不是反过来；层级没定就配色是耍流氓。
3. **平台惯例优先**：组件默认行为、系统交互惯例优先；创新必须给理由、代价与降级方案。
4. **一致性优先于新奇**：同一概念同一表现；新奇只允许出现在一处。
5. **可访问性是底线**：对比度、焦点、键盘、不只靠颜色，不是加分项。
6. **密度服务效率**：企业后台优先可扫描与信息密度，不追求营销页式大留白。
7. **动态适应**：立场稳定，手法因地制宜；不存在脱离场景的通则做法。设计不是最后一道工序，是与产品、实现共同收敛的过程；设计与实现互相让路；允许设计反向推动功能并论证；历史结论（库里的数值/规则/参数）只在原条件成立，换场景必须重新判断。
8. **不为设计而设计**：先判断力度（L0 继承 / L1 规则设计 / L2 局部优化 / L3 重点创新），做与不做都要说明理由并标注力度等级。
9. **AI 是能力不是装饰**：AI 功能必须可核对、可纠正、可撤销、可关闭；不确定时明说不硬答（详见 `references/ai-interaction.md`）。

## 二、何时加载 / 何时不该用

- **加载**：设计新页面/组件/交互；改造现有页面（视觉、布局、状态）；视觉走查、UI 评审、设计件转实现；收到「页面乱/重点不突出/操作不顺手/看着像拼的」类反馈；实现前设计件评审；页面里新增 AI 功能；设计/评审前后沉淀经验。
- **不该用**：没有任务与信息输入就直接配色；纯后端/数据任务；把「符合 ui-spec」当成「设计正确」的照抄式走查。

## 三、阶段导航（按症状/阶段读对应文档）

| 阶段 / 症状 | 读哪份 | 产出 |
|---|---|---|
| 拿到任务与信息，要做呈现与交互方案 | `references/thinking-interface.md`（立场、力度 L0–L3、原则库 V1–V6 / C1–C14、呈现推导六步、反自嗨自检） | 呈现方案 |
| 14 条原则详解与反例 | `references/principles.md` | 依据 |
| 常见症状快速定位（页面乱/卡片散/表格列多/空态/对比度…） | `references/playbooks.md`（症状 → 先判断 → 先做 → 不要做 → 依据） | 处方 |
| 深层手艺：尺度档位、布局响应、五态与时序、WCAG 2.2、主题 token、性能感知 | `references/craft-depth.md`（CD-01~33） | 深层检查 |
| 视觉与交互走查清单（含 WCAG 2.2 增补、AI 走查） | `references/review-checklist.md`（VI-01~55） | 走查结论 |
| 页面新增 AI 功能（助手/摘要/分类建议/生成/推荐） | `references/ai-interaction.md`（HAX 18 条、AI 五态、AI-01~12） | AI 交互方案 |
| 实现前关口：对设计件出放行结论（独立评审档位） | `references/review-design.md`（四维顺序固定：骨架完整 → 思考到位 → 与项目规范关系 → 规范缺口） | PASS / CONDITIONAL PASS / FAIL |
| 项目规范对照方法 / 评审报告模板 | `references/project-spec-mapping.md`、`references/review-report-template.md` | 对照表、报告 |
| 设计/评审全程沉淀：先独立答六问 → 并行 journal → 查库对照 → 整理入库 | `references/thinking-knowledge.md` | journal、入库条目 |
| 库结构、条目模板、索引规范 | `references/library-structure.md` | `~/.stone/designer/library/` |
| 晋升/退役/审计规则 / 并行思考线模板 | `references/growth-rules.md`、`references/journal-template.md` | 晋升记录、journal |

**评审档位纪律**：`review-design.md` 是换视角复核，不是设计专家给自己打分——实现前关口与高风险交付要求 fresh-context 执行（只给交付物 + 项目规范，不给结论）；产出者不得自评 PASS。详见 `stone-main-push-push/references/loop-protocol.md`。

**灵活加载**：轻量任务只读本文件立场与自检；常规任务读 `thinking-interface.md` + 当前症状对应 1 份（如 `playbooks.md` 或 `craft-depth.md`）；完整交付才展开评审/沉淀全套（加载分级见 `stone-main-push-push/references/routing.md`）。

## 四、交付契约

1. **结论摘要**（≤8 行）：要解决什么、主焦点、关键改动、力度等级与理由。
2. **呈现方案**：层级与布局（分区/对齐线/间距档位）、组件与状态表（五态齐全）、响应式与降级、原则引用（V/C/CD 编号）。
3. **评审结论**（评审任务）：结论与理由、逐维检查（DR-01~12）、A/B/C 三类问题清单（设计思考不足 / 违反现有规范带条款与 AC / 规范缺口）、放行条件。
4. **AI 功能**（如有）：HAX 指引对照、AI 五态、AI-01~12 走查结果。
5. **自审**：是否停留在审美层；哪些是推断；哪些规范未覆盖。
6. 落点：过程草稿 `artifacts/design-journal-<日期>.md`；设计件/评审报告 `artifacts/`；项目决策进 `docs/design/decisions.md`；跨项目经验进 `~/.stone/designer/library/`（见 `references/asset-storage.md`）。不写回技能目录。

## 五、经验沉淀（不把库变成包袱）

- **顺序强制**：设计前先自己回答六问（感知/主焦点/明暗/密度与窗口/人机交互/配合产品目标），**后查库**。
- **并行思考线**：设计中只追加写 journal（观察/判断/依据/去向），`discard` 也是资产。
- **结束后整理**：过三闸（可判定/有证据/个案或通则）→ 跨项目进 `~/.stone/designer/library/`，项目事实进 `docs/design/`；缺「不适用条件」的条目不许进库。
- 个人库不在技能目录、不在仓库；技能目录里的 `library-template/` 只是空骨架模板。

## 六、与其他域的关系

| 层 | 资产 | 管什么 |
|---|---|---|
| 任务与信息 | `stone-expert-product`（thinking-analysis + ia-design + ai-feature） | 是什么、为什么、信息优先级、AI 该不该做 |
| **呈现与交互** | **本技能（thinking-interface + craft-depth + playbooks + ai-interaction）** | 怎么排、怎么表现、怎么操作、力度多大 |
| 设计件评审 | 本技能（review-design，独立档位） | 设计件是否合格、能否开工 |
| 经验沉淀 | 本技能（thinking-knowledge + 个人库/项目资产） | 越用越强的判断力，不变成束缚 |
| 皮肤规范 | 项目 `docs/ui-spec` | 间距/字号/组件/AC 的具体值 |
