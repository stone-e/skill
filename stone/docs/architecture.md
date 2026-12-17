# Stone 体系架构与命名

## 一、核心概念：技能模式 vs 预置身份子代理模式

本包采用**技能模式**，不是传统的**预置身份子代理模式**。两者的差别是「能力从哪来」：

- **预置身份子代理模式（传统做法，不再采用）**：事先把每个「专家」定义成一个固定身份的子代理（角色文件 / 系统提示 / 工具与职责，如产品专家 bot、架构师 subagent、质量 bot）；主 agent 按组织分工把任务派给对应身份。行为由「你是谁」决定，多 agent 团队 / 固定角色编制是它的典型形态。
- **技能模式（本包）**：不预先定义专家身份与子代理编制。主 agent 是通用 agent；「专家」是一份按需加载的方法技能（`SKILL.md` + `references/`：立场 + 判断框架 + 交付契约 + 沉淀回路）。需要产品判断就加载 `stone-expert-product`，需要设计就加载 `stone-expert-designer`，同一上下文里按阶段切换「判断镜片」。行为由「这一刻加载了什么技能」决定。

| 维度 | 预置身份子代理模式 | 技能模式（本包） |
|---|---|---|
| 专家是什么 | 预先定义身份的子代理 / 角色 | 按需加载的方法技能（判断镜片） |
| 能力从哪来 | 角色定义 / 系统提示（你是谁） | 技能正文 + references（加载什么方法） |
| 组织方式 | 先建角色编制，再按身份派任务 | 先分诊，再按阶段加载技能 |
| 上下文 | 每个子代理独立一份，重复读项目、转述丢精度 | 默认同一上下文连续判断，结论外化到 `plan.md` / `artifacts/` |
| 派发子代理 | 子代理 = 某个固定角色 | 子代理 = 通用 agent + 任务简报；需要时**可选**随提示词附技能提示（`skills/stone-main-push-push/references/dispatch.md`） |
| 独立验证 | 靠「另一个角色」（如质量专家） | 客观门禁 + 高风险交付的 fresh-context 复核（按需） |
| 沉淀与成长 | 按身份写在角色文件 / 记忆里 | 经验落个人库 / 项目资产，复核后才晋升进技能正文 |
| 扩展方式 | 新增专业 = 新增一个角色 / 子代理编制 | 新增专业 = 新增一个 expert 技能 + 路由表一行 |

多 agent 团队的稀缺成本不是工时而是**上下文**：每个成员独立上下文 → 重复读项目、反复对齐契约、转述丢精度，且不论任务大小都要摆出整套角色。人类分工靠组织位置；agent 的分工靠**按需加载的判断镜片**。

一个类比（帮助理解，不是要求照做）：预置身份模式像「先招一批固定岗位的人，再派活」；技能模式像「一个人手边有一柜子方法手册，遇到什么问题抽哪本看」。**拟人化只保留判断立场**（用什么视角、依据什么判据、产出什么），不写人格吹捧、不建职级汇报关系、不预置身份。

## 二、四层结构与职责

| 层 | 命名模式 | 实例 | 职责 | 变更频率 |
|---|---|---|---|---|
| 总纲 | `stone-main-<机制>` | `stone-main-push-push` | 唯一入口：何时用/不用 map、分诊流程、loop 纪律、汇报、沉淀、work tools 扩展位 | 低 |
| 索引 | `stone-expert-map` / `stone-business-map` | 同左（固定名） | 只做路由：触发问句 → 技能/路径 → 顺序与不适用边界 | 中 |
| 专家能力 | `stone-expert-<专业域>` | `stone-expert-product`、`stone-expert-designer` | 专家能力包：立场 + 判断框架 + 交付契约 + 沉淀回路；方法文档在 `references/` | 低 |
| 业务领域 | `stone-business-<业务域>` | 未来按需建（如 `stone-business-qy-oa-ui`） | 某项目/业务域的事实、规范、指针 | 高 |

**expert 与 business 的边界**：expert 是跨项目可迁移的方法（稳定，写正文）；business 是项目事实（易变，只放指针，如 `docs/ui-spec`、项目 `docs/design/`、术语表），不放内容副本，否则必腐烂。

## 三、命名规范

- 全小写 kebab-case，前缀 `stone-`；目录名 = frontmatter `name`。
- **技能名不写方法名**（thinking / review 等是技能内部 references 的文档名，不是技能名）——避免 `stone-expert-product-thinking-analysis` 这类爆炸。
- 专家技能按专业域划分（`stone-expert-product`、`stone-expert-designer`，未来 `stone-expert-architect` 等）；一个专业域一个技能入口，阶段方法放 `references/<方法>.md`。
- 业务技能按业务域划分（`stone-business-qy-oa-ui` 等）。
- references 命名：`<方法>.md`（如 `thinking-analysis.md`、`ia-design.md`、`review-design.md`）、`<name>-template.md`、`<name>-checklist.md`、`<name>-rules.md`。
- 跨技能引用写「技能名 + 文档路径」；同一专家内部用相对 `references/<文件>.md`。
- 只有两个 map：不再新增第三个索引；新增专家/业务只往两张表加行。

## 四、合并判据（为什么是 2 个 expert 而不是 6 个技能）

一个专家技能被加载时，**同一时刻只该用到一个判断立场**。合并判据：

1. **判断立场与判据是否相同**：产品管「是什么、为什么、信息怎么组织」；设计管「怎么呈现、怎么操作、力度多大」。立场不同 → 两个 expert 域，不硬合。
2. **触发时机是否连续**：同域内 thinking → ia-design、interface → review 是阶段推进 → 放同一技能，入口给「阶段/症状 → 读哪个 reference」的导航表，避免多个 description 同时命中、模型选错。
3. **是否需要在同一上下文连续使用**：是则合并，省掉重复加载与跨技能对齐；需要独立视角的（review）保留独立文档档位。
4. **跨领域通用机制**（路由、汇报、验证、沉淀、map 准入）→ main；**项目事实** → business。

## 五、每个 expert 技能的统一骨架

```
SKILL.md（薄，入口）:
  1. 一句话定位 + 判断立场（不可妥协的几条）
  2. 何时加载 / 何时不该用（边界与不适用）
  3. 阶段导航表：阶段/症状 → references/<方法>.md
  4. 交付契约：产出物、结论形态、落点
  5. 与其他域的关系（跨 expert / business / review）
references/：方法文档（稳定，随仓库分发，只读）
```

`review-design` 是**评审档位**而非设计专家给自己打分：入口里写明换视角 / fresh-context 的触发条件（实现前关口、高风险交付），不得由产出者自评通过。

## 六、成长与维护

- 通用晋升/准入规则在 `stone-main-push-push/references/growth.md`；设计域的专用库结构与审计规则在 `stone-expert-designer/references/library-structure.md`、`growth-rules.md`。
- 运行时数据（个人经验库、项目设计资产）落点与读写时机见 `../skills/stone-expert-designer/references/asset-storage.md`（概述：[design-asset-storage.md](design-asset-storage.md)）。
- 技能正文只在复核后晋升时改；一次性个案先落 notes / 项目资产。

## 七、能力亮点（2026-12-16 深度检查补充）

| 文档 | 位置 | 内容 | 依据 |
|---|---|---|---|
| `craft-depth.md` | `stone-expert-designer/references/` | 尺度档位、布局响应、五态与时序、WCAG 2.2 增补、主题 token、性能感知（CD-01~33） | WCAG 2.2（W3C 2023-10）、Doherty 阈值、LCP/INP/CLS、Laws of UX |
| `playbooks.md` | `stone-expert-designer/references/` | 症状 → 先判断 → 先做 → 不要做 → 依据（层级/表单/数据/AI/无障碍） | 经验处方 + V/C/CD 编号 |
| `ai-interaction.md` | `stone-expert-designer/references/` | AI 功能设计：HAX 18 条、AI 五态、传统后台 AI 呈现手法、AI-01~12 走查 | Microsoft HAX Toolkit《Guidelines for Human-AI Interaction》（Amershi et al., CHI 2019） |
| `ai-feature.md` | `stone-expert-product/references/` | AI 产品判断：该不该做五问、任务价值翻译、边界与风险、交付追加项 | 产品判断 + HAX 对照 |

这些文件是技能内容的一部分（随仓库分发、只读方法），不是运行时数据；`expert-map` 已加对应路由行，`review-checklist` 已增补 WCAG 2.2（VI-41~47）与 AI 走查（VI-48~55）。
