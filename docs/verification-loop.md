# 验证闭环 / Verification loop — Lean · Fast · Robust

目标是提高真实反馈吞吐，而非减少必要的质量门槛。任务开始前以当前基线、范围、风险和预期行为制定独立验收标准；记录 exact base/candidate SHA、工具与证据。此规范适用于人和 AI，未安装某种 Skill 不是降低验收标准的理由。

| 层级 / Level | 触发 / When | 执行 / Evidence |
| --- | --- | --- |
| L0 快速前置检查 / Fast preflight | 每个局部修改、提交前 | 实际变更范围、语法、关键数据不变量、最小相关单元测试；只测试能明确影响的范围 |
| L1 独立范围验收 / Focused review | PR / 候选交付 | 未参与作者实施的审核者验证预定验收行为、输入边界、真实用户入口、权限和回归；必要时原版失败→修复后通过 |
| L2 集成与发布 / Integration and release | 合并、共享模块、跨域变更、发布 | 完整适用 G0–G4、整合依赖、重要异常及真实运行；核对精确部署 SHA、匿名入口、公开清单和回退。已合并不等于已上线 |

- **Lean:** 按用户可见行为和不变量选择测试；证明重复且无额外保护的检查才去重，不删除安全、真实运行、独立 QA 或关键回归测试。不要追求测试数量或覆盖率数字本身。
- **Fast:** 测量启动、执行及重试时间，优先增量 lint/测试、复用环境与缓存（不能复用不同候选的 PASS），明确受影响路径与依赖。记录冷/暖运行和中位数；不同覆盖层的耗时只可描述，不能冒充同质量加速比。
- **Robust:** 为关键数据规则、边界及异常建立属性/不变量测试；随机样本应有可复现 seed；高风险并发/状态机可在具备明确规格时评估模型检查或形式化验证。证明只对已建模规范成立，不代替现实验收。先用现有工具；引入依赖需审核许可、来源、风险和收益。
- **防止测试迎合:** 在实施前固定验收用例和预期，作者不得为使测试通过而放松阈值、删除失败用例或改变预期。若原规格或测试确有错误，在 PR 独立说明、复核新旧行为并获批准后变更。对于 Bug，先复现旧版本真实失败，修复后复测同一用例；若未捕获，查验证闭环漏洞并增加有意义的回归规则。
- **升级规则:** 无法确认影响范围、关键检查失败或被阻塞、生产权限/安全/数据迁移、共享组件、架构及发布一律升级到适用完整门禁。不能只报告 L0 PASS 就合并或上线。保留回滚及既有分支生命周期。

English summary: Route a task by risk and observed dependencies, not by an arbitrary test-count target. L0 is a fast affected-scope preflight; L1 is independent behavioral and regression verification for the exact candidate; L2 is integrated and real release verification. Fix a missed bug by making an independently reproducible regression fail on the old version and pass on the fix, not by weakening the test. Deduplicate only demonstrably redundant checks; measure time and escaped defects before adoption. Keep critical QA, permissions, privacy, rollback, and release gates intact. No new dependency or access expansion is implied.

参考思路 / Design reference: [Ben Holmes, It's time to fix your agent's verification loop (原帖镜像 / archived original)](https://www.xitter.cf/BHolmesDev/article/2138010573598032078)。本规范为独立编写的实践方案，应用应通过真实试点和独立审核，而非照搬。
