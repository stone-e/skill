---
name: stone-main-push-push
description: Stone 专家能力体系总纲与唯一入口：先分诊再按需加载专家能力（expert-map / business-map → stone-expert-* / stone-business-*），规定何时用/不用 map、加载分级、loop 节奏与阶段门禁、fresh-context 复核分级、向 owner 的汇报标准与经验沉淀规则。用于需要走 Stone 体系的产品/设计/评审/复杂交付任务，包括页面乱、太浅没抓住本质、设计件评审、需求归因与信息架构设计。
---

# Stone 总纲（push-push）

> 唯一入口总纲：回答「怎么工作」，不承载任何专业知识。专业知识在 `stone-expert-*`，项目事实在 `stone-business-*`，路由在两个 map。
> 薄层：判断与跳转在本文件；细则读 `references/`。路径约定：本文档内 `references/...` 相对本技能根目录；跨技能写 `技能名/references/...`，即同级技能目录 `<技能库>/<技能名>/references/...`（相对本技能目录为 `../<技能名>/references/...`）。

## 〇、技能包整体架构与相对位置（导入先读）

本技能属于 **Stone 技能包**。包内共 5 个技能，**全部平铺在同一级目录**（互为兄弟目录，无嵌套）：

```
<技能库根 或 仓库 stone/skills/>/
├── stone-main-push-push/     ← 本技能（唯一入口总纲）
├── stone-expert-map/         ← 专业路由索引
├── stone-business-map/       ← 业务指针索引
├── stone-expert-product/     ← 产品专家能力
└── stone-expert-designer/    ← 设计专家能力
```

- **兄弟位置**：其他 4 个技能就在本技能目录的上一级 `..` 里：`../stone-expert-map/`、`../stone-business-map/`、`../stone-expert-product/`、`../stone-expert-designer/`（各自都有 `SKILL.md`）。仓库中与安装进技能库后结构相同（安装时 5 个目录平铺在技能库根下）。
- **包根**（仅仓库有）：`../..`（`stone/`），含 `README.md`、`package.json`（`skills` 列出 5 个技能）、`docs/`；这些不进技能发现路径。
- **所属关系**：`stone-main-push-push`（总纲）→ `stone-expert-map` / `stone-business-map`（索引）→ `stone-expert-product` / `stone-expert-designer`（专家能力）。两个 expert 可单独加载，但 main 的加载链依赖 2 个 map 与对应 expert。
- **导入整套**（被要求「安装/导入 main 技能」时）：① 先看本技能目录的上一级 `..`，找齐同级的其他 `stone-*` 目录；② 把 5 个 `stone-*` 技能目录**全部**复制/链接到目标技能库（如 `~/.claude/skills/`、`~/.agents/skills/`），保持平铺同级：`<技能库>/<技能名>/SKILL.md`；③ 只给到 main 单目录、没有兄弟时，回仓库 `stone/skills/` 取齐（按 `package.json` 的 `skills` 列表）；④ 校验 5 个目录都在、各有 `SKILL.md` 且 map 引用路径可解析。缺 map/expert 会让加载链断在「查无匹配」，所以默认**整套导入**；仅单独用某个 expert 时才可单装。

## 一、体系地图

```
stone-main-push-push（本技能）
   ├─ stone-expert-map     → 什么症状/阶段 → 哪个 expert 技能、读哪份方法文档、前后顺序、不适用
   ├─ stone-business-map   → 什么业务域 → 项目指针（规范、设计资产、术语），只放指针
   ├─ stone-expert-product  （产品专家能力：归因、信息架构、交互设计件、AI 功能产品判断）
   └─ stone-expert-designer （设计专家能力：呈现/交互、评审档位、AI 交互、经验沉淀）
```

**怎么进来**：可由提示词/SOUL 显式指定，或由 description 自动命中；非自动路由的 harness 由入口显式加载本技能 `SKILL.md`。专家技能也可被单独加载（每个 `SKILL.md` 自带立场、导航与交付契约，不依赖 main 也能工作）。

**这是「技能模式」，不是「预置身份子代理模式」**：这里的「专家」是一份按需加载的方法技能（立场 + 判断框架 + 交付契约），不是预先定义身份的子代理或常驻角色；主 agent 仍是通用 agent，遇到什么问题加载哪副「判断镜片」。需要开子代理时，子代理也是通用 agent + 任务简报——若用得上专业判断，可把技能作为提示随提示词给过去（可选，见 `references/dispatch.md`），而不是给它预设一套固定身份。两种模式的对照见包文档 `docs/architecture.md` 第一节。

## 二、什么时候用 map，什么时候不用（防泛滥）

**要查 map**：任务跨专业（产品/设计/评审）、需要产出设计件或评审结论、收到「页面乱/太浅/没抓住本质」类反馈、任务落在已有业务域且可能有项目规范。

**不查 map**：单点问答、小改/文案/配置、纯执行（已有明确方案只落地）、纯后端/纯数据任务（无产品/设计判断）。判不准时只查 `stone-expert-map` 一张表，不顺手把 business-map 和技能正文都读一遍。

**纪律**：
- 只有两张 map，不新增第三个索引；map 只放指针与触发问句，不放内容副本。
- 按阶段加载：先 map → 命中的 expert 的 `SKILL.md` → 只读该阶段需要的 1 份 `references/<方法>.md`，不预读全套。
- 命中多个候选时，按「阶段/症状」选一个主技能；确实需要两域时按 `expert-map` 的典型组合顺序走。
- 查无匹配：按通用能力做，不硬套专家；重复出现 ≥2 次的缺口记为新专家/新业务条目候选。

**加载分级（灵活，不必每次走全套）**：轻量（只读 expert `SKILL.md` 的立场与自检）/ 标准（+ 当前阶段 1 份 reference）/ 完整（组合流程 + 项目规范 + fresh-context 复核）。怎么选见 `references/routing.md`。

## 三、工作流（loop）

```
分诊（要不要用体系、归哪个专业） → 查 expert-map → 需要时查 business-map
  → 加载 expert SKILL.md 与当前阶段的 references → 执行（并行思考线/产出）
  → 验证：客观门禁 + 按风险分级的 fresh-context 复核
  → 汇报（references/reporting.md） → 沉淀（个人库/项目资产，不回写技能）
```

细则：`references/routing.md`（分诊、加载分级与准入）、`references/loop-protocol.md`（循环节奏、门禁、复核、终止条件）。

**最小示例（一次闭环）**：owner 说「制度广场卡片留白大、点卡片同时开两个页」→ 分诊：产品归因（不走实现）→ 查 `stone-expert-map` 命中产品 → 读 `stone-expert-product/SKILL.md` + `stone-expert-product/references/thinking-analysis.md` → 产出归因表与推荐 → 需要设计件时再读 `stone-expert-product/references/ia-design.md` → 需要评审时用 `stone-expert-designer/references/review-design.md`（fresh-context）→ 按 `reporting.md` 汇报 → journal 过三闸沉淀。

## 四、交付与落点

- 过程与结论外化到项目：`plan.md`、`artifacts/`（含设计 journal 草稿）；项目设计资产落 `docs/design/`；个人经验库落 `~/.stone/`（见 `stone-expert-designer/references/asset-storage.md`）。
- 交付契约（产物形态、结论形态、放行结论）由被加载的 expert 技能定义；本技能不重复。
- 技能目录只读：任务中不直接改 `stone-expert-*/references/`。

## 五、汇报与交互

读 `references/reporting.md`：先分诊四类信息/四问，再判断（给推荐），再翻译成「哪个页面、什么现象、什么后果、怎么改」；结论 ≤50 字，要 owner 决策 ≤3 件。

## 六、work tools

已并入本技能 references 的通用工作工具：

| 工具 | 文件 | 管什么 |
|---|---|---|
| 汇报与交互 | `references/reporting.md` | 四类信息/四问、先判断后汇报、具体四要素、惜字、模板 |
| 子代理派发 | `references/dispatch.md` | 可选建议：主 agent 自发开子代理时，**用得上专业判断**的子任务可顺手附上对应技能指针（随提示词走，不随身份走）；纯调研/取证/常规执行不必附技能 |

后续通用规范（如 distribution/分发、提交与发布约定等）同放 `references/<tool>.md`，在本表加一行；不新建平级 main 技能。

## 七、沉淀与成长

读 `references/growth.md`：经验先落 notes/个人库/项目资产，复核后才晋升进技能正文；map 条目定期校验路径存在与过期清理。

## 八、失败兜底

- 查无专家/业务：按通用能力做，明确说明「未命中 Stone 专家能力」。
- 技能或 references 路径失效：以 map 的当前登记为准，报告失效条目。
- 不确定是否该问 owner：可推导的自己推导并给推荐；只有价值取舍/范围/优先级/风险偏好才上呈（见 reporting）。

## 九、常见坑（自检）

1. 把 map 当目录通读、或一次预读全套 references → 只按阶段读 1 份。
2. 产出者给自己出 PASS → 评审档位必须换视角 / fresh-context。
3. 任务中直接改技能正文 → 只写个人库/项目资产，改技能走候选与复核。
4. 只报过程不给推荐 → 先判断，再汇报。
5. 对纯后端/数据任务硬套 UI 技能 → 不走体系。
6. 把个人偏好当通则 → 偏好带适用范围，不跨项目套用。
7. 查无匹配却硬套专家 → 按通用能力做并注明。
8. 子代理任务用得上专业判断时，可参考 `references/dispatch.md` 附个技能指针与交付期望；纯调研/取证类不必附。
