# 外部资料与借鉴边界

各项目保持独立，以下是工作方法来源或候选工具，不代表安装、集成或推荐全部使用。使用前核对当前官方文档、许可证、兼容性与风险。

| 参考 | 可借鉴 | 避免 |
| --- | --- | --- |
| [Matt Skills](https://github.com/mattpocock/skills) / Grill Me | 重大决策分层提问、规格、任务切片、Retro | 简单任务也完整访谈 |
| [Karpathy Skills](https://github.com/multica-ai/andrej-karpathy-skills) | 先理解、简单、最小修改、验收 | 不必要重构 |
| [Superpowers](https://github.com/obra/superpowers) | 测试、独立审查、完成前验证 | 所有任务统一昂贵流程 |
| [Ponytail](https://github.com/SuperCodeAgents/ponytail-skill) | 复用，避免冗余复杂度 | 为少几行代码牺牲正确性 |
| [pstack](https://github.com/cursor/plugins/tree/main/pstack) | 理解架构、复现、量化、审查 | 假定跨工具兼容 |
| [ECC](https://github.com/affaan-m/ECC)、[Hermes](https://github.com/NousResearch/hermes-agent) | 提炼反复出现的问题及经验 | 执行未经检查的 hooks 或无限堆积记忆 |
| [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness) | 插件边界与可替换性 | 无必要迁移整个架构 |
| [Apple Design Skill](https://github.com/dickwu/apple-design-skill) | 信息层级、可读性、触控、组件一致性 | 模仿外观而忽略任务 |

官方阅读：[OpenAI Codex Prompting Guide](https://developers.openai.com/cookbook/examples/codex/prompting/readme)、[Shell + Skills + Compaction](https://developers.openai.com/blog/skills-shell-tips)、[Memory in ChatGPT](https://help.openai.com/en/articles/8590148-memory-in-chatgpt)、[Compaction](https://developers.openai.com/api/docs/guides/compaction)。

公开讨论参考：2026-12-30 Tibo [关于历史影响行为的回复](https://x.com/thsottiaux/status/2138187410047631381)（原帖访问受限，已借公开原文镜像及独立归档核对）；它不证明历史必然导致降质，也不要求关闭历史。2026-10-20 [关于缓存的发言](https://x.com/thsottiaux/status/2112712984644784534)不能等同于保存全部细节。

## 2027-01-02：多人、多 AI 协作与可验证交付

以下每项是可共享的研究入口，不表示已安装或实测整个外部项目。采用与否以项目实际风险、独立 QA 和效率证据决定。

| 项目 / Source | 值得学习 / Practice | 当前处理 / Status |
| --- | --- | --- |
| [GitHub Spec Kit](https://github.com/github/spec-kit) · [官方文档](https://github.github.com/spec-kit/) | 规格、澄清、任务拆分、需求到验收的追踪（specification, clarification, traceability） | 已借鉴轻量/完整档，保留独立测试；不是每步都需人工确认 |
| [AIRI](https://github.com/moeru-ai/airi) · [AGENTS.md](https://github.com/moeru-ai/airi/blob/main/AGENTS.md) · [贡献指南](https://github.com/moeru-ai/airi/blob/main/.github/CONTRIBUTING.md) | 模块化任务入口、项目共享 Skill、统一环境和 PR 检查（task routing, shared capabilities, checks） | 已借鉴任务路由和状态管理；不复制外部项目指令或代码 |
| [Noodle](https://github.com/poteto/noodle) · [运行文档](https://github.com/poteto/noodle/blob/main/docs/getting-started.md) | 主管负责计划、派单、独立工作区与交付回传（scheduler, scoped workers, evidence） | 待小规模隔离验证；不安装，不新增无限并行通道 |
| [Playwright](https://github.com/microsoft/playwright) | 可重放浏览器交互、失败证据、录屏或截图（reproducible browser tests） | 已采用实际浏览器检查；录屏按高风险或有明显视觉交付价值的场景启用，不强制每个纯文本 PR |
| [Bombadil](https://github.com/antithesishq/bombadil) | 基于性质的界面探索、意外操作序列与可复现失败（property-based UI testing） | 待隔离验证，先定义不变量、测试时限及停止条件 |
| [Reviewdog](https://github.com/reviewdog/reviewdog) | 将已有检查结果转成定位明确的 PR 反馈（inline review feedback） | 候选；先复用现有检查，不重复引入工具 |
| [pre-commit](https://github.com/pre-commit/pre-commit) | 将已确认的常见错误沉淀成快速检查（repeatable fast checks） | 候选；不得把未经审查的 hooks 自动执行 |
| [BMAD Method](https://github.com/bmad-code-org/BMAD-METHOD) | 多角色与阶段交接（role-based handoff） | 待研究；简单任务不引入重型流程 |
| [Langflow](https://github.com/langflow-ai/langflow) | 可视化编排模型、工具和数据（visual orchestration） | 待研究；与 Git 工程管理分开，不因热门而替换现有系统 |

### 学习与采纳准则 / Adoption criteria

1. 记录来源、目标、适用范围、必要权限、实际版本与失败边界，先在隔离小样本验证。
2. 将重复出现的缺陷转成可执行检查或简洁规范；每条新增检查须有真实故障或明确验收需求支持。
3. 主管协调而不重复执行作者已完成的工作；按风险选适当复验。固定领域分支的单一整合者、并行补丁与临时分支清理均须可追踪。
4. 关注可比样本的首次 QA 通过率、返工、PR 等待、实际发布时长、分支净增量和观察期返滚。外部分享的 PR 数及回滚率是待核实案例数据，不是自身 KPI，也不能以低回滚率推断缺陷率。

EN: Record the upstream source and evidence, pilot practices on bounded tasks, and adopt only demonstrably useful changes. A reported rollback rate is not a defect rate. No installation, access escalation or automated merge follows from adding a reference.
