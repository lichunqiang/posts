---
sourceTitle: "Using scripts in skills"
sourceUrl: "https://agentskills.io/skill-creation/using-scripts"
sourceSite: "agentskills.io"
translatedAt: "2026-12-08"
language: "zh-CN"
---

# 在技能中使用脚本

> 如何在技能中运行命令并打包可执行脚本。

技能可以指示智能体运行 shell 命令，并在 `scripts/` 目录中打包可复用脚本。本指南涵盖一次性命令、自带依赖的自包含脚本，以及如何为智能体使用设计脚本接口。

## 一次性命令

当已有软件包能完成你需要的功能时，可以直接在 `SKILL.md` 指令中引用它，而不需要 `scripts/` 目录。许多生态都提供能在运行时自动解析依赖的工具。

**uvx**

[uvx](https://docs.astral.sh/uv/guides/tools/) 在隔离环境中运行 Python 包，并积极缓存。它随 [uv](https://docs.astral.sh/uv/) 一起发布。

```bash
uvx ruff@0.8.0 check .
uvx black@24.10.0 .
```

* 不随 Python 捆绑——需要单独安装。
* 快。缓存积极，因此重复运行近乎瞬时。

**pipx**

[pipx](https://pipx.pypa.io/) 在隔离环境中运行 Python 包。可通过操作系统包管理器获取（`apt install pipx`、`brew install pipx`）。

```bash
pipx run 'black==24.10.0' .
pipx run 'ruff==0.8.0' check .
```

* 不随 Python 捆绑——需要单独安装。
* 是 `uvx` 之外一个成熟的替代方案。虽然 `uvx` 已成为标准推荐，但 `pipx` 仍是可靠选项，在操作系统包管理器中的可得性更广。

**npx**

[npx](https://docs.npmjs.com/cli/commands/npx) 运行 npm 包，按需下载。它随 npm 一起发布（npm 随 Node.js 发布）。

```bash
npx eslint@9 --fix .
npx create-vite@6 my-app
```

* 随 Node.js 捆绑——无需额外安装。
* 下载包、运行它，并缓存以备后用。
* 用 `npx package@version` 固定版本，以保证可复现性。

**bunx**

[bunx](https://bun.sh/docs/cli/bunx) 是 Bun 中 `npx` 的对应物。它随 [Bun](https://bun.sh/) 一起发布。

```bash
bunx eslint@9 --fix .
bunx create-vite@6 my-app
```

* 在基于 Bun 的环境中可直接替代 `npx`。
* 仅在用户环境有 Bun 而非 Node.js 时适用。

**deno run**

[deno run](https://docs.deno.com/runtime/reference/cli/run/) 可直接从 URL 或 specifier 运行脚本。它随 [Deno](https://deno.com/) 一起发布。

```bash
deno run npm:create-vite@6 my-app
deno run --allow-read npm:eslint@9 -- --fix .
```

* 访问文件系统/网络需要权限标志（`--allow-read` 等）。
* 用 `--` 分隔 Deno 参数和工具自身的参数。

**go run**

[go run](https://pkg.go.dev/cmd/go#hdr-Compile_and_run_Go_program) 直接编译并运行 Go 包。它内置在 `go` 命令中。

```bash
go run golang.org/x/tools/cmd/goimports@v0.28.0 .
go run github.com/golangci/golangci-lint/cmd/golangci-lint@v1.62.0 run
```

* 内置在 Go 中——无需额外工具。
* 固定版本或使用 `@latest`，让命令中的版本明确。

**技能中一次性命令的要点：**

* **固定版本**（例如 `npx eslint@9.0.0`），让命令长期行为一致。
* **在 `SKILL.md` 中说明前置条件**（例如“需要 Node.js 18+”），而不是假定智能体环境已具备。运行时的要求可用 [`compatibility` frontmatter 字段](https://agentskills.io/specification#compatibility-field)说明。
* **把复杂命令移入脚本。** 当只是用几个参数调用工具时，一次性命令很好用。当命令复杂到第一次就写对很难时，`scripts/` 里经过测试的脚本更可靠。

## 在 `SKILL.md` 中引用脚本

使用**相对于技能目录根目录的路径**引用打包文件。智能体会自动解析这些路径——无需绝对路径。

在 `SKILL.md` 中列出可用脚本，让智能体知道它们存在：

```markdown SKILL.md
## Available scripts

- **`scripts/validate.sh`** — Validates configuration files
- **`scripts/process.py`** — Processes input data
```

然后指示智能体运行它们：

````markdown SKILL.md
## Workflow

1. Run the validation script:
   ```bash
   bash scripts/validate.sh "$INPUT_FILE"
   ```

2. Process the results:
   ```bash
   python3 scripts/process.py --input results.json
   ```
````

> [!NOTE]
>
> 同样的相对路径约定也适用于 `references/*.md` 之类的支撑文件——脚本执行路径（在代码块中）相对于**技能目录根目录**，因为智能体从那里运行命令。

## 自包含脚本

需要可复用逻辑时，在 `scripts/` 中打包一个脚本，并在其中内联声明自己的依赖。智能体用一条命令即可运行，无需单独的清单文件或安装步骤。

多种语言支持内联依赖声明：

**Python**

[PEP 723](https://peps.python.org/pep-0723/) 定义了内联脚本元数据的标准格式。在 `# ///` 标记内的 TOML 块中声明依赖：

```python scripts/extract.py
# /// script
# dependencies = [
#   "beautifulsoup4",
# ]
# ///

from bs4 import BeautifulSoup

html = '<html><body><h1>Welcome</h1><p class="info">This is a test.</p></body></html>'
print(BeautifulSoup(html, "html.parser").select_one("p.info").get_text())
```

用 [uv](https://docs.astral.sh/uv/) 运行（推荐）：

```bash
uv run scripts/extract.py
```

`uv run` 创建隔离环境、安装声明的依赖并运行脚本。[pipx](https://pipx.pypa.io/)（`pipx run scripts/extract.py`）也支持 PEP 723。

* 用 [PEP 508](https://peps.python.org/pep-0508/) 版本说明符固定版本：`"beautifulsoup4>=4.12,<5"`。
* 用 `requires-python` 约束 Python 版本。
* 用 `uv lock --script` 创建锁文件，以获得完全可复现性。

**Deno**

Deno 的 `npm:` 和 `jsr:` 导入说明符默认让每个脚本自包含：

```typescript scripts/extract.ts
#!/usr/bin/env -S deno run

import * as cheerio from "npm:cheerio@1.0.0";

const html = `<html><body><h1>Welcome</h1><p class="info">This is a test.</p></body></html>`;
const $ = cheerio.load(html);
console.log($("p.info").text());
```

```bash
deno run scripts/extract.ts
```

* 用 `npm:` 引用 npm 包，`jsr:` 引用 Deno 原生包。
* 版本说明符遵循 semver：`@1.0.0`（精确）、`@^1.0.0`（兼容）。
* 依赖全局缓存。用 `--reload` 强制重新获取。
* 带原生插件的包（node-gyp）可能无法运行——随附预编译二进制文件的包效果最好。

**Bun**

当找不到 `node_modules` 目录时，Bun 会在运行时自动安装缺失的包。直接在导入路径中固定版本：

```typescript scripts/extract.ts
#!/usr/bin/env bun

import * as cheerio from "cheerio@1.0.0";

const html = `<html><body><h1>Welcome</h1><p class="info">This is a test.</p></body></html>`;
const $ = cheerio.load(html);
console.log($("p.info").text());
```

```bash
bun run scripts/extract.ts
```

* 不需要 `package.json` 或 `node_modules`。TypeScript 原生可用。
* 包全局缓存。首次运行会下载；后续运行近乎瞬时。
* 如果目录树上层任何位置存在 `node_modules` 目录，自动安装会被禁用，Bun 回退到标准 Node.js 解析。

**Ruby**

自 Ruby 2.6 起，Bundler 随 Ruby 发布。用 `bundler/inline` 在脚本中直接声明 gem：

```ruby scripts/extract.rb
require 'bundler/inline'

gemfile do
  source 'https://rubygems.org'
  gem 'nokogiri'
end

html = '<html><body><h1>Welcome</h1><p class="info">This is a test.</p></body></html>'
doc = Nokogiri::HTML(html)
puts doc.at_css('p.info').text
```

```bash
ruby scripts/extract.rb
```

* 显式固定版本（`gem 'nokogiri', '~> 1.16'`）——没有锁文件。
* 工作目录中已有的 `Gemfile` 或 `BUNDLE_GEMFILE` 环境变量可能造成干扰。

## 面向智能体使用设计脚本

智能体运行你的脚本时，会读取 stdout 和 stderr 来决定下一步做什么。几个设计选择能让脚本对智能体来说好用得多。

### 避免交互式提示

这是智能体执行环境的硬性要求。智能体运行在非交互式 shell 中——无法响应 TTY 提示、密码对话框或确认菜单。阻塞在交互式输入上的脚本会无限挂起。

通过命令行标志、环境变量或标准输入接受所有输入：

```
# Bad: hangs waiting for input
$ python scripts/deploy.py
Target environment: _

# Good: clear error with guidance
$ python scripts/deploy.py
Error: --env is required. Options: development, staging, production.
Usage: python scripts/deploy.py --env staging --tag v1.2.3
```

### 用 `--help` 说明用法

`--help` 输出是智能体了解脚本接口的主要途径。包含简短说明、可用标志和用法示例：

```
Usage: scripts/process.py [OPTIONS] INPUT_FILE

Process input data and produce a summary report.

Options:
  --format FORMAT    Output format: json, csv, table (default: json)
  --output FILE      Write output to FILE instead of stdout
  --verbose          Print progress to stderr

Examples:
  scripts/process.py data.csv
  scripts/process.py --format csv --output report.csv data.csv
```

保持简明——这些输出会和智能体正在处理的其他内容一起进入上下文窗口。

### 编写有用的错误消息

智能体遇到错误时，错误消息直接决定它下一次尝试的方向。含糊的“Error: invalid input”浪费一轮交互。应说明哪里出错了、期望什么、该尝试什么：

```
Error: --format must be one of: json, csv, table.
       Received: "xml"
```

### 使用结构化输出

优先使用结构化格式——JSON、CSV、TSV——而不是自由文本。结构化格式既能被智能体消费，也能被标准工具（`jq`、`cut`、`awk`）处理，让你的脚本可组合进管道。

```
# Whitespace-aligned — hard to parse programmatically
NAME          STATUS    CREATED
my-service    running   2025-01-15

# Delimited — unambiguous field boundaries
{"name": "my-service", "status": "running", "created": "2025-01-15"}
```

**把数据与诊断信息分开：** 把结构化数据发到 stdout，把进度消息、警告和其他诊断信息发到 stderr。这样智能体既能拿到干净、可解析的输出，又能在需要时访问诊断信息。

### 其他注意事项

* **幂等性。** 智能体可能重试命令。“不存在则创建”比“创建，遇到重复就失败”更安全。
* **输入约束。** 对含糊输入报明确的错误，而不是猜测。尽可能使用枚举和封闭集合。
* **试运行支持。** 对破坏性或带状态的操作，`--dry-run` 标志能让智能体预览将要发生什么。
* **有意义的退出码。** 为不同失败类型（未找到、参数无效、认证失败）使用不同的退出码，并在 `--help` 输出中记录它们，让智能体知道每个码的含义。
* **安全的默认值。** 考虑破坏性操作是否应要求显式确认标志（`--confirm`、`--force`），或采用与风险级别相称的其他保护措施。
* **可预期的输出大小。** 许多智能体运行框架会自动截断超过阈值（例如 10–30K 字符）的工具输出，可能丢失关键信息。如果你的脚本可能产生大量输出，默认返回摘要或合理上限，并支持 `--offset` 之类的标志，让智能体在需要时请求更多信息。或者，如果输出很大且不适合分页，要求智能体传 `--output` 标志，指定输出文件或用 `-` 明确选择写到 stdout。