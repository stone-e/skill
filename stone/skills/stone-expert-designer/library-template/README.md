# library-template

首次使用时的空库骨架模板。安装时复制到 `~/.stone/designer/library/`（已有库不覆盖）。

```
library/
  index.md
  rules/          # R-xx
  heuristics/     # H-xx
  cases/          # C-xx
  inspirations/   # I-xx
  anti-patterns/  # A-xx
  preferences/    # P-xx
  proposals/      # M-xx
```

- 条目模板与索引规范：`../references/library-structure.md`
- 晋升/退役/审计规则：`../references/growth-rules.md`
- 工作流（设计前六问 → 并行 journal → 查库对照 → 整理入库）：`../references/thinking-knowledge.md`
- 旧库迁移：若 `~/.agents/skills/stone-designer-thinking-knowledge/library/` 存在，首次使用时一次性复制到 `~/.stone/designer/library/`（不覆盖已有文件）。
- 落点与读写时机：`../references/asset-storage.md`
