# AGENTS.md

## 项目

#### 项目目标

实现一个类似 Trello 的轻量级看板应用，支持多列拖拽管理任务，数据通过 Mock API 模拟后端交互。

## 常用命令

- 安装：`pnpm install`
- 测试：`pnpm test`
- Lint：`pnpm lint`
- 构建：`pnpm build`

## 硬性规则

- 改动 `docs/api/openapi.yaml`、`docs/architecture.md` 或 `src/core/` 前，必须先有 ADR。
- 已采纳的 ADR 不可悄悄推翻，只能新建 ADR 并把旧的标为 Superseded。
- 每个 PR 只做一件事，描述里必须写：为什么 / 改了什么 / 怎么验证。
- 不提交密钥、`.env`、生成产物。
- 子目录若有自己的 AGENTS.md，以更具体的为准。
- **强制至少 3 篇 ADR**:
	- **ADR-0001 拖拽方案**
	- **ADR-0002 状态与更新策略**
	- **ADR-0003 Mock API 方案**
	- **ADR-0004 数据模型与移动接口语义**

## 导航

- 决策记录：`docs/adr/README.md`
- 架构与契约：`docs/architecture.md`、`docs/api/openapi.yaml`
- 任务台账：`tasks/ledger.md`
- 流程技能：`.agents/skills/`
