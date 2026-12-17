# skill 仓库

这里存放给 AI agent 使用的技能（skill）。仓库分为两类：

| 类型 | 位置 | 说明 |
|---|---|---|
| 场景包 | [`stone/`](stone/README.md) | Stone 专家能力体系：main 总纲 + expert/business 双 map + 专家能力技能（产品、设计） |
| 独立技能 | [`nima-dev-plus/`](nima-dev-plus/README.md) | 泥马开发 v4.1.0 — 全栈/后端需求迭代交付规范，与 stone 体系并行、互不依赖 |

两个入口互不依赖，可按任务选用：产品/设计/评审类走 `stone-main-push-push`，后端/全栈需求迭代交付走 `nima-dev-plus`。

## 目录结构

```
skill/
├── README.md                 # 本文件：仓库总览
├── nima-dev-plus/            # 独立技能：泥马开发 v4.1.0
│   ├── SKILL.md              # 技能正文（488 行）
│   ├── README.md             # 技能说明
│   ├── _meta.json            # 清单元数据
│   ├── icon.svg
│   └── references/           # 阶段细则 / HTML 模板 / 编码规范 / 示例
└── stone/                    # 场景包：Stone 专家能力体系
    ├── README.md             # 包说明（体系图、技能清单、旧→新映射）
    ├── package.json          # 包清单（entry、skills、install）
    ├── docs/                 # 体系设计文档（架构与命名、沉淀落点概述）
    └── skills/               # 5 个技能（只安装这一层）
        ├── stone-main-push-push/
        ├── stone-expert-map/
        ├── stone-business-map/
        ├── stone-expert-product/
        └── stone-expert-designer/
```

## 技能一览

### Stone 场景包（`stone/skills/`）

| 技能 | 用途 | 入口 | 触发 / 加载时机 |
|---|---|---|---|
| `stone-main-push-push` | 体系总纲与唯一入口：分诊、何时用/不用 map、加载分级、loop 与门禁、fresh-context 复核、汇报（reporting）、沉淀（growth）、work tools 扩展位 | [`SKILL.md`](stone/skills/stone-main-push-push/SKILL.md) | 需要走 Stone 体系的产品/设计/评审/复杂交付任务 |
| `stone-expert-map` | 专家能力索引：症状/阶段 → 专家技能 + 方法文档 + 顺序 + 不适用 | [`SKILL.md`](stone/skills/stone-expert-map/SKILL.md) | 分诊：判断归哪个专家、读哪份文档 |
| `stone-business-map` | 业务领域索引：业务域/触发词 → 项目指针（ui-spec、docs/design、术语），只放指针 | [`SKILL.md`](stone/skills/stone-business-map/SKILL.md) | 任务落在已有业务域（qy-oa-ui、qy-email、ms-moss、ms-portal-web） |
| `stone-expert-product` | 产品专家：现象归因（七步推导链 + P1–P14）、信息架构与交互设计件五件套（IA-AC-01~34）、AI 功能产品判断 | [`SKILL.md`](stone/skills/stone-expert-product/SKILL.md) | 需求归因、产品评审、IA 设计、AI 需求判断 |
| `stone-expert-designer` | 设计专家：呈现与交互方案、力度 L0–L3、深层手艺（CD-01~33）、症状处方、AI 交互（HAX 18 条）、实现前评审档位、经验沉淀回路 | [`SKILL.md`](stone/skills/stone-expert-designer/SKILL.md) | UI/UX 设计、页面改造、视觉走查、设计件评审、AI 界面设计、设计复盘 |

Stone 体系说明：包级说明见 [`stone/README.md`](stone/README.md)，设计取舍见 [`stone/docs/architecture.md`](stone/docs/architecture.md)。

### 独立技能

| 技能 | 用途 | 入口 | 触发 |
|---|---|---|---|
| `nima-dev-plus` | 泥马开发 — 全栈/后端需求迭代交付规范：阶段中文化、HTML 化产出、原型确认、需求内迭代、关键词知识图谱；双轨制（`context.json` 机器侧 + HTML 驾驶舱人侧） | [`SKILL.md`](nima-dev-plus/SKILL.md) | 召唤词 nima / 泥马 / 泥马开发；后端/全栈需求落地（执行修改 / 快速 / 完整三模式） |

说明见 [`nima-dev-plus/README.md`](nima-dev-plus/README.md)。

## 目录约定

- 一个场景包 = 一个顶层目录；包内用 `skills/<技能名>/` 放技能（目录名 = frontmatter `name`），包内 `README.md` + `package.json` 做说明与清单，`docs/` 放体系设计文档。
- 独立技能直接放在仓库根，沿用 `<技能名>/SKILL.md` + `_meta.json` + `README.md`。
- 每个技能目录都包含：`SKILL.md`（frontmatter `name`/`description` + 正文）、`_meta.json`（清单元数据）、`references/`（按需加载的细则）。
- 技能包里的内容是可分发的方法与模板；**运行时数据**（个人沉淀库、项目设计资产）不写进仓库，落点见 [`stone/skills/stone-expert-designer/references/asset-storage.md`](stone/skills/stone-expert-designer/references/asset-storage.md)。

## 安装与维护

- **导入整套（stone）**：对 Agent 说「导入/安装 stone 的 main 技能」即可——`stone-main-push-push/SKILL.md` 第〇节写了包架构与兄弟位置（其他 4 个技能在 `../stone-*` 同级目录），Agent 会把 5 个 `stone-*` 技能目录一并链接/复制到目标技能库（`~/.claude/skills/`、`~/.agents/skills/` 等），平铺同级：`<技能库>/<技能名>/SKILL.md`。只装 `stone/skills/*` 下的技能目录，不要链接整个包目录。
- **`nima-dev-plus/`**：整个技能目录安装（`SKILL.md` + `_meta.json` + `references/`）。
- 修改技能前先读对应 `README.md` 与 `docs/`；改内容前确认不是运行时数据。
- 不自动提交 Git，除非 owner 明确要求。
