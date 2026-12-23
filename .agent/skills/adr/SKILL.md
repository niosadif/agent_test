---
name: adr
description: 当出现架构、依赖、接口或数据模型等不可逆取舍时，在 docs/adr 新增一份 ADR。
whenToUse: 用户要求换框架/数据库/接口风格，或改动 docs/api、docs/architecture.md、src/core 时。
---

# 写 ADR

1. 先读 docs/adr/README.md 和最近 3 篇 ADR，避免重复。
2. 新建 docs/adr/NNNN- 短横线标题.md，NNNN = 现有最大编号 + 1。
3. 按 0000-template.md 填写五段式。
4. 若推翻旧决策，把旧 ADR 状态改为 `Superseded by ADR-NNNN`。
5. 在 PR 描述里引用 ADR 编号。
