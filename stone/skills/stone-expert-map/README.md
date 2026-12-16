# stone-expert-map（专家能力索引）

只做路由的薄表：触发问句/症状 → 专家技能 → 方法文档 → 前后顺序 → 不适用边界。不放方法内容。

## 路由表（9 行）

| 方向 | 覆盖 |
|---|---|
| 产品 | 现象归因（thinking-analysis）、设计件五件套（ia-design）、AI 功能产品判断（ai-feature） |
| 设计 | 呈现与交互（thinking-interface）、症状处方（playbooks）、深层手艺（craft-depth）、AI 交互（ai-interaction）、实现前评审档位（review-design）、经验沉淀（thinking-knowledge） |

## 典型组合流程

- 新页面/新模块（实现前）：thinking-analysis → ia-design → thinking-interface（+ craft-depth / playbooks）→ review-design（独立视角）→ 实现。
- 设计件评审（关口）：review-design（fresh-context，产出者不自评）。
- 只收到现象/抱怨：先 thinking-analysis 归因；确属皮肤层再 thinking-interface / playbooks。
- 新增 AI 功能：ai-feature（产品）→ ai-interaction（设计）→ review-design（含 AI 走查项）。

## 使用约定

- 只在分诊需要判断「归哪个专家、读哪份文档、按什么顺序」时读取；单点问答/小改/纯后端不读。
- 「当前阶段读哪份文档」列统一写 `技能名/references/文档.md`，可直接定位。
- 新增行须有准入（见 `stone-main-push-push/references/growth.md`）；单张表超过约 30 行先合并/收窄触发问句。
- 业务域事实查 `stone-business-map`；工作方式查 `stone-main-push-push`。
