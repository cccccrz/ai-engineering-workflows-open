# AI Engineering Workflows

**简体中文** | [English](README.en.md)

开放的 AI 工程协作方法、可复用模板与教学示例。目标是提高真实任务的完成质量与可重复性，而不是增加 Agent 数量、提示词长度或消耗额度。

当前状态：v0.5（2027-01-02）。欢迎以可验证、可审查的方式改进流程。示例均为通用说明，不包含个人数据、私有项目内容、账号凭证、受限资料或客户资料。外部项目仅作参考；未添加第三方代码、自动执行的 hooks 或依赖。

## 快速开始

1. 明确目标，并选合适的任务等级。
2. 查当前事实与必要上下文，不机械重放历史。
3. 按 [执行规范](docs/workflow.md) 选择最小的实现，使用[共享 Skill 目录](docs/skills.md)按任务挑选能力；具体技能可替换，质量门槛不可省略。
4. 按[规格驱动与收敛](docs/spec-driven-development.md)选择轻量/完整档；复用[任务规格](templates/task-spec.md)或[独立任务](templates/task-ticket.md)记录需求—任务—验收证据。
5. 执行[独立 QA 质量关卡](docs/quality-gate.md)，功能与体验分别验收；用[验收清单](templates/verification.md)记录真实结果，交接用[最小交接](templates/handoff.md)。
6. 多 AI 或多人参与时，按[协作与镜像流程](docs/collaboration-mirror.md)分工、同步和审查；使用[镜像交接记录](templates/mirror-handoff.md)。
7. Git 任务结束时按 [分支生命周期](docs/branch-lifecycle.md)记录清理或保留理由、负责人和复查条件；没有明确授权不可删除分支。
8. 对长期有效的方法做[复盘](templates/retro.md)，以证据决定是否更新规范。

## 内容

- [通用工程规范与上下文管理](docs/workflow.md)
- [规格驱动与收敛：轻量/完整档、需求追踪、发布与质量指标](docs/spec-driven-development.md)
- [设计和交互验收](docs/ui-review.md)
- [独立 QA 质量关卡](docs/quality-gate.md)
- [分级验证闭环（Lean / Fast / Robust）](docs/verification-loop.md)
- [多 AI / 多人协作与镜像流程](docs/collaboration-mirror.md)
- [Git 分支生命周期与安全收尾](docs/branch-lifecycle.md)
- [Agent Skills：共享能力目录与选择矩阵](docs/skills.md)
- [游戏设计流程 · 持续吸引力与自主选择](docs/game-design.md)
- [开源参考清单](docs/references.md)
- [任务规格模板](templates/task-spec.md)
- [独立任务模板](templates/task-ticket.md)
- [验收清单](templates/verification.md)
- [最小交接模板](templates/handoff.md)
- [镜像交接模板](templates/mirror-handoff.md)
- [复盘模板](templates/retro.md)
- [示例：小范围知识条目修正](cases/knowledge-point-pilot.md)
- [电子工程知识图谱：多人 / 多 AI 协作与独立 QA](cases/elettronica-atlas-collaboration.md)：真实公开站点逐步迭代，展示 canonical ID 任务边界、分工隔离、质量门槛、迁移与发布回读。

维护原则：每项有用的实践必须可验证、可测量、可回退。本仓库只保存通用工作方法和示例；任何从私有项目导入的材料均须独立审核，不携带私人历史。

## 贡献与使用

参阅 [贡献规范](CONTRIBUTING.md)。本仓库目前没有选定开源许可证；可公开访问不等于获得复制、修改或再分发的授权。许可证明确前，请勿假定额外权利。
