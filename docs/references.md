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
