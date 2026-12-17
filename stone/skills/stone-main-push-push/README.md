# stone-main-push-push（总纲）

Stone 专家能力体系的总纲与唯一入口：回答「怎么工作」，不承载专业知识。

> 本体系是**技能模式**：专家 = 按需加载的方法技能（判断镜片），不是预置身份的子代理；主 agent 仍是通用 agent，派发子代理时技能随提示词走（可选）。对照见包文档 `docs/architecture.md` 第一节。

## 技能包与相对位置

本技能属于 Stone 技能包：5 个技能同级平铺（`stone-main-push-push` / `stone-expert-map` / `stone-business-map` / `stone-expert-product` / `stone-expert-designer`）。从本技能目录看，其他 4 个技能在 `../<技能名>/`；仓库包根（`README.md`、`package.json`、`docs/`）在 `../..`；安装进技能库后 5 个目录同样平铺在技能库根下。

**导入整套**：被要求「安装/导入 main 技能」时，先看 `..` 里是否有其他 `stone-*` 目录 → 把 5 个技能目录全部复制/链接到目标技能库（`<技能库>/<技能名>/SKILL.md`）→ 校验 5 个目录齐全。缺 map/expert 会让加载链断在「查无匹配」。

## 加载链中的位置

```
入口（提示词 / SOUL / description 自动命中）
  → stone-main-push-push（分诊、加载分级、loop、验证、汇报、沉淀）
  → stone-expert-map（专业路由）/ stone-business-map（业务指针）
  → stone-expert-product / stone-expert-designer（专家能力）
  → 当前阶段 1 份 references/ 方法文档
```

专家技能也可被单独加载（各自 SKILL.md 自带立场、导航、交付契约，不依赖 main）。

## 内容

| 文件 | 内容 |
|---|---|
| `SKILL.md` | 体系地图、何时用/不用 map、加载分级、loop、交付落点、汇报入口、work tools 扩展位、沉淀入口、失败兜底、常见坑、最小示例 |
| `references/routing.md` | 分诊表、加载分级（轻量/标准/完整）、加载顺序与预算、防 map 泛滥规则、多候选、查无匹配 |
| `references/loop-protocol.md` | 阶段与门禁、loop 节奏（继续/收敛/停下问 owner/回退）、验证与 fresh-context 复核分级、上下文纪律、终止条件 |
| `references/reporting.md` | 沟通/汇报标准：四类信息与四问、先判断后汇报、具体四要素、翻译五步法、抽象词黑名单、读者测试、惜字规则、汇报模板、自检 |
| `references/growth.md` | 三层沉淀与晋升链、三闸、晋升与退役、技能与 map 准入、审计 |
| `references/dispatch.md` | 子代理派发（work tool，可选建议）：何时附技能（专业判断类）与何时不必（调研/取证/常规执行）、提示词骨架、复核型子代理建议、常见误用 |

## 关键约定

- 只有两张 map；map 只放指针与触发问句；不新增第三张索引。
- 按阶段只读当前需要的 1 份 reference，不预读全套。
- 任务中技能目录只读：经验写个人库（`~/.stone/`）或项目资产（`docs/design/`），改技能走候选与复核。
- 汇报先判断再翻译，结论 ≤50 字，要 owner 决策 ≤3 件。
- 高风险交付 / 评审要出 PASS 放行结论 → fresh-context 复核（产出者不自评 PASS）。

## 扩展

work tools（后续 distribution 等）同放 `references/<tool>.md` 并在 `SKILL.md` 列一行入口；不新建平级 main 技能。
