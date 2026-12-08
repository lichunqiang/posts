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