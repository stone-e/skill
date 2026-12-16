# 设计资产与经验沉淀的落点（运行时数据）

> 随技能分发的只有方法模板；**运行时数据不进仓库、不进技能目录**。按归属范围拆三处：跟人走的进 `~/.stone/`，跟项目走的进项目目录，过程草稿进 `artifacts/`。

## 一、四个落点

| 落点 | 位置 | 放什么 | 进 git |
|---|---|---|---|
| 方法模板 | 技能目录 `references/`、`library-template/` | 稳定方法、条目模板、规则 | 是（仓库） |
| 个人设计经验库 | 本机 `~/.stone/designer/library/`（Windows: `C:/Users/<用户>/.stone/designer/library/`） | 跨项目可迁移的 rules / heuristics / cases / inspirations / anti-patterns / preferences / proposals | 否（个人数据） |
| 项目设计资产 | 项目根 `docs/design/`（与既有 `docs/ui-spec/` 并列） | 本项目设计上下文、已拍板决策、项目偏好/拒绝项、本项目复盘案例 | 是（项目仓库） |
| 过程草稿 | 项目 `artifacts/design-journal-<日期>.md` | 设计/评审进行中的并行思考线（只追加） | 视项目约定 |

- `docs/ui-spec/` 仍是项目**皮肤规范与验收标准**（间距、字号、组件、AC）的既有落点，本方案不改它；`docs/design/` 放 `ui-spec` 之外的**设计判断与决策资产**，互相引用不复制。
- 项目资产不是个人库的副本：只在本项目成立的留项目；跨项目成立的按三闸晋升进个人库（条目写项目证据）。

## 二、个人库 `~/.stone/designer/library/`

```
~/.stone/designer/library/
  index.md            # 按场景索引
  rules/ heuristics/ cases/ inspirations/ anti-patterns/ preferences/ proposals/
```

- 首次使用：把技能目录里的 `library-template/` 复制为 `~/.stone/designer/library/`（已有库不覆盖）。
- 旧库迁移：若旧 `~/.agents/skills/stone-designer-thinking-knowledge/library/` 存在，一次性复制到 `~/.stone/designer/library/`（不覆盖已有条目）。
- 目录规范、条目模板见 `references/library-structure.md`；晋升/退役/审计见 `references/growth-rules.md`。
- 不放密钥、不放项目源码、不放完整规范副本；证据只写路径/ID/日期。

## 三、项目 `docs/design/`

```
<project>/docs/design/
  context.md          # 设计上下文：技术栈/壳/组件库/设计语言现状/规范在哪/设计力度基线（L0–L3）
  decisions.md        # 已拍板的设计决策与理由（日期 + 决策 + 替代方案 + 依据；只追加）
  preferences.md      # 本项目/owner 的稳定偏好与明确拒绝项（按项目生效）
  reviews/            # 设计件评审结论（可选，按日期/模块；也可放 artifacts）
```

- 按需创建，不预建空骨架（`decisions.md` 有第一条决策时才建）。
- `stone-business-map` 只登记指针（`docs/design/context.md`、`docs/ui-spec/README.md`）与触发词，不复制内容。

## 四、读写时机

| 时机 | 读 | 写 |
|---|---|---|
| 设计前 | 先独立回答六问（不看库）；再看项目 `docs/design/context.md`、`docs/ui-spec/` | — |
| 设计中 | — | 并行写 `artifacts/design-journal-<日期>.md` |
| 设计后 | 查个人库 `index.md` 与对应分类（判据 / 反例 / 灵感） | 对照结果（用/不用/改造 + 理由）写回 journal |
| 结束后 | — | 整理 journal：过三闸 → 跨项目进 `~/.stone/`，项目事实进 `docs/design/`；更新索引 |
| 晋升到技能 | 同一判断跨 ≥2 场景成立、经 owner 复核 | 才改仓库 `references/` |

**冲突裁决**：项目事实（`docs/ui-spec`、`docs/design/decisions.md`）> 个人库判据 > 灵感。库条目与当前事实冲突时以当前事实为准，并记「条目 X 在此失效」。

## 五、边界规则

1. 技能目录只读：任务中不直接改技能正文；要沉淀先写个人库/项目资产；值得进技能 → 提候选，复核后由 owner 确认改仓库。
2. 同一内容只落一处，另一处只放引用。
3. `~/.stone/` 属于本机用户，不进仓库、不进 `D:\Workspace\.memory\`、不写进任何 bot home。
4. 偏好类（P-xx）必须带适用范围与确认方式；不得跨项目套用。
5. 退役不删除：标 `deprecated` / `superseded by`。
