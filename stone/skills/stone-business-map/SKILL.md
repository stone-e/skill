---
name: stone-business-map
description: Stone 业务领域索引：把业务域/项目触发词映射到项目事实指针（设计规范 docs/ui-spec、设计资产 docs/design/、术语与记忆），只放指针不放内容副本。任务落在已有业务域且可能需要项目规范或设计上下文时读取；新项目/无规范任务不读。
---

# Stone 业务领域索引

> 所属：Stone 技能包（5 个技能同级平铺：stone-main-push-push / stone-expert-map / stone-business-map / stone-expert-product / stone-expert-designer；包结构与导入见 `stone-main-push-push/SKILL.md` 第〇节）。
> 只放指针：业务域 → 触发词 → 项目路径 → 适用范围。不放规范内容副本（内容在项目文件里维护，指针随项目变）。
> 新增行须有真实项目、触发词、稳定指针路径（见 `stone-main-push-push/references/growth.md`）。路径失效时报告并清理。

## 一、业务域指针表

| 业务域 | 触发词 | 指针（项目路径） | 适用范围 | 最后核对 |
|---|---|---|---|---|
| qy-oa-ui | 制度中心、制度广场、OA、qy-oa-ui、审批/阅读/配置页 | 规范：`D:\Workspace\IdeaProjects\qy-oa-ui\docs\ui-spec\README.md`（01–06 分册）；需求：`docs\prd\oa-policy-center\`；过程证据：`artifacts\` | 页面内容业务区（Vue 3 + ant-design-vue 4 + Less + Vite 6，JeecgBoot 前端体系）；不动外壳框架 | 2026-12-16 |
| qy-email | qy-email、邮件、通讯录、web-ui-2.0、石墨灰 | 设计规范：`D:\Workspace\IdeaProjects\qy-email\web-ui-2.0\DESIGN-2.0-规范与要领.md`；验证台账：同目录 `VERIFICATION-LOG.md` | 仅 qy-email / Web UI 2.0 及其同族邮件、通讯录后台；个人库 P-01 偏好只在此生效 | 2026-12-16 |
| ms-moss | ms-moss、MOSS、苔绿、品牌资产 | 品牌资产：`D:\Workspace\IdeaProjects\ms-moss\docs\brand\README.md`；设计令牌：项目 `tokens.css`（源码） | 后台 + 品牌资产 + Windows 客户端；个人库 P-02 偏好只在此生效 | 2026-12-16 |
| ms-portal-web | ms-portal、起始页、门户、welcome | 起始页源码：`D:\Workspace\IdeaProjects\ms-portal-web\src\views\welcome\start\`；色彩文档：同目录 `components\配色指南.md`、`色彩体系设计规格.md`、`色彩管理方案.md` | 仅起始页/门户主题；不得套用到后台 | 2026-12-16 |

## 二、通用指针（所有项目）

| 内容 | 位置 | 说明 |
|---|---|---|
| 项目设计资产 | `<project>/docs/design/`（context.md / decisions.md / preferences.md / reviews/） | 按需创建，不预建空骨架；结构见 `stone-expert-designer/references/asset-storage.md` |
| 个人设计经验库 | `~/.stone/designer/library/`（本机） | 跨项目判断，不进仓库；旧库迁移与读写时机见 `stone-expert-designer/references/asset-storage.md` |
| 项目 UI 皮肤规范 | `<project>/docs/ui-spec/`（有则读） | 间距/字号/组件/AC 的既有落点；无规范时按 `review-design.md` §5.3 建最小规范 |

## 三、使用规则

1. 先查本表命中业务域 → 再按指针读项目文件；不预读、不复制内容进 map 或技能。
2. 同一业务域有多个指针时，先读 `docs/ui-spec/README.md` 或 `docs/design/context.md`（若有）再按需分册读。
3. 项目事实与个人库判据冲突：以项目当前事实为准，并记录「条目 X 在此失效」。
4. 新项目首次走 Stone 设计/评审流程且没有指针：不硬登记；等有稳定规范或 `docs/design/` 文件后再加行。
