---
sourceTitle: "Evaluating skill output quality"
sourceUrl: "https://agentskills.io/skill-creation/evaluating-skills"
sourceSite: "agentskills.io"
translatedAt: "2026-12-08"
language: "zh-CN"
---

# 评估技能输出质量

> 如何用评估驱动的迭代来测试技能是否产出好的输出。

你写了一个技能，在某个提示上试了试，看起来能用。但它是否稳定可用——在不同提示下、在边界情况下、比完全不用技能更好？运行结构化评估（evals）能回答这些问题，并为你提供系统改进技能的反馈闭环。

## 设计测试用例

一个测试用例包含三部分：

* **提示**：一条真实的用户消息——真有人会输入的那种。
* **预期输出**：对“成功长什么样”的人类可读描述。
* **输入文件**（可选）：技能需要处理的文件。

把测试用例存放在技能目录内的 `evals/evals.json` 中：

```json evals/evals.json
{
  "skill_name": "csv-analyzer",
  "evals": [
    {
      "id": 1,
      "prompt": "I have a CSV of monthly sales data in data/sales_2025.csv. Can you find the top 3 months by revenue and make a bar chart?",
      "expected_output": "A bar chart image showing the top 3 months by revenue, with labeled axes and values.",
      "files": ["evals/files/sales_2025.csv"]
    },
    {
      "id": 2,
      "prompt": "there's a csv in my downloads called customers.csv, some rows have missing emails — can you clean it up and tell me how many were missing?",
      "expected_output": "A cleaned CSV with missing emails handled, plus a count of how many were missing.",
      "files": ["evals/files/customers.csv"]
    }
  ]
}
```

**编写好测试提示的技巧：**

* **从 2–3 个测试用例开始。** 在看到第一轮结果之前不要过度投入。之后可以扩充。
* **让提示有变化。** 使用不同措辞、细节层次和正式程度。有些提示应当随意（“hey can you clean up this csv”），有些则精确（“Parse the CSV at data/input.csv, drop rows where column B is null, and write the result to data/output.csv”）。
* **覆盖边界情况。** 至少包含一条测试边界条件的提示——格式错误的输入、不寻常的请求，或技能指令可能含糊的情况。
* **使用真实上下文。** 真实用户会提到文件路径、列名和个人背景。像“process this data”这样的提示太模糊，测不出什么有用的东西。

先不要急着定义具体的通过/失败检查——只写提示和预期输出。等看到第一轮运行的产出后，再添加详细检查（称为断言）。

## 运行评估

核心模式是把每个测试用例跑两遍：一遍**带技能**，一遍**不带技能**（或使用上一版本）。这为你提供了可对比的基线。

### 工作区结构

把评估结果组织在技能目录旁边的工作区目录中。每完整跑一轮评估循环，就单独用一个 `iteration-N/` 目录。在其中，每个测试用例各有自己的评估目录，内含 `with_skill/` 和 `without_skill/` 子目录：

```
csv-analyzer/
├── SKILL.md
└── evals/
    └── evals.json
csv-analyzer-workspace/
└── iteration-1/
    ├── eval-top-months-chart/
    │   ├── with_skill/
    │   │   ├── outputs/       # Files produced by the run
    │   │   ├── timing.json    # Tokens and duration
    │   │   └── grading.json   # Assertion results
    │   └── without_skill/
    │       ├── outputs/
    │       ├── timing.json
    │       └── grading.json
    ├── eval-clean-missing-emails/
    │   ├── with_skill/
    │   │   ├── outputs/
    │   │   ├── timing.json
    │   │   └── grading.json
    │   └── without_skill/
    │       ├── outputs/
    │       ├── timing.json
    │       └── grading.json
    └── benchmark.json         # Aggregated statistics
```

你手写的主要文件是 `evals/evals.json`。其余 JSON 文件（`grading.json`、`timing.json`、`benchmark.json`）在评估过程中产生——由智能体、脚本或你自己生成。

### 启动运行

每次评估运行都应当从干净的上下文开始——不带前几次运行或技能开发过程遗留的状态。这样能确保智能体只遵循 `SKILL.md` 告诉它的内容。在支持子智能体的环境（例如 Claude Code）中，这种隔离天然存在：每个子任务都从干净状态开始。没有子智能体时，为每次运行使用单独的会话。

每次运行需提供：

* 技能路径（基线运行则不提供技能）
* 测试提示
* 所有输入文件
* 输出目录

下面是一次带技能的运行的指令示例：

```
Execute this task:
- Skill path: /path/to/csv-analyzer
- Task: I have a CSV of monthly sales data in data/sales_2025.csv.
  Can you find the top 3 months by revenue and make a bar chart?
- Input files: evals/files/sales_2025.csv
- Save outputs to: csv-analyzer-workspace/iteration-1/eval-top-months-chart/with_skill/outputs/
```

基线运行使用同样的提示，但不给技能路径，输出保存到 `without_skill/outputs/`。

改进现有技能时，把上一版本作为基线。编辑前先做快照（`cp -r <skill-path> <workspace>/skill-snapshot/`），让基线运行指向该快照，并把输出保存到 `old_skill/outputs/` 而不是 `without_skill/`。

### 采集耗时数据

耗时数据让你比较技能相对于基线多花了多少时间和 token——一个大幅提升输出质量但 token 用量增长两倍的技能，与一个既更好又更省的技能，是两种不同的取舍。每次运行结束时，记录 token 数和时长：

```json timing.json
{
  "total_tokens": 84852,
  "duration_ms": 23332
}
```

> [!TIP]
>
> 在 Claude Code 中，子智能体任务结束时，[任务完成通知](https://platform.claude.com/docs/en/agent-sdk/typescript#sdk-task-notification-message)会包含 `total_tokens` 和 `duration_ms`。立即保存这些值——它们不会持久化到其他地方。

## 编写断言

断言是关于输出应当包含什么或达成什么的可验证陈述。等看到第一轮输出后再添加——在技能跑起来之前，你往往并不知道“好”长什么样。

好的断言：

* `"The output file is valid JSON"` —— 可通过程序验证。
* `"The bar chart has labeled axes"` —— 具体且可观察。
* `"The report includes at least 3 recommendations"` —— 可计数。

弱的断言：

* `"The output is good"` —— 太含糊，无法评分。
* `"The output uses exactly the phrase 'Total Revenue: $X'"` —— 太脆弱；措辞不同但正确的输出也会失败。

并非所有东西都需要断言。有些品质——写作风格、视觉设计、输出是否“感觉对”——很难拆解成通过/失败检查。这些更适合在[人工评审](#人工评审结果)中发现。断言应保留给可以客观检查的内容。

在每个测试用例的 `evals/evals.json` 中添加断言：

```json evals/evals.json
{
  "skill_name": "csv-analyzer",
  "evals": [
    {
      "id": 1,
      "prompt": "I have a CSV of monthly sales data in data/sales_2025.csv. Can you find the top 3 months by revenue and make a bar chart?",
      "expected_output": "A bar chart image showing the top 3 months by revenue, with labeled axes and values.",
      "files": ["evals/files/sales_2025.csv"],
      "assertions": [
        "The output includes a bar chart image file",
        "The chart shows exactly 3 months",
        "Both axes are labeled",
        "The chart title or caption mentions revenue"
      ]
    }
  ]
}
```

## 为输出评分

评分即对照实际输出逐条评估断言，记录 **PASS** 或 **FAIL** 并附上具体证据。证据应引用或指向输出，而不只是给出看法。

最简单的方法是把输出和断言交给 LLM，让它逐条评估。对于可由代码检查的断言（合法 JSON、行数正确、文件存在且尺寸符合预期），使用验证脚本——对于机械性检查，脚本比 LLM 判断更可靠，且可跨迭代复用。

```json grading.json
{
  "assertion_results": [
    {
      "text": "The output includes a bar chart image file",
      "passed": true,
      "evidence": "Found chart.png (45KB) in outputs directory"
    },
    {
      "text": "The chart shows exactly 3 months",
      "passed": true,
      "evidence": "Chart displays bars for March, July, and November"
    },
    {
      "text": "Both axes are labeled",
      "passed": false,
      "evidence": "Y-axis is labeled 'Revenue ($)' but X-axis has no label"
    },
    {
      "text": "The chart title or caption mentions revenue",
      "passed": true,
      "evidence": "Chart title reads 'Top 3 Months by Revenue'"
    }
  ],
  "summary": {
    "passed": 3,
    "failed": 1,
    "total": 4,
    "pass_rate": 0.75
  }
}
```

### 评分原则

* **PASS 必须有具体证据。** 不要往好处揣测。如果断言说“包含摘要”，而输出里只有一个标题为“Summary”、内容空洞的一句话，那就是 FAIL——标签有了，实质没有。
* **审查断言本身，而不只是结果。** 评分时留意断言是否太容易（无论技能质量如何总是通过）、太难（即使输出很好也总是失败），或无法验证（仅凭输出无法检查）。下一轮迭代时修正这些问题。

> [!TIP]
>
> 要比较两个技能版本，可以试试**盲评对比**：把两份输出都给 LLM 评审，但不透露各自来自哪个版本。评审按自己的评分标准给整体品质打分——组织、格式、可用性、完成度——从而不受“哪个版本应该更好”的先入之见影响。这与断言评分互补：两份输出可能都通过全部断言，但整体质量差异很大。

## 汇总结果

当本轮所有运行都评分完毕后，按配置计算汇总统计，并与评估目录一起保存到 `benchmark.json`（例如 `csv-analyzer-workspace/iteration-1/benchmark.json`）：

```json benchmark.json
{
  "run_summary": {
    "with_skill": {
      "pass_rate": { "mean": 0.83, "stddev": 0.06 },
      "time_seconds": { "mean": 45.0, "stddev": 12.0 },
      "tokens": { "mean": 3800, "stddev": 400 }
    },
    "without_skill": {
      "pass_rate": { "mean": 0.33, "stddev": 0.10 },
      "time_seconds": { "mean": 32.0, "stddev": 8.0 },
      "tokens": { "mean": 2100, "stddev": 300 }
    },
    "delta": {
      "pass_rate": 0.50,
      "time_seconds": 13.0,
      "tokens": 1700
    }
  }
}
```

`delta` 告诉你技能的成本（更多时间、更多 token）和收益（更高的通过率）。一个增加 13 秒却把通过率提高 50 个百分点的技能，大概率值得；而一个 token 用量翻倍却只换来 2 个百分点提升的技能，可能就不值得。

> [!NOTE]
>
> 标准差（`stddev`）只有在每个评估跑多次时才有意义。在只有 2–3 个测试用例、单次运行的早期迭代中，重点关注原始通过数和 delta——当你扩充测试集并对每个评估多次运行后，统计指标才会变得有用。

## 分析模式

汇总统计可能掩盖重要模式。算完基准之后：

* **删除或替换在两种配置下总是通过的断言。** 这些断言说明不了什么——不用技能模型也能处理好。它们会抬高带技能的通过率，却不反映技能的真实价值。
* **调查在两种配置下总是失败的断言。** 要么断言本身有问题（要求模型做不到的事），要么测试用例太难，要么断言检查错了对象。下一轮迭代前修正它们。
* **研究带技能通过、不带技能失败的断言。** 这正是技能明显带来价值之处。弄清*为什么*——哪些指令或脚本造成了差异？
* **当结果跨运行不一致时收紧指令。** 如果同一个评估有时通过有时失败（体现在基准中较高的 `stddev`），要么评估本身不稳定（对模型随机性敏感），要么技能的指令含糊到模型每次理解不同。添加示例或更具体的指导以减少歧义。
* **检查时间和 token 的离群值。** 如果某个评估耗时是其他评估的 3 倍，阅读它的执行记录（模型在运行期间所做操作的完整日志）来定位瓶颈。

## 人工评审结果

断言评分和模式分析能发现很多问题，但它们只检查你想到要写断言的那些方面。人工评审者带来新鲜的视角——发现你未曾预料的问题，注意到输出技术上正确却偏离重点，或者识别出难以用通过/失败检查表达的问题。对每个测试用例，把实际输出和评分结果放在一起看。

为每个测试用例记录具体反馈，并保存在工作区中（例如在评估目录旁保存为 `feedback.json`）：

```json feedback.json
{
  "eval-top-months-chart": "The chart is missing axis labels and the months are in alphabetical order instead of chronological.",
  "eval-clean-missing-emails": ""
}
```

“图表缺少坐标轴标签”是可执行的反馈；“看起来不好”则不是。反馈为空意味着输出看起来没问题——该测试用例通过了你的评审。在[迭代技能](#迭代技能)环节，把改进重点放在你有具体意见的测试用例上。

## 迭代技能

评分和评审之后，你有三类信号：

* **失败的断言**指向具体缺口——缺失的步骤、不清楚的指令，或技能未处理的情况。
* **人工反馈**指向更广的质量问题——方法错了、输出结构不佳，或技能产出了技术上正确但没用的结果。
* **执行记录**揭示问题*为什么*出错。如果智能体忽略了某条指令，那条指令可能含糊。如果智能体把时间花在无效步骤上，那些指令可能需要简化或删除。

把这些信号转化为技能改进的最有效方式，是把三类信号连同当前 `SKILL.md` 一起交给 LLM，让它提出修改建议。LLM 能综合跨失败断言、评审者意见和执行记录行为的模式，而这些由人工来串联会非常繁琐。提示 LLM 时，请包含以下准则：

* **从反馈中泛化。** 技能会用于许多不同的提示，而不只是测试用例。修复应广泛解决底层问题，而不是针对具体示例打窄补丁。
* **保持技能精简。** 更少但更好的指令往往胜过面面俱到的规则。如果执行记录显示有白费的工作（不必要的验证、多余中间产物），删掉那些指令。如果不断增加规则后通过率仍然停滞，技能可能约束过度——试着删减指令，看结果是否保持或改善。
* **解释为什么。** 基于推理的指令（“做 X，因为 Y 往往导致 Z”）比僵硬的命令（“总是做 X，绝不 Y”）效果更好。模型在理解目的后会更可靠地遵循指令。
* **打包重复工作。** 如果每次测试运行都独立写了类似的辅助脚本（图表构建器、数据解析器），这就是信号：应把该脚本打包进技能的 `scripts/` 目录。做法参见[在技能中使用脚本](https://agentskills.io/skill-creation/using-scripts.md)。

### 循环

1. 把评估信号和当前 `SKILL.md` 交给 LLM，让它提出改进建议。
2. 审查并应用修改。
3. 在新的 `iteration-<N+1>/` 目录中重跑所有测试用例。
4. 对新结果评分并汇总。
5. 人工评审。重复。

当对结果满意、反馈持续为空，或迭代之间不再看到有意义的改进时，停止。

> [!TIP]
>
> [`skill-creator`](https://github.com/anthropics/skills/tree/main/skills/skill-creator) 技能可自动化这个工作流的许多环节——运行评估、为断言评分、汇总基准结果并为人工评审呈现结果。