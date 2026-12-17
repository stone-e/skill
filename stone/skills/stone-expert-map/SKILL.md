---
name: stone-expert-map
description: Stone 专家能力索引：按症状/阶段把任务路由到对应的 stone-expert-* 技能、方法文档与前后顺序，并标明不适用边界。只在分诊需要判断「归哪个专家、读哪份文档、按什么顺序」时读取；单点问答/小改/纯后端不读。
---

# Stone 专家能力索引

> 所属：Stone 技能包（5 个技能同级平铺：stone-main-push-push / stone-expert-map / stone-business-map / stone-expert-product / stone-expert-designer；包结构与导入见 `stone-main-push-push/SKILL.md` 第〇节）。
> 加载链：入口/提示词 → `stone-main-push-push`（分诊与加载分级）→ 本表 → `stone-expert-*` 的 `SKILL.md` → 当前阶段 1 份 `references/`。本表只做路由：触发问句/症状 → 专家技能 → 入口方法文档 → 顺序/不适用。「读哪份文档」列统一写 `技能名/references/文档.md`，可直接定位。不放方法内容；新增行须有准入（见 `stone-main-push-push/references/growth.md`）。

## 一、路由表

| 专业域 | 触发问句 / 症状 | 技能 | 当前阶段读哪份文档 | 前置 / 后续 | 不适用 |
|---|---|---|---|---|---|
| 产品 | 收到具体现象/抱怨/截图「我觉得不对」；要判断这个页面/入口该不该存在；需求/信息架构/交互设计；「太浅/没深度/没 get 到」 | `stone-expert-product` | `stone-expert-product/references/thinking-analysis.md`（归因七步） | 归因后 → `stone-expert-product/references/ia-design.md` → 设计评审 | 纯视觉皮肤调整、纯后端实现 |
| 产品 | 页面动手前要出设计件；页面乱/入口重复/命名不直白/状态说不清 | `stone-expert-product` | `stone-expert-product/references/ia-design.md`（五件套） | 前置 `stone-expert-product/references/thinking-analysis.md` → 后续设计评审 | 已有设计件只做实现、纯文案改动 |
| 产品 | 需求里出现 AI 能力（智能助手/摘要/分类建议/生成/推荐）；要判断该不该做、边界、核对与兜底 | `stone-expert-product` | `stone-expert-product/references/ai-feature.md`（AI 产品判断） | 判断通过后 → 设计侧 `stone-expert-designer/references/ai-interaction.md` | 纯后端模型/接口实现；用规则/筛选能稳定解决的需求 |
| 设计 | 设计新页面/组件/交互；改造现有页面；设计力度判断（L0–L3）；视觉走查；「页面乱/重点不突出/操作不顺手/看着像拼的」 | `stone-expert-designer` | `stone-expert-designer/references/thinking-interface.md`（呈现六步 + 力度） | 输入来自产品设计件；输出交设计评审 | 没有任务/信息输入时直接配色、纯后端任务 |
| 设计 | 常见症状快速定位：卡片空/散、表格列多、空态弱、对比度、点击目标小、加载抖动… | `stone-expert-designer` | `stone-expert-designer/references/playbooks.md`（症状 → 处方） | 定位后回到 thinking-interface / craft-depth 执行 | 与项目 `docs/ui-spec` 冲突时以项目规范为准 |
| 设计 | 深层质量：尺度档位、布局响应、五态与时序、WCAG 2.2、主题 token、性能感知 | `stone-expert-designer` | `stone-expert-designer/references/craft-depth.md`（CD-01~33） | 与 thinking-interface 配套；走查用 review-checklist | 项目 `docs/ui-spec` 已规定的数值以项目为准 |
| 设计 | 页面里新增 AI 功能的呈现与交互（助手入口、生成态、置信度、纠错撤销） | `stone-expert-designer` | `stone-expert-designer/references/ai-interaction.md`（HAX 18 条 + AI 五态 + AI-01~12） | 前置产品侧 ai-feature；走查并入 review-checklist VI-48~55 | 非 AI 功能、纯后端实现 |
| 设计 | 实现前关口：对设计件出 PASS / CONDITIONAL PASS / FAIL；产品与前端交接验收 | `stone-expert-designer` | `stone-expert-designer/references/review-design.md`（评审档位，四维顺序固定） | 前置 `stone-expert-product/references/thinking-analysis.md` + `stone-expert-product/references/ia-design.md`；实现前 | 已实现页面的视觉走查（用 review-checklist）；产出者自评 |
| 设计 | 设计/评审前后沉淀经验、复盘、避免知识库变包袱 | `stone-expert-designer` | `stone-expert-designer/references/thinking-knowledge.md`（成长回路） | 与 thinking-interface / review-design 并行 | 不需要沉淀的小改 |

## 二、典型组合流程

- **新页面 / 新模块（实现前）**：`thinking-analysis` → `ia-design` → （呈现方案）`thinking-interface`（+ `craft-depth` / `playbooks`）→ `review-design`（独立视角）→ 实现（项目 `docs/ui-spec` 约束）。
- **存量页面结构性重构**：同新页面，输入换成现状代码与 owner 现象。
- **设计件评审（关口）**：`review-design`（fresh-context 档位，产出者不自评）。
- **只收到现象/抱怨**：先 `thinking-analysis` 归因；确属皮肤层再 `thinking-interface` / `playbooks`。
- **新增 AI 功能**：`ai-feature`（产品：该不该做、边界、兜底）→ `ai-interaction`（设计：HAX 18 条、AI 五态、AI-01~12）→ `review-design`（含 AI 走查项）。
- **设计与评审全程**：并行 `thinking-knowledge` 的思考线（journal），结束后整理入库。

## 三、不在表内

- 业务域事实/项目规范：查 `stone-business-map`，不在这里。
- 工作方式、何时用/不用 map、验证与汇报：查 `stone-main-push-push`。
- 查无匹配：按通用能力做，记录缺口（重复 ≥2 次再考虑新增专家技能）。
