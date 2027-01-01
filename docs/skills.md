# Agent Skills：团队共享能力目录

**简体中文** | [English](skills.en.md)

Agent Skills 将重复的专业工作步骤、资料和可选资源整理为可复用的能力单元。[开放格式规范](https://agentskills.io/specification)使用包含 `name`、`description` 元数据的 `SKILL.md`；可选资源包括脚本、参考资料和资产。按需加载：先根据简短描述匹配任务，再读取相关指令，只有需要时才读取资源。不预加载整个目录，各客户端支持情况需实际核验。

## 能力、规则与授权

任务目标及用户授权确定范围；项目约定（如 AGENTS.md）规定共享工作规则；Skill 提供某类任务的执行方法；工具权限约束能否执行具体操作。它们不能互相替代，Skill 的声明（包括实验性的 `allowed-tools` 字段）也不会授予额外权限。选择已存在且经过审核的能力；简单、明确、可逆的小任务使用轻量方法即可，不强制复杂工具。

每位贡献者先只读盘点当前环境的可用技能、具体版本、依赖和权限。可跨平台复用方法，但不要假设所有客户端具备相同工具。缺少能力时不自动安装或执行；用等效的人工步骤或已获批准工具达到同一门槛。无法达到则记 BLOCKED、具体限制与备选，不能虚报使用或验收结果。

## 共享选择矩阵（Project-level Skill catalog）

此目录描述团队希望复用的能力，而非任何贡献者的本机安装清单。**门槛是必需的，特定 Skill/工具是可选参考。** 外部参考的固定版本/完整 SHA、实际可用性均需按环境核验；目前为参考／待验证，不意味着已安装或安全批准。

| 情景/触发 | 必需的工作结果 | 候选能力与公开参考（待核验版本） | 不适用或降级 |
| --- | --- | --- | --- |
| 需求含糊、关键选择冲突 | 分清边界、关键约束、验收规格 | 需求澄清：[Matt Skills / Grill Me](https://github.com/mattpocock/skills)，项目规格模板 | 明确简单任务不做冗长访谈；短规格即可 |
| 技术设计、拆分、依赖 | 计划、独立任务票据、负责人及测试 | [Spec Kit](https://github.com/github/spec-kit)；[Superpowers](https://github.com/obra/superpowers) 规划方法 | 小改不编写大型计划 |
| 实现明确行为 | 必要时先写失败测试、最小实现及回归（TDD） | Superpowers TDD；项目现有测试工具 | 非代码/探索任务使用适当验证，不机械写代码测试 |
| 故障或异常 | 最小复现、根因证据、修复和复测 | Superpowers systematic debugging；Spec Kit bug fixing | 低风险已知原因可直接核验 |
| UI 设计与检查 | [体验标准](ui-review.md)、真实多屏浏览器/适用设备检查 | [Playwright Test Agents](https://playwright.dev/docs/test-agents)；设计清单 | 非 UI 不需要浏览器；无设备须披露限制 |
| 代码或内容审查 | 独立 [QA 门槛](quality-gate.md)、测试证据、关键失败退回 | Superpowers review；项目测试与人工审核 | 按产物类型调整测试，独立 QA 不由作者代替 |
| 阶段切换或并行交接 | [最小交接](../templates/handoff.md)：版本、决定、证据、下一步 | Matt Skills handoff；人工交接模板 | 简单任务直接记录结果，不重放整段历史 |
| 发布与收尾 | 实际入口回读；[Git 分支生命周期](branch-lifecycle.md)、SHA、清理或保留记录 | Superpowers finishing-a-development-branch；人工清单 | 不自动删除分支；非 Git 标 N/A |

## 登记表、外部审查及版本维护

每条能力登记至少包括：名称、类别、来源 URL、许可证、固定版本/完整 SHA（未知填待核验）、维护人、适用触发与排除条件、输入输出、平台/依赖、权限及风险、测试证据、最后核验日期、状态（参考 / 待验证 / 已批准 / 阻塞 / 退役）。项目共享的是这份可公开能力表和期望结果，不应共享私密配置、凭证或实际个人安装记录。

外部 Skill 使用前检查真实来源、版本及许可证、SKILL.md 指令、引用文件、脚本、网络与写入行为、依赖及数据风险，隔离评估并取得适用授权。不得自动运行未知代码、扩大权限或把隐私资料发送给外部服务。参考一个公开项目不代表已认可其中所有代码或工作流。不要重复安装同功能技能；记录环境差异。

执行者在[任务票据](../templates/task-ticket.md)记录使用的技能和版本（或等价人工方法）、触发理由、输入输出、实际动作/结果、测试与 QA 证据、失败和降级。新增或更新能力使用正反例、边界及安全测试，独立审查后才批准；保存旧版本和回滚办法、维护人和复核条件。技能的价值看工作质量与可重复性，不看安装数量。

能力登记最小记录（每项独立维护）：

| Name / 类别 | 来源 / 许可证 / 固定版本或 SHA | Owner | 触发 / 排除 | 输入 / 输出 | 平台 / 依赖 / 权限 / 风险 | 测试 / 核验日期 / 状态 |
| --- | --- | --- | --- | --- | --- | --- |
| | | | | | | |

## 格式示例（原创，仅供说明）

```yaml
---
name: verify-task-output
description: Verify a completed task against explicit acceptance criteria; use before claiming delivery.
---
```

正文可描述输入（规格和候选版本）、步骤（真实入口与边界核验）、输出（证据、状态、限制）；脚本或资源如需加入，逐项审核权限与依赖；无法核验时停止并报告。本例只是文本，不是已安装技能。

## 原始公开参考

- [Agent Skills 开放格式](https://agentskills.io/specification) 与 [概览](https://agentskills.io/home)：可移植结构与按需读取。
- [GitHub Spec Kit](https://github.com/github/spec-kit)：规格、计划与实施、缺陷定位。
- [Superpowers](https://github.com/obra/superpowers)：测试、调试、计划、审查和分支收尾方法。
- [Matt Skills](https://github.com/mattpocock/skills)：需求澄清和交接。

它们是方法参考，并未复制或安装实现。
