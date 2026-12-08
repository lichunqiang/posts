---
sourceTitle: "Best practices for skill creators"
sourceUrl: "https://agentskills.io/skill-creation/best-practices"
sourceSite: "agentskills.io"
translatedAt: "2026-12-08"
language: "zh-CN"
---

# 技能创作者最佳实践

> 如何编写范围界定清晰、并针对任务校准的技能。

## 从真实专业知识出发

技能创作中一个常见的陷阱是：让 LLM 生成技能，却不提供任何领域特定的上下文——完全依赖 LLM 的通用训练知识。这样得到的往往是含糊、笼统的流程（“妥善处理错误”“遵循认证最佳实践”），而不是那些真正让技能有价值的特定 API 模式、边界情况和项目约定。

有效的技能扎根于真实专业知识。关键在于把领域特定的上下文注入创作过程。

### 从动手任务中提炼

在对话中与智能体（agent）一起完成一项真实任务，过程中持续提供上下文、纠正和偏好。然后把可复用的模式提炼成一个技能。要留意：

* **奏效的步骤**——通向成功的一系列动作
* **你做过的纠正**——你引导智能体调整思路的地方（例如“用 X 库而不是 Y”“检查 Z 这个边界情况”）
* **输入/输出格式**——数据的输入与输出形态
* **你提供的上下文**——智能体原本不知道的项目特定事实、约定或约束

### 从现有项目资料中综合

当你已有成体系的知识时，可以把它输入 LLM，让它综合成一个技能。用团队真实的事故报告和运行手册综合出来的数据管道技能，会优于根据一篇泛泛的“数据工程最佳实践”文章综合出来的技能，因为它捕获的是*你的* schema、故障模式和恢复流程。关键在于项目特定的材料，而非通用参考资料。

好的素材来源包括：

* 内部文档、运行手册和风格指南
* API 规范、schema 和配置文件
* 代码评审意见和问题追踪记录（能反映反复出现的关注点和评审者的期望）
* 版本控制历史，尤其是补丁和修复（通过实际改动揭示模式）
* 真实世界的故障案例及其解决方式

## 用真实执行来打磨

技能的初稿通常需要打磨。用真实任务运行技能，再把结果——全部结果，而不只是失败——反馈到创作过程中。反思：哪里触发了误报？遗漏了什么？哪些内容可以删减？

哪怕只做一轮“执行—修改”，质量也会有明显提升；复杂的领域往往需要多轮。

> [!TIP]
>
> 阅读智能体的执行轨迹，而不只是最终输出。如果智能体把时间浪费在低效的步骤上，常见原因包括：指令过于含糊（智能体需要尝试多种方法才能找到可行的那一个）、指令不适用于当前任务（智能体仍然照做），或者给出太多选项却没有明确的默认值。

若要更系统地进行迭代（包括测试用例、断言和评分），请参阅[评估技能输出质量](https://agentskills.io/skill-creation/evaluating-skills.md)。

## 明智地使用上下文

技能一旦激活，其完整的 `SKILL.md` 正文就会连同对话历史、系统上下文和其他已激活的技能一起载入智能体的上下文窗口。技能中的每个 token 都在与该窗口中的其他所有内容争夺智能体的注意力。

### 补充智能体所缺，省略智能体已知

聚焦于没有你的技能、智能体*就不会*知道的内容：项目特定约定、领域特定流程、不那么显而易见的边界情况，以及应当使用的特定工具或 API。你不需要解释什么是 PDF、HTTP 如何工作，或者数据库迁移会做什么。

````markdown
<!-- Too verbose — the agent already knows what PDFs are -->
## Extract PDF text

PDF (Portable Document Format) files are a common file format that contains
text, images, and other content. To extract text from a PDF, you'll need to
use a library. pdfplumber is recommended because it handles most cases well.

<!-- Better — jumps straight to what the agent wouldn't know on its own -->
## Extract PDF text

Use pdfplumber for text extraction. For scanned documents, fall back to
pdf2image with pytesseract.

```python
import pdfplumber

with pdfplumber.open("file.pdf") as pdf:
    text = pdf.pages[0].extract_text()
```
````

对每一块内容问自己：“没有这条指令，智能体会做错吗？”如果答案是否定的，就删掉。如果不确定，就测试一下。而如果智能体在没有该技能的情况下已经能很好地完成整个任务，那么这个技能可能并没有增加价值。关于如何系统地测试这一点，请参阅[评估技能输出质量](https://agentskills.io/skill-creation/evaluating-skills.md)。

### 设计连贯的单元

决定一个技能应当覆盖什么，就像决定一个函数应当做什么：你希望它封装一个连贯的工作单元，并能与其他技能良好组合。范围过窄的技能会迫使单个任务加载多个技能，带来额外开销和指令冲突的风险。范围过宽的技能则难以被精确激活。一个负责查询数据库并格式化结果的技能可以算作一个连贯单元；如果它还兼管数据库管理工作，那很可能就覆盖过多了。

### 把握适度的细节

过于面面俱到的技能可能弊大于利——智能体难以提取相关内容，还可能被不适用于当前任务的指令引向低效路径。简洁的分步指导配上一个可运行的示例，往往比详尽的文档更有效。当你发现自己要覆盖每一种边界情况时，不妨考虑其中大多数是否更适合交给智能体自行判断。

### 用渐进式披露组织大型技能

[规范](https://agentskills.io/specification.md#progressive-disclosure)建议将 `SKILL.md` 保持在 500 行、5,000 token 以内——只放智能体每次运行都需要的核心指令。当技能确实需要更多内容时，把详细的参考资料移到 `references/` 或类似目录下的独立文件中。

关键在于告诉智能体*何时*加载每个文件。“如果 API 返回非 200 状态码，请阅读 `references/api-errors.md`”比泛泛的“详见 references/”更有用。这让智能体能够按需加载上下文，而不是一开始就全部载入——这正是[渐进式披露](https://agentskills.io/specification.md#progressive-disclosure)的设计初衷。

## 校准控制力度

并非技能的每一部分都需要同样程度的指令性。让指令的具体程度与任务的脆弱程度相匹配。

### 让具体程度匹配脆弱程度

当多种做法都可行、任务也能容忍差异时，**给智能体自由**。对于灵活的指令，解释*为什么*往往比僵硬的规定更有效：理解了指令背后目的的智能体，能做出更好的、依赖上下文的决策。一个代码评审技能可以描述要查找什么，而不必规定确切步骤：

```markdown
## Code review process

1. Check all database queries for SQL injection (use parameterized queries)
2. Verify authentication checks on every endpoint
3. Look for race conditions in concurrent code paths
4. Confirm error messages don't leak internal details
```

当操作脆弱、一致性很重要，或者必须遵循特定顺序时，**给出明确规定**：

````markdown
## Database migration

Run exactly this sequence:

```bash
python scripts/migrate.py --verify --backup
```

Do not modify the command or add additional flags.
````

大多数技能是两者的混合。请对每一部分独立校准。

### 提供默认值，而不是菜单

当有多种工具或做法都可行时，选定一个默认方案，简要提一下替代方案，而不是把它们作为对等选项并列呈现。

````markdown
<!-- Too many options -->
You can use pypdf, pdfplumber, PyMuPDF, or pdf2image...

<!-- Clear default with escape hatch -->
Use pdfplumber for text extraction:

```python
import pdfplumber
```

For scanned PDFs requiring OCR, use pdf2image with pytesseract instead.
````

### 偏好流程，而非声明

技能应当教智能体*如何着手*一类问题，而不是*为某个具体实例产出什么*。对比一下：

```markdown
<!-- Specific answer — only useful for this exact task -->
Join the `orders` table to `customers` on `customer_id`, filter where
`region = 'EMEA'`, and sum the `amount` column.

<!-- Reusable method — works for any analytical query -->
1. Read the schema from `references/schema.yaml` to find relevant tables
2. Join tables using the `_id` foreign key convention
3. Apply any filters from the user's request as WHERE clauses
4. Aggregate numeric columns as needed and format as a markdown table
```

这并不意味着技能不能包含具体细节——输出格式模板（见[用于输出格式的模板](#用于输出格式的模板)）、“绝不输出 PII”之类的约束，以及特定工具的说明，都很有价值。关键在于：即便个别细节是具体的，*方法*也应当具备通用性。

## 有效指令的模式

以下是一些可复用的技巧，用于组织技能内容。并非每个技能都需要全部用到——按任务需要选用即可。

### 坑点（Gotchas）章节

许多技能中价值最高的内容，是一份坑点清单——那些违背合理假设的环境特定事实。它们不是泛泛的建议（“妥善处理错误”），而是对智能体在无人告知时必然会犯的错误的具体纠正：

```markdown
## Gotchas

- The `users` table uses soft deletes. Queries must include
  `WHERE deleted_at IS NULL` or results will include deactivated accounts.
- The user ID is `user_id` in the database, `uid` in the auth service,
  and `accountId` in the billing API. All three refer to the same value.
- The `/health` endpoint returns 200 as long as the web server is running,
  even if the database connection is down. Use `/ready` to check full
  service health.
```

把坑点放在 `SKILL.md` 中，智能体在遇到相应情况之前就会读到。单独的参考文件也可以，但前提是你告诉智能体何时加载它；而对于不显而易见的问题，智能体可能意识不到触发时机。

> [!TIP]
>
> 当你不得不纠正智能体的某个错误时，把这条纠正加到坑点章节。这是迭代改进技能最直接的方式之一（见[用真实执行来打磨](#用真实执行来打磨)）。

### 用于输出格式的模板

当你需要智能体以特定格式产出时，提供模板。这比用文字描述格式更可靠，因为智能体擅长对具体结构进行模式匹配。短模板可以直接内联在 `SKILL.md` 中；较长的模板，或仅在特定情况下才需要的模板，放进 `assets/` 并在 `SKILL.md` 中引用，这样它们只会在需要时加载。

````markdown
## Report structure

Use this template, adapting sections as needed for the specific analysis:

```markdown
# [Analysis Title]

## Executive summary
[One-paragraph overview of key findings]

## Key findings
- Finding 1 with supporting data
- Finding 2 with supporting data

## Recommendations
1. Specific actionable recommendation
2. Specific actionable recommendation
```
````

### 多步骤工作流的检查清单

显式的检查清单能帮助智能体跟踪进度、避免跳步，尤其是在步骤之间存在依赖或验证关口时。

```markdown
## Form processing workflow

Progress:
- [ ] Step 1: Analyze the form (run `scripts/analyze_form.py`)
- [ ] Step 2: Create field mapping (edit `fields.json`)
- [ ] Step 3: Validate mapping (run `scripts/validate_fields.py`)
- [ ] Step 4: Fill the form (run `scripts/fill_form.py`)
- [ ] Step 5: Verify output (run `scripts/verify_output.py`)
```

### 验证循环

让智能体在继续之前验证自己的工作。模式是：完成工作，运行验证器（脚本、参考清单或自检），修复问题，重复直到验证通过。

```markdown
## Editing workflow

1. Make your edits
2. Run validation: `python scripts/validate.py output/`
3. If validation fails:
   - Review the error message
   - Fix the issues
   - Run validation again
4. Only proceed when validation passes
```

参考文档也可以充当“验证器”——让智能体在定稿前对照参考文档检查自己的工作。

### 计划-验证-执行

对于批量或破坏性操作，让智能体先以结构化格式生成一份中间计划，对照权威数据源进行验证，然后再执行。

```markdown
## PDF form filling

1. Extract form fields: `python scripts/analyze_form.py input.pdf` → `form_fields.json`
   (lists every field name, type, and whether it's required)
2. Create `field_values.json` mapping each field name to its intended value
3. Validate: `python scripts/validate_fields.py form_fields.json field_values.json`
   (checks that every field name exists in the form, types are compatible, and
   required fields aren't missing)
4. If validation fails, revise `field_values.json` and re-validate
5. Fill the form: `python scripts/fill_form.py input.pdf field_values.json output.pdf`
```

关键要素是第 3 步：一个验证脚本，将计划（`field_values.json`）与权威数据源（`form_fields.json`）对照检查。像“未找到字段 'signature\_date'——可用字段：customer\_name、order\_total、signature\_date\_signed”这样的错误，能给智能体足够的信息进行自我纠正。

### 打包可复用脚本

在[迭代技能](https://agentskills.io/skill-creation/evaluating-skills.md)时，比较智能体在各测试用例中的执行轨迹。如果你发现智能体每次运行都在独立地重复实现同样的逻辑——构建图表、解析某种特定格式、验证输出——这就是一个信号：应当编写一个经过测试的脚本，并打包到 `scripts/` 中。

关于设计和打包脚本的更多内容，请参阅[在技能中使用脚本](https://agentskills.io/skill-creation/using-scripts.md)。

## 下一步

当你有了一个可用的技能后，下面两篇指南可以帮助你进一步打磨：

* **[评估技能输出质量](https://agentskills.io/skill-creation/evaluating-skills.md)**——设置测试用例、给结果评分，并系统性地迭代。
* **[优化技能描述](https://agentskills.io/skill-creation/optimizing-descriptions.md)**——测试并改进技能的 `description` 字段，使其在正确的提示下被触发。