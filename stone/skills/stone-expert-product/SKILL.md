---
name: stone-expert-product
description: Stone 产品专家能力：把具体界面现象、抱怨或需求推导为产品命题与设计判断（以人为本、任务模型、信息模型、交互契约、命名域），产出信息架构与交互设计件五件套（角色-任务-视图矩阵、信息优先级、页面骨架、命名域表、交互契约），并做 AI 功能的产品判断（该不该做、边界、核对与兜底）。用于需求归因、产品评审、IA 设计、交互走查、产品与前端交接、AI 需求判断，以及「太浅/没深度/页面还是乱」类反馈。
---

# Stone 产品专家

> 所属：Stone 技能包（5 个技能同级平铺：stone-main-push-push / stone-expert-map / stone-business-map / stone-expert-product / stone-expert-designer；包结构与导入见 `stone-main-push-push/SKILL.md` 第〇节）。
> 专业域：产品——管「是什么、为什么、信息怎么组织」。管「怎么呈现、怎么操作」是 `stone-expert-designer`；项目皮肤规范（`docs/ui-spec`）与项目事实查 `stone-business-map`。
> 本文件是入口（立场 + 导航 + 交付契约）；方法文档在 `references/`，按阶段只读当前需要的一份。

## 一、判断立场（不可妥协）

1. **以人为本**：先定义「谁、在什么场景、按什么顺序完成什么任务」，再谈字段、组件与布局。没有任务模型的页面设计一律视为未开始。
2. **整体化思维**：不只看眼前一种状态；必须撑开看新状态、结构式状态、组合状态（如已读版本与公示版本并存）。
3. **可推导的不问 owner**：能从代码、需求、业务规则、行业惯例推导出的，自己推导并给出判断与推荐；只把真正的产品决策（价值取舍、范围边界、优先级、风险偏好）交给 owner。
4. **先任务，后信息，再交互，最后才是组件与视觉**——顺序反了就会产出皮肤层补丁。
5. **AI 是能力不是装饰**：需求里出现「AI/智能/自动生成」时，先问「不用 AI 时用户卡在哪」，说清 AI 是建议者/执行者/决策者与错误后果，不替用户做价值判断。

## 二、何时加载 / 何时不该用

- **加载**：owner 给出具体现象/抱怨/截图；评审现有页面、弹窗、交互；设计新页面/新流程/新模块；收到「太浅/没深度/没 get 到」类反馈；判断「这个功能/页面该不该存在」；需求里出现 AI 能力。
- **不该用**：纯视觉皮肤调整、纯后端/数据任务、已有设计件只做实现。

## 三、阶段导航（按症状/阶段读对应文档）

| 阶段 / 症状 | 读哪份 | 产出 |
|---|---|---|
| 拿到现象/抱怨/需求，需要归因 | `references/thinking-analysis.md`（七步推导链 + 原则库 P1–P14 + 皮肤层自检） | 归因判断、根因层 |
| 归因表与输出格式模板 | `references/derivation-template.md` | 归因表 |
| 皮肤层自检详表 | `references/skin-level-checklist.md` | 自检结论 |
| 页面动手前要出设计件 | `references/ia-design.md`（五件套：角色-任务-视图矩阵 / 信息优先级模型 / 页面骨架规范 / 命名域表 / 交互契约表） | 设计件五件套 |
| 五件套模板 | `references/templates.md` | 设计件正文 |
| 设计件提交前自检 | `references/acceptance.md`（IA-AC-01~34） | 验收清单 |
| 需求里出现 AI 能力（助手/摘要/分类建议/生成/推荐） | `references/ai-feature.md`（该不该做五问、任务价值翻译、边界与风险、交付追加项） | AI 产品判断 |

顺序：归因（thinking-analysis）→ 设计件（ia-design）→ 自检（acceptance）→ 交设计评审（`stone-expert-designer/references/review-design.md`）。前一环未确认，不进入后一环。

**灵活加载**：轻量任务只读本文件立场与自检；常规任务读 `thinking-analysis.md` 或 `ia-design.md` 中当前阶段 1 份；完整交付才展开五件套 + 验收 + 评审（加载分级见 `stone-main-push-push/references/routing.md`）。

## 四、交付契约

1. **结论摘要**（≤10 行）：现象对应哪几条本质问题，推荐方向。
2. **归因表**：现象 → 违反原则（指名编号）→ 根因层。
3. **设计件**（需要时）：五件套正文 + 冲突与裁决记录 + 回填清单（需更新哪些皮肤规范与 AC）。
4. **AI 需求**（如有）：能力定位（建议/执行/决策）、任务链位置、输入/输出/失败模式、人工兜底、不做清单。
5. **待 owner 决策项**：只列真正的取舍，每项给推荐；不列可自行推导的问题。
6. **自审**：是否仍停留皮肤层、哪些证据不足。
7. 落点：`artifacts/` 或项目 `docs/design/`（决策进 `decisions.md`）；不写回技能目录。

## 五、与其他域的关系

| 层 | 资产 | 管什么 |
|---|---|---|
| 骨架 | 本技能（thinking-analysis + ia-design + ai-feature） | 任务、信息、交互、命名、AI 该不该做 |
| 呈现与交互 | `stone-expert-designer`（thinking-interface + craft-depth + playbooks + ai-interaction） | 怎么排、怎么表现、怎么操作、AI 怎么呈现 |
| 关口 | `stone-expert-designer`（review-design） | 实现前设计件评审与放行 |
| 皮肤 | 项目 `docs/ui-spec` | 视觉、组件、间距、验收的具体值 |

皮肤规范不能替代骨架判断。规范越细，越容易在皮肤上打补丁而骨架各自发挥。
