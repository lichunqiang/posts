# 术语表（Terms）

本文件沉淀翻译过程中出现的专有名词与技术术语，用于保持跨文章的一致性。新增术语请按来源或主题分组追加。

## agentskills.io / 技能创作

| English | 中文 | 备注 |
| --- | --- | --- |
| skill | 技能 | Agent Skills 语境下的可复用能力包 |
| skill creator | 技能创作者 | |
| SKILL.md | SKILL.md | 文件名，保持原文 |
| progressive disclosure | 渐进式披露 | 按需加载上下文的技能组织方式 |
| context window | 上下文窗口 | |
| gotcha | 坑点 | 环境特定、违反直觉的易错点 |
| checklist | 检查清单 | |
| validation loop | 验证循环 | |
| plan-validate-execute | 计划-验证-执行 | |
| execution trace | 执行轨迹 | |
| false positive | 误报 | |
| edge case | 边界情况 | |
| runbook | 运行手册 | |
| source of truth | 权威数据源 | |
| escape hatch | 备用方案 | |
| template | 模板 | |
| agent | 智能体 | 首次出现时标注英文 agent |
| LLM | 大语言模型（LLM） | |
| PII | PII（个人身份信息） | |
| schema | schema | 技术语境保留原文，必要时可译“模式” |
| workflow | 工作流 | |
| soft delete | 软删除 | |
| parameterized query | 参数化查询 | |
| race condition | 竞态条件 | |
| validation gate | 验证关口 | |
| trigger | 触发 | 技能描述在相关提示下生效 |
| trigger rate | 触发率 | 评估集中命中应当触发查询的比例 |
| should-trigger | 应当触发 | 评估集里应命中的查询标签 |
| should-not-trigger | 不应触发 | 评估集里不应命中的查询标签 |
| near-miss query | 近似反例 | 与技能主题相近但实际无关的查询 |
| eval query | 评估查询 | 用于评估触发或输出质量的查询 |
| test case | 测试用例 | |
| expected output | 预期输出 | |
| assertion | 断言 | 对输出内容的可编程校验 |
| grading | 评分 | 评审者对技能输出的打分 |
| pass rate | 通过率 | |
| stddev | 标准差 | 多次运行通过率的波动 |
| baseline | 基线 | 改动前用于对比的基准 |
| overfitting | 过拟合 | 只贴合测试样例、无法泛化 |
| train set | 训练集 | 用于修改描述的样例集 |
| validation set | 验证集 | 用于确认改动泛化的样例集 |
| iteration | 迭代 | 修改—评估—再修改的循环 |
| workspace | 工作区 | 技能产出文件所在目录 |
| subagent | 子智能体 | |
| blind comparison | 盲评对比 | 评审时隐去来源与顺序 |
| execution transcript | 执行记录 | 智能体运行的完整命令与输出 |
| one-off command | 一次性命令 | 直接写进 SKILL.md 的单条命令 |
| self-contained script | 自包含脚本 | 内联声明依赖、一条命令即可运行 |
| inline dependency declaration | 内联依赖声明 | PEP 723、`npm:` 说明符等机制 |
| lockfile | 锁文件 | |
| idempotency | 幂等性 | 重复执行不产生额外副作用 |
| dry-run | 试运行 | 只预览不实际执行 |
| exit code | 退出码 | |
| stdout / stderr | 保留原文 | 必要时译“标准输出/标准错误” |
| interactive prompt | 交互式提示 | 非交互环境中必须避免 |
| agentic use | 面向智能体的使用 | 脚本为智能体运行而设计 |

## claude.dev / AI 辅助代码评审

| English | 中文 | 备注 |
| --- | --- | --- |
| PR (pull request) | PR（拉取请求） | 正文统一用 PR |
| code review | 代码评审 | 产品名 Code Review 保持原文 |
| Claude Approvals / Code Review / PR Steward | 保留原文 | 产品名，不译 |
| landing / land | 合入 | 变更进入主干、准备发布的动作 |
| merge | 合并 | GitHub 的合并操作 |
| revert | 回滚 | |
| fix-forward | 前向修复 | 用新提交修复已引入的回归，而非回滚 |
| regression | 回归 | |
| stamp (a change) | 盖章放行 | 未经实质评审即批准，Slack 上的 stamp 频道 |
| approval policy | 批准策略 | |
| human in the loop | 人工参与 | 参与评审/批准的人 |
| one human or fewer | 至多一人参与 | 指标口径：人类作者 + 批准最终提交者 |
| classifier | 分类器 | 判定风险与影响范围的模型 |
| invariant | 不变量 | 系统必须始终成立的约束 |
| break glass | 紧急放行 | 故障响应期临时放宽合入规则 |
| canary release | 金丝雀发布 | |
| promote a canary | 提升为稳定版 | 金丝雀未能提升即视为一次失败信号 |
| eval / eval set | 评估 / 评估集 | |
| median | 中位数 | |
| p95 | 第 95 百分位 | |
| nits | 细枝末节 | 评审中的琐碎意见 |
| DevEx | 开发者体验（DevEx） | |
| main | main 分支 | 默认主干分支 |
| availability | 可用性 | |
| incident | 事故 | 影响用户的事件 |
| draft PR | 草稿（draft PR） | Code Review 默认跳过 |
| scope (of a change) | 影响范围 / 改动范围 | 语境区分风险范围与改动范围 |
| merge queue | 合并队列 | 合入前的排队与批量校验 |
| feature flag | 功能开关 | |
| staged / gradual release | 分阶段发布 / 逐步发布 | 先内部小范围，再逐步放量 |
| blast radius | 爆炸半径 | 一次改动出问题时可影响的范围 |
| circuit breaker | 熔断机制 | |
| on-call rotation | on-call 轮值 | |
| inline comment | 行内评论 | |
| blocking comment | 阻断性评论 | 必须解决才能合入 |
| thread | 讨论串 | PR 上的一条对话 |
| rounds-to-pass | 通过所需轮次 | |
| recall | 召回率 | 漏报多少个真实问题 |
| code owner | 代码所有者 | |
| root cause | 根因 | |
| auto-updater | 自动更新程序 | |
| artifact | 工件 | 演示/可视化产物 |
| explainer | 讲解 | 请 Claude 写的一份代码说明 |
| security review | 安全评审 | |
| human review / human approval | 人工评审 / 人工批准 | |
| risk-scaling | 按风险缩放 | 评审强度随风险变化 |
| revert rate | 回滚率 | |
| answer key | 答案要点 | 评估样例的标准答案 |
| control (in eval) | 对照组 | 已验证无问题的样例 |
| over-flagging | 过度标记 | 把无问题误判为问题 |
| tuning set | 调参集 | 与固定测试集分开 |
| UI flow | 用户流程 | 端到端测试覆盖的路径 |
| monorepo | monorepo | 保留原文 |
## claude.dev / 智能体自动化

| English | 中文 | 备注 |
| --- | --- | --- |
| agent automation | 智能体自动化 | 按计划在后台运行的智能体任务 |
| Claude Managed Agents | 保留原文 | 产品名；首次出现可加注“托管智能体” |
| agent | 智能体 | 与既有条目一致 |
| source (of an automation) | 数据源 | 智能体读取的位置 |
| destination | 输出目标 | 智能体唯一可写入的地方 |
| vault | 保险库（vault） | 存放凭证，值不进入沙箱 |
| memory store | 记忆存储 | 挂载到 /mnt/memory/ 的文件夹 |
| bookmark | 书签 | 每个数据源的读取位置，非固定时间窗口 |
| ledger | 台账 | 记录已汇报条目，避免简报重复 |
| brief | 简报 | daily brief 每日简报 |
| run | 运行 | 一次运行 = 一次会话 |
| run steps | 运行步骤 | agent.md 中编号的执行步骤 |
| run record | 运行记录 | runs/<date>.md |
| deployment | 部署 | 持有时间表、保险库、记忆、预算 |
| scheduled deployment | 定时部署 | |
| session | 会话 | 每次触发启动一个新会话 |
| sandbox | 沙箱 | 智能体代码运行的环境 |
| allowlist | 允许列表 | 环境可访问的主机清单 |
| spending cap | 支出上限 | 单次运行的 budget 上限 |
| budget | 预算 | deployment.md 中的 budget 字段 |
| guardrails | 护栏 | 限制能力与花费的边界 |
| toolset | 工具集 | |
| frontmatter | frontmatter | 保留原文 |
| message ts | 消息 ts | Slack 返回的时间戳，用作消息 ID |
| seed (a store) | 写入初始内容 | 如 scripts/seed-preferences.sh |
| MCP server | MCP 服务器 | 保留 MCP |

## claude.dev / 验证与测试

| English | 中文 | 备注 |
| --- | --- | --- |
| verification / verification loop | 验证 / 验证循环 | 智能体用证据证明自己工作的闭环 |
| verifier | 验证器 | 执行验证的人或系统 |
| oracle | 判定基准 | 判断结果对不对的参照 |
| unit test | 单元测试 | |
| end-to-end test | 端到端测试 | |
| flaky test | 不稳定测试 | 时过时不过，会诱导重跑而非修复 |
| property test | 属性测试 | |
| differential test | 差分测试 | |
| round-trip encoding | 往返编码 | |
| idempotency | 幂等性 | |
| equivalence | 等价性 | 重写后与朴素实现结果一致 |
| grader | 评分器 | 独立按标准打分的模型 |
| rubric | 评分标准 | |
| eval / eval set | 评估 / 评估集 | |
| feature map | 功能地图 | 从用户视角列出功能与路径 |
| step trace | 步骤轨迹 | 端到端测试的逐步记录 |
| reliability checklist | 可靠性检查清单 | 每项配触发条件与检查 |
| trigger | 触发条件 | 从 diff 判断是否要跑某项检查 |
| smoke test harness | 冒烟测试工具 | 常固化成 verify 技能 |
| API harness | API 测试工具 | |
| commit gate | 提交关口 | 提交前强制验证的机制 |
| observe mode / enforce mode | 观察模式 / 强制模式 | off、observe、enforce 保留原文 |
| commit / commit message | 提交 / 提交信息 | 不用“提交记录”指单次 commit |
| diff | diff | 保留原文 |
