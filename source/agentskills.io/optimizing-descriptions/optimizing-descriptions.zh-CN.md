---
sourceTitle: "Optimizing skill descriptions"
sourceUrl: "https://agentskills.io/skill-creation/optimizing-descriptions"
sourceSite: "agentskills.io"
translatedAt: "2026-12-08"
language: "zh-CN"
---

# 优化技能描述

> 如何改进技能的 description，使其在相关提示下可靠触发。

技能只有被激活后才能发挥作用。`SKILL.md` frontmatter 中的 `description` 字段，是智能体判断是否为某个任务加载技能的首要机制。描述过于含糊，技能该触发时就不会触发；描述过宽，不该触发时也会触发。

本指南介绍如何系统地测试和改进技能的 description，以提升触发准确率。

## 技能触发机制如何运作

智能体使用[渐进式披露](https://agentskills.io/specification.md#progressive-disclosure)管理上下文。启动时，它们只加载每个可用技能的 `name` 和 `description`——刚好足够判断某个技能何时可能相关。当用户的任务与某个描述匹配时，智能体就把完整的 `SKILL.md` 读入上下文并遵循其中的指令。

这意味着触发完全依赖 description。如果描述没有说明技能在何时有用，智能体就不会想到去用它。

一个重要细节：智能体通常只对超出其自身能力、需要额外知识或能力的任务才查阅技能。像“读一下这个 PDF”这样简单的单步请求，即使描述完全匹配，也可能不会触发 PDF 技能，因为智能体用基本工具就能处理。需要专门知识的任务——陌生的 API、领域特定的工作流、不常见的格式——才是写得好的描述能起决定作用的地方。

## 编写有效的描述

测试之前，先了解什么样的描述算好会有帮助。几条原则：

* **使用祈使句式。** 把描述写成给智能体的指令：写“Use this skill when…”，而不是“This skill does…”。智能体是在决定是否行动，所以直接告诉它何时行动。
* **聚焦用户意图，而非实现。** 描述用户想要达成的目标，而不是技能内部的运作机制。智能体匹配的是用户提出的请求。
* **宁可偏主动一点。** 明确列出技能适用的场景，包括用户没有直接点明领域的场景：“即使用户没有明确提到‘CSV’或‘分析’”。
* **保持简洁。** 几句话到一小段通常最合适——足够覆盖技能范围，又不会在同时存在多个技能时撑大智能体的上下文。[规范](https://agentskills.io/specification.md#description-field)规定了 1024 个字符的硬性上限。

## 设计触发评估查询

要测试触发，需要一组评估查询——带标注的真实用户提示，标明它们应当或不应触发你的技能。

```json eval_queries.json
[
  { "query": "I've got a spreadsheet in ~/data/q4_results.xlsx with revenue in col C and expenses in col D — can you add a profit margin column and highlight anything under 10%?", "should_trigger": true },
  { "query": "whats the quickest way to convert this json file to yaml", "should_trigger": false }
]
```

目标大约 20 条查询：8–10 条应当触发，8–10 条不应触发。

### 应当触发的查询

这类查询检验描述是否覆盖了技能的范围。从多个维度变化：

* **措辞**：有正式的，有随意的，也有带拼写错误或缩写的。
* **明确程度**：有些直接点名技能领域（“分析这个 CSV”），有些只描述需求而不点名（“我老板想要根据这个数据文件做张图表”）。
* **细节多少**：把简短的提示和带大量上下文的提示混在一起——“分析我的销售 CSV 并画个图”这种短句，与包含文件路径、列名和背景的长消息并列。
* **复杂程度**：变化步骤数和决策点。既有单步任务，也有多步工作流，以测试当技能所针对的任务被埋藏在更长链路中时，智能体是否仍能辨别出相关性。

最有用的应当触发查询，是那种“技能确实能帮上忙、但仅从查询本身看不出关联”的查询。描述措辞能起作用的正是这些场景——如果查询已经直接要求了技能所做的事，任何合理的描述都会触发。

### 不应触发的查询

最有价值的反例是**近似反例**——与你的技能共享关键词或概念、但实际需要别的东西的查询。这类查询检验描述是否精确，而不只是宽泛。

对 CSV 分析技能来说，较弱的反例是：

* `"Write a fibonacci function"`——明显无关，什么都测不出来。
* `"What's the weather today?"`——没有关键词重叠，太容易。

较强的反例：

* `"I need to update the formulas in my Excel budget spreadsheet"`——共享“spreadsheet”和“data”概念，但需要的是编辑 Excel，而不是分析 CSV。
* `"can you write a python script that reads a csv and uploads each row to our postgres database"`——涉及 CSV，但任务是数据库 ETL，不是分析。

### 贴近真实的技巧

真实用户提示包含通用测试查询所缺乏的上下文。可以加入：

* 文件路径（`~/Downloads/report_final_v2.xlsx`）
* 个人上下文（“我经理让我……”）
* 具体细节（列名、公司名、数据值）
* 口语化表达、缩写，以及偶尔的拼写错误

## 测试描述能否触发

基本做法：在装好技能的智能体上运行每条查询，观察智能体是否调用该技能。确保技能已注册且能被智能体发现——具体方式因客户端而异（例如技能目录、配置文件或 CLI 参数）。

多数智能体客户端提供某种可观测性——执行日志、工具调用历史或详细输出——让你能看到一次运行中查询了哪些技能。具体细节查客户端文档。如果智能体加载了你技能的 `SKILL.md`，就是触发了；如果智能体没有查询它就继续处理，就是没触发。

以下情况该查询“通过”：

* `should_trigger` 为 `true` 且技能被调用，或者
* `should_trigger` 为 `false` 且技能未被调用。

### 多次运行

模型行为是非确定性的——同一条查询可能这次触发技能，下次不触发。每条查询运行多次（3 次是合理的起点）并计算**触发率**：技能被调用的运行占比。

应当触发的查询，触发率高于阈值即通过（0.5 是合理的默认值）。不应触发的查询，触发率低于该阈值即通过。

20 条查询 × 3 次运行 = 60 次调用。这显然需要脚本化。下面是一般结构——把 `check_triggered` 里的 `claude` 调用和检测逻辑替换成你的智能体客户端所提供的方式：

```bash
#!/bin/bash
QUERIES_FILE="${1:?Usage: $0 <queries.json>}"
SKILL_NAME="my-skill"
RUNS=3

# This example uses Claude Code's JSON output to check for Skill tool calls.
# Replace this function with detection logic for your agent client.
# Should return 0 (success) if the skill was invoked, 1 otherwise.
check_triggered() {
  local query="$1"
  claude -p "$query" --output-format json 2>/dev/null \
    | jq -e --arg skill "$SKILL_NAME" \
      'any(.messages[].content[]; .type == "tool_use" and .name == "Skill" and .input.skill == $skill)' \
      > /dev/null 2>&1
}

count=$(jq length "$QUERIES_FILE")
for i in $(seq 0 $((count - 1))); do
  query=$(jq -r ".[$i].query" "$QUERIES_FILE")
  should_trigger=$(jq -r ".[$i].should_trigger" "$QUERIES_FILE")
  triggers=0

  for run in $(seq 1 $RUNS); do
    check_triggered "$query" && triggers=$((triggers + 1))
  done

  jq -n \
    --arg query "$query" \
    --argjson should_trigger "$should_trigger" \
    --argjson triggers "$triggers" \
    --argjson runs "$RUNS" \
    '{query: $query, should_trigger: $should_trigger, triggers: $triggers, runs: $runs, trigger_rate: ($triggers / $runs)}'
done | jq -s '.'
```

> [!TIP]
>
> 如果你的智能体客户端支持，在结果明朗后可以提前终止运行——智能体要么查阅了技能，要么未查阅就开始工作。这能显著减少跑完整套评估的时间与成本。

## 用训练集/验证集划分避免过拟合

如果针对所有查询来优化描述，就有过拟合的风险——精心打磨出一份只适用于这些特定措辞、在新措辞上却失效的描述。

解决办法是拆分查询集：

* **训练集（约 60%）**：用来发现失败并指导改进的查询。
* **验证集（约 40%）**：留出来、只用于检验改进是否具有泛化能力的查询。

确保两个集合都按比例包含应当触发和不应触发的查询——不要不小心把所有正例都放进同一个集合。随机打乱，并在各轮迭代中保持划分固定，确保比较是在同一基准上进行的。

如果使用[上文](#多次运行)那样的脚本，可以把查询拆成两个文件——`train_queries.json` 和 `validation_queries.json`——分别对每个文件运行脚本。

## 优化循环

1. 在*训练集和验证集*上**评估**当前描述。训练集结果用来指导改动；验证集结果告诉你这些改动是否在泛化。
2. 在*训练集*中**找出失败**：哪些应当触发的查询没有触发？哪些不应触发的查询触发了？
   * 只用训练集的失败来指导改动——无论你是自己修改描述还是提示 LLM 修改，都不要把验证集结果带入这个过程。
3. **修订描述。** 重点是泛化：
   * 如果应当触发的查询失败，描述可能过窄。扩大范围，或者补充技能何时有用的上下文。
   * 如果不应触发的查询被误触发，描述可能过宽。补充技能*不*做什么的说明，或者厘清本技能与相邻能力之间的边界。
   * 避免把失败查询中的具体关键词加进去——那是过拟合。应找出这些查询所代表的一般类别或概念，并针对它来写。
   * 如果几轮之后仍无进展，尝试结构上不同的描述思路，而不是做增量微调。换个框架或句式，可能突破细调无法突破的瓶颈。
   * 检查描述是否仍在 1024 字符上限之内——描述在优化过程中往往会变长。
4. **重复**步骤 1–3，直到*训练集*查询全部通过，或不再看到有意义的改进。
5. 按验证集通过率**选出最佳迭代**——即*验证集*中通过查询的占比。注意，最佳描述未必是你最后产出的那一版；较早的迭代版本，验证集通过率可能高于随后对训练集过拟合的版本。

通常五轮迭代就够了。如果性能不再提升，问题可能出在查询上（太容易、太难或标注不当），而不是描述。

> [!TIP]
>
> [`skill-creator`](https://github.com/anthropics/skills/tree/main/skills/skill-creator) 技能可端到端地自动化这个循环：拆分评估集、并行评估触发率、用 Claude 提出描述改进建议，并生成一份可实时查看的 HTML 报告。

## 应用结果

选定最佳描述后：

1. 更新 `SKILL.md` frontmatter 中的 `description` 字段。
2. 确认描述在 [1024 字符上限](https://agentskills.io/specification.md#description-field)以内。
3. 确认描述能按预期触发。手动试几条提示作为快速健全性检查。更严格的测试是写 5–10 条新查询（应当触发与不应触发混合），用评估脚本跑一遍——这些查询从未参与优化过程，因此能如实检验描述是否泛化。

前后对比如下：

```yaml
# Before
description: Process CSV files.

# After
description: >
  Analyze CSV and tabular data files — compute summary statistics,
  add derived columns, generate charts, and clean messy data. Use this
  skill when the user has a CSV, TSV, or Excel file and wants to
  explore, transform, or visualize the data, even if they don't
  explicitly mention "CSV" or "analysis."
```

改进后的描述对技能做什么更具体（汇总统计、派生列、图表、清洗），对何时适用则更宽泛（CSV、TSV、Excel；即使用户没有明确提到关键词）。

## 下一步

当技能能可靠触发后，你会想评估它是否产出好的输出。参见[评估技能输出质量](https://agentskills.io/skill-creation/evaluating-skills.md)，了解如何设置测试用例、给结果评分并迭代。