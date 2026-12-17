# Stone 专家能力体系（stone 场景包）

> 版本 0.1.0 · 本包是给 AI agent 使用的「专家能力」技能集合：一个总纲 + 两个索引 + 按需加载的专家能力。

## 一、体系分层

```
stone-main-push-push        唯一入口总纲：怎么工作（路由规则 / loop / 汇报 / 沉淀 / work tools）
        │
        ├── stone-expert-map      索引：什么问题 → 哪个专家技能 / 哪份方法文档
        └── stone-business-map    索引：什么业务域 → 项目指针（规范、术语、记忆）
                    │
                    ├── stone-expert-product    产品专家能力（是什么、为什么、信息怎么组织）
                    └── stone-expert-designer   设计专家能力（怎么呈现、怎么操作、怎么评审、怎么沉淀）
```

设计原则（详见 [docs/architecture.md](docs/architecture.md)）：

- **技能模式，不是预置身份子代理模式**：专家是可加载的方法技能（`SKILL.md` + `references/`），不是预先定义身份的子代理；没有"团队成员"，只有"这一刻加载哪副镜片"。详见 [docs/architecture.md](docs/architecture.md) 第一节。
- **契约先于协作**：交付契约（产物形态、结论形态、落点）写在专家技能里，不依赖跨 agent 通信。
- **知识按稳定性分层**：expert 是跨项目方法（稳定，随仓库分发）；business 是项目事实（易变，只放指针）；map 是路由（极薄，可维护）。
- **独立性是手段不是编制**：客观门禁 + 高风险交付的 fresh-context 复核，平时不要第二个 agent。
- **运行时数据不进仓库**：个人经验库落 `~/.stone/`，项目设计资产落项目 `docs/design/`（详见 `skills/stone-expert-designer/references/asset-storage.md`）。

## 二、技能清单

| 技能 | 角色 | 入口文档 | 技能说明 | 加载时机 |
|---|---|---|---|---|
| `stone-main-push-push` | 总纲 | `SKILL.md` | [`README.md`](skills/stone-main-push-push/README.md) | 开始一项需要走 stone 体系的工作时 |
| `stone-expert-map` | 专家索引 | `SKILL.md` | [`README.md`](skills/stone-expert-map/README.md) | 分诊：判断该加载哪个专家能力时 |
| `stone-business-map` | 业务索引 | `SKILL.md` | [`README.md`](skills/stone-business-map/README.md) | 任务落在已有业务域时 |
| `stone-expert-product` | 产品专家 | `SKILL.md` | [`README.md`](skills/stone-expert-product/README.md) | 需求归因、信息架构与交互设计件、AI 功能产品判断 |
| `stone-expert-designer` | 设计专家 | `SKILL.md` | [`README.md`](skills/stone-expert-designer/README.md) | 界面呈现与交互方案、深层手艺、症状处方、AI 交互、设计件评审、设计经验沉淀 |

每个技能目录含：`SKILL.md`（frontmatter `name`/`description` + 正文，agent 读取的入口）、`README.md`（人读说明：定位、导航、交付契约）、`_meta.json`、`references/`（按需加载细则）。

## 三、旧 → 新映射

本包由 `~/.agents/skills/` 下 6 个旧 `stone-*` 技能重建而来（旧技能暂未改动）：

| 旧技能 | 去向 |
|---|---|
| `stone-product-thinking-analysis`（含 2 references） | `stone-expert-product/references/thinking-analysis.md` + `derivation-template.md`、`skin-level-checklist.md` |
| `stone-product-standard-ia-design`（含 2 references） | `stone-expert-product/references/ia-design.md` + `templates.md`、`acceptance.md` |
| `stone-designer-thinking-interface`（含 2 references） | `stone-expert-designer/references/thinking-interface.md` + `principles.md`、`review-checklist.md` |
| `stone-designer-thinking-knowledge`（含 3 references + `library/`） | `stone-expert-designer/references/thinking-knowledge.md` + `growth-rules.md`、`library-structure.md`、`journal-template.md`；**实际知识库迁至 `~/.stone/designer/library/`** |
| `stone-designer-review-design`（含 2 references） | `stone-expert-designer/references/review-design.md` + `project-spec-mapping.md`、`review-report-template.md` |
| `stone-manager-standard-reporting` | `stone-main-push-push/references/reporting.md`（已改写为单 agent ↔ owner 形态） |

`D:\Workspace\skills\stone-flight-plan` 是个人出行工作流技能，不属于本体系，不迁移。

## 四、安装与维护

### 整包结构（相对位置）

5 个技能**全部平铺在 `skills/` 同一级**，互为兄弟目录；仓库里 `skills/` 的上一级是包根（含 `README.md`、`package.json`、`docs/`），安装进技能库后 5 个目录同样平铺在技能库根下：

```
stone/                             # 包根（仅仓库有：README.md / package.json / docs/）
└── skills/                        # 安装时映射为 <技能库根>/（如 ~/.claude/skills/）
    ├── stone-main-push-push/      # 入口总纲（SKILL.md 第〇节写了包架构与导入指引）
    ├── stone-expert-map/          # 专业路由
    ├── stone-business-map/        # 业务指针
    ├── stone-expert-product/      # 产品专家
    └── stone-expert-designer/     # 设计专家
```

### 导入整套

- 对 Agent 说「导入/安装 stone 的 main 技能」即可：main 的 `SKILL.md` 第〇节会告诉它其他 4 个技能在同级目录 `../stone-*`，把 5 个 `stone-*` 目录**一并**导入/链接到目标技能库（`~/.claude/skills/`、`~/.agents/skills/` 等），保持平铺同级：`<技能库>/<技能名>/SKILL.md`。
- **只装 `skills/*` 下的 5 个技能目录**；包说明 `README.md`、`docs/`、`package.json` 不进技能发现路径。
- 不要只装 `stone-main-push-push`：main 的加载链依赖 2 个 map 与对应 expert，缺了会断在「查无匹配」。
- 校验：5 个技能目录都在（各有 `SKILL.md`、`_meta.json`、`README.md`）；`stone-expert-map` 的路径引用可解析。

### 维护

- 新增技能：先加进 `package.json` 的 `skills` 与 `stone-expert-map` 路由表，再写目录（并与其余技能同级平铺）。
- 技能正文（`SKILL.md` 与 `references/`）是只读方法模板；运行时经验写入个人库/项目资产，不回写技能目录。
- 改内容先看 [docs/architecture.md](docs/architecture.md)；命名规范见同文档第三节。
