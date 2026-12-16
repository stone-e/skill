# stone-business-map（业务领域索引）

只放指针的薄表：业务域/触发词 → 项目路径 → 适用范围 → 最后核对日期。不放规范内容副本（内容在项目文件里维护）。

## 已登记业务域

| 业务域 | 指针 |
|---|---|
| qy-oa-ui | 规范 `docs/ui-spec/README.md`（01–06 分册）；需求 `docs/prd/oa-policy-center/`；过程证据 `artifacts/` |
| qy-email | `web-ui-2.0/DESIGN-2.0-规范与要领.md`、`VERIFICATION-LOG.md`（个人库 P-01 偏好只在此生效） |
| ms-moss | `docs/brand/README.md` + 项目 `tokens.css`（个人库 P-02 偏好只在此生效） |
| ms-portal-web | `src/views/welcome/start/` + `components/配色指南.md`、`色彩体系设计规格.md`、`色彩管理方案.md` |

## 通用指针（所有项目）

- 项目设计资产：`<project>/docs/design/`（context.md / decisions.md / preferences.md / reviews/），按需创建，不预建空骨架。
- 个人设计经验库：`~/.stone/designer/library/`（本机，跨项目判断，不进仓库）。
- 项目 UI 皮肤规范：`<project>/docs/ui-spec/`（有则读；无规范时按 `review-design.md` §5.3 建最小规范）。

## 使用约定

- 任务落在已有业务域且可能需要项目规范/设计上下文时才读；新项目/无规范任务不读。
- 先命中业务域 → 按指针读项目文件；不预读、不复制内容进 map 或技能。
- 项目事实与个人库判据冲突：以项目当前事实为准，并记录「条目 X 在此失效」。
- 新项目首次走流程且无稳定指针：不硬登记；等有稳定规范或 `docs/design/` 文件后再加行。
- 路径失效时报告并清理（见 `stone-main-push-push/references/growth.md`）。
