# 规格驱动与收敛 / Spec-driven delivery and convergence

目标：把真实需求、实施与验收连接起来，不为 Markdown 数量、Agent 数量或速度本身增加流程。任务进入实施前先查当前事实与必要上下文。已有 [工程规范](workflow.md)、[质量关卡](quality-gate.md)、[验证闭环](verification-loop.md)、[协作和镜像](collaboration-mirror.md) 及 [分支生命周期](branch-lifecycle.md) 继续生效；本文只补齐可追溯性、收敛和发布实践，不替代其中任何一项。

## 选择轻量或完整档 / Choose a route

| 档位 | 条件 | 必要记录 | 完成判断 |
| --- | --- | --- | --- |
| 轻量 / Lite | 明确、局部、低风险、可逆；没有共享接口、安全、权限或迁移变化 | 一张 Issue/任务票据：目标、范围/保护项、验收行为/ID、精确基线、最小计划、结果和未测项；复用既有记录 | 实测用户入口及适用 G0–G4；缺少依据不标通过 |
| 完整 / Full | 新功能、跨模块、多作者、共享协议、复杂数据/架构/发布或高风险 | 在现有规格中分段记录需求与验收 ID、设计/决策、独立任务与依赖、验收追踪矩阵及收敛；长期功能另用下面的索引 | 独立范围验证、集成完整适用门禁、实际发布回读及收尾 |

复杂度不清、影响范围扩大、重大歧义/阻塞时升级。低风险可逆选择按已知偏好由负责人作有据决定，不重复向用户索取已给出的批准；重要范围、不可逆、费用、隐私或权限变化仍按既有授权规则处理。Bug 或可行性评估可以独立进入轻量/完整路径，先复现问题或记录证据，再决定修复、澄清、试点或停止；评估通过不等于获得实施/发布权限。

## 执行和收敛 / Execution and convergence

1. **Specify（G0）**：先写用户可观察的行为而非实现方案。分配稳定需求 ID（如 REQ-01）、至少一项可测验收 ID（AC-01），写保护项和非目标；给需求来源、优先级、边界/异常。关键不确定点登记为「已知/假设/待决定/已解决」，仅关键未知阻塞相关工作。对可逆假设说明证据、风险与回退；关键决定记录来源，以当前有效决定为准。
2. **Plan**：读取基线和现有模块，辨明可复用实现，列出接口/数据契约、依赖、选型和回退。只有会影响接口、长期维护或质量的决定才单列 `decision-id | alternatives | rationale/evidence | consequence | owner | revision`；简单变更可在票据一行写清。需求决定与技术设计分开，不把未验证假设写成永久规范。
3. **Tasks**：为每个可独立交付切片给 task ID，关联具体 REQ/AC、允许路径、依赖、唯一写入 owner 和独立 QA；同一共享文件由整合者写入。每个未完成任务有下一步和解除阻塞条件，遵守现有分支/PR状态及收尾规则。不能靠复制完整历史恢复任务。
4. **Implement**：按现有 L0/L1/L2 路由。复用项目结构和可用检查，先复现 Bug，再用相同断言复测。反复出现的错误优先用更清楚的 API、架构边界、静态规则或运行不变量预防；只有解释不能由代码/测试表达的契约和取舍才写文档。规则、Skill 和测试的变更同样需可审查；不因让测试变绿而改预期。不自动安装外部工具、CLI、扩展、hooks 或依赖。
5. **Converge**：在准确 candidate SHA 比较实际实现、需求、设计与测试。所有必要 REQ 均有 AC；所有重要 AC 均有真实证据及 PASS/FAIL/BLOCKED/N/A（理由）；所有改动可回到授权票据或明确批准的变更；旧保护项、回归和权限范围未改变。缺失覆盖、冲突或关键 FAIL/BLOCKED 保持候选，不合并/不发布，不靠调整规格追认实现。规格真正变化时记录 revision：旧/新、原因、影响的 REQ/AC/路径/测试、批准依据；仅关闭被替代或失效的验收项并注明原因。基线/候选变化后复验受影响项；完整适用 G0–G4 仍必须通过。合并与正式上线状态分开记录。

### 可复制的功能索引（仅长期/多切片项目） / Feature map

不要另造一套双向同步的账本。以当前任务系统的一条 Issue、现有 backlog 或索引 Markdown 为权威；索引只存链接/状态/责任/证据，不复制需求和测试正文。只在有持续价值时启用此表：

| Feature / ticket | REQ / AC revision | Current state | Owner / dependency | Exact candidate or release | QA evidence / next trigger |
| --- | --- | --- | --- | --- | --- |
| F-01 / link | REQ-01 / AC-01 @v1 | candidate | role / dependency | SHA | evidence link; independent review pending |

状态沿用项目已存在的词汇（待做、进行中、候选/待验证、已审、已合并、已发布、阻塞、被替换），不另设平行标签。发布中→已发布只依据实际部署和入口核验；BLOCKED 有解除条件及责任人；已审和已合并不等于已发布。每次状态变化同步权威索引和 PR/交接的引用。失效项注明替代依据，而非删除证据。

### 验收追踪（完整档在现有 verification 模板中记录）

| Requirement/revision | Acceptance ID + expected behavior | Task / changed path | Actual result & exact SHA / evidence | Disposition + owner |
| --- | --- | --- | --- | --- |
| REQ-01 @v1 | AC-01: input A yields B | T-01 / path | actual, environment, evidence link | PASS/FAIL/BLOCKED/N/A + reason |

轻量档只需在票据记录一行这样的关联。检查 ID 唯一、引用存在、无缺失必要验收/无孤立任务、验收与变更范围一致、证据对应确切版本及状态；可用现有脚本自动检查确定性字段，语义/数学/真实体验仍需独立核验。不要把模板填完当作测试通过，也不宣称已安装检查器或自动 CI。

## 发布和回退实践 / Release practice

对适用的静态站点，可以试点单一发布负责人、固定发布分支与不可变的完整提交归档。先在当前已验证树上同树迁移并核验 source、实际部署、公开清单和匿名入口，保留原发布源、历史链接与回退引用；之后只普通 fast-forward 到独立审核通过的精确后代 SHA。没有实际触发部署或不是后代时停止核查，不改权限、不强推、不自动部署未经审核 main。发布失效可用受审还原提交保留历史，或经授权切回明确已验旧源，再做回读。GitHub Pages 的 Actions 内置 GITHUB_TOKEN 推送不触发分支式构建，不能因其他认证方式推送成功而预先宣称上线；以实际 workflow/manifest/入口核查为准。不同平台按实际机制选方案，不强制使用 GitHub、Pages、分支或任何一种 CLI。参照 [GitHub Pages 官方发布源说明](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)。

例（公开项目，2027-01-02）：Elettronica Atlas R33 初次 Pages 配置操作未生效时，上一已验证 R32 仍在线；这是发布摩擦，不是已发布回滚。随后 R33 真实上线；固定 publish 先在 R33 同一准确树试验并回验，再以正常 FF 部署独立审核的 R34，实际工作流及线上清单/入口验证通过，历史 R33/R32 快照保留。R34 两个章节首次交叉审查中，一个章初审通过，另一个章初审发现四个问题、修复后通过，整合候选最终通过；这是一次章级初审失败、四项预发布问题，不是四次失败批次，也不是线上缺陷。证据参考公开 [固定 publish 同树工作流](https://github.com/cccccrz/elettronica-open-atlas/actions/runs/53268665734)、[R34 正式部署工作流](https://github.com/cccccrz/elettronica-open-atlas/actions/runs/53268986728)、[Atlas PR #30](https://github.com/cccccrz/elettronica-open-atlas/pull/30) 与 [R34 commit](https://github.com/cccccrz/elettronica-open-atlas/commit/ea4a05cfad07c746c9160209a867795a0242b2e4)。此案例仅说明试点可行，不证明未来更新必触发或质量恒定。

## 低成本指标 / Quality signals

在现有 [复盘](../templates/retro.md) 按后续五个可比较批次记录，而非每次对话造报表。每项有口径、分母、窗口和可追溯证据；不混合章级与 PR 级、不把自报 PASS 或高输出量当成质量。

- 首次独立审查通过率：首次提交独立审查直接通过的同一类型单元 / 有首次审查明确 PASS 或需修正结论的同类单元（章与 PR 分开）；阻塞/未审单列；改后通过不追改首次结果。
- 预发布返工：按内容正确性、体验/图表、范围/回归、工程/部署、资料/权限分类；区分问题个数和需要返工的单元数，记可复现证据。
- 合格发布推进耗时：精确已审候选交给发布者 → 实际线上 G4 完成；记环境/等待与失败尝试/阻塞；未完成单列，不填 0，不同覆盖层耗时不比较速度倍数。候选就绪、首次审查、最终通过、正式回验的时间只有可核记录才计算。
- 发布后 7 天重大纠错率：因已上线变更实质性影响主要用户功能、关键内容正确性、数据或安全而发生修复的发布批数 / 观察满 7 天且状态可核验的发布批数；一批只计一次，普通错字/计划更新不计。回滚率单独计算：其中需要撤回或恢复已验证版本的批数 / 符合观察条件的发布批数。记录事件、归因和影响版本；未到窗口/无可用反馈列为未知或待观察，不能推断零线上缺陷。每批可加一行，五批汇总仍优先看质量门禁和真实用户价值。

## English summary

Select Lite for a clear, reversible, localized task; keep one ticket with its objective, explicit scope, exact baseline, requirement/acceptance IDs, evidence and stopping condition. Use Full for complex or high-risk work: specify observable requirements, record consequential design decisions and data/interface boundaries, assign disjoint tasks, implement with existing layered independent QA, and converge requirements, implementation, tests and exact release evidence. Reuse the current backlog/PR and only add a feature index when useful. Treat changes to specifications or assertions as reviewable revisions. A merged candidate is not a verified release; a stable publishing branch may be piloted on an identical verified tree and then advanced by a sole publisher only to an approved descendant, retaining immutable commit archives and rollback references. Measure first-review pass rate by a consistent unit, pre-release rework, verified release lead time, and major fixes/rollbacks separately over a defined seven-day window; record blocked and unknown separately. Never weaken permissions, privacy, independent review or release gates, and never automatically install external tools or hooks.

设计参考（仅借鉴概念，本文原创）：[GitHub Spec Kit 官方说明](https://github.github.com/spec-kit/)（规格、计划、任务、实施、收敛；问题诊断与评估可独立进入）；[Lauren Tan, AI Engineer 原讲](https://ai.engineer/talks/O_zcc6Xl12g-all-code-is-slop-except-mine)（用现有代码结构和可执行检查看住反复出现的问题，而非只积累说明）。本文不是安装、启用自动 hooks 或修改权限的声明。
