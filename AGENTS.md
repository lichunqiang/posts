# 文章本地化项目指南（AGENTS.md）

本文件是本工作区的执行规范。任何智能体接到“把某篇文章转成本地 Markdown 并翻译”的任务时，按本文件执行即可完成预期目标；与用户当次指令冲突时，以用户指令为准。

## 一、目标与产出物

把指定 URL 的文章抓取为干净的本地 Markdown（英文原文），并产出结构一致的中文译文，同时把影响一致性的术语沉淀到 `terms.md`。

目录与命名固定如下：

```
source/<站点>/<slug>/<slug>.md          # 英文原文（清理后）
source/<站点>/<slug>/<slug>.zh-CN.md    # 中文译文
terms.md                                # 术语表（根目录，跨文章共用）
```

- `<站点>`：来源站点主域名（如 `agentskills.io`）；同站点文章归入同一目录。
- `<slug>`：URL 最后一段的 kebab-case 形式（如 `optimizing-descriptions`），目录名、文件名与 slug 完全一致。
- 同一篇文章再次处理时覆盖同名文件；不要另建平行目录或改名。

## 二、标准执行流程

### 1. 准备

1. 读取本文件；用 skill 工具加载 `baoyu-url-to-markdown` 与 `baoyu-translate`，并按其说明检查 `.baoyu-skills/*/EXTEND.md` 配置（本项目默认：`target_language: zh-CN`、`default_mode: quick`、`audience: technical`、`style: technical`、`download_media: 1`）。
2. 一次处理多篇时先列 todo（抓取 → 清理 → 逐篇翻译 → 术语 → 校验），逐篇推进并实时更新状态。

### 2. 抓取 Markdown

**优先使用站点原生 Markdown 端点**，不要急着启动浏览器：

```bash
curl -fsS -H "Accept: text/markdown" -o /tmp/raw-<slug>.md "https://<site>/<path>.md"
```

- 页面里的 HTML 注释或文档索引常提示 `.md` 版本存在（把页面 URL 末尾加 `.md` 即可试）。
- 下载后检查：文件非空、含 H1、与页面标题一致；否则退回下一种方式。

**备选：baoyu-url-to-markdown（baoyu-fetch CLI）**。本环境已知问题：

- 默认 Chrome profile 目录可能不可写，报 `EPERM: operation not permitted, mkdir '.../Library/Application Support/baoyu-skills'`；
- 指定 `--chrome-profile-dir` 到工作区后，可能 Chrome 启动但无输出、退出码 0、不写文件。

因此：先试原生 `.md`；必须用浏览器时设置工作区内 profile 目录，并设置超时，失败立即切换方案，不要反复空等。

**媒体**：按 skill 配置把图片下载到该文章目录，正文用相对路径引用；无图则跳过。原始抓取内容先留在 `/tmp/raw-<slug>.md`，供清理时对照。

### 3. 清理英文原文

逐项删除站点渲染残留，缺一不可：

1. 开头的文档索引块，例如：
   `> ## Documentation Index`、
   `> Fetch the complete documentation index at: ...`、
   `> Use this file to discover all available pages ...`，以及其后的空行。
2. 代码围栏语言后附加的站点属性：` theme={null}`、` highlight={...}`（保留围栏语言本身）。
3. Mintlify `tab` 残留：形如 `> [tab] <label>` 的块引用，改成加粗小标题（如 `**uvx**`）并解除块引用；其中的代码块保持原样。

清理后确认：正文以一个 H1 开头、无重复 H1、围栏成对。然后写入 YAML frontmatter：

```yaml
---
sourceUrl: "https://<site>/<path>"
sourceSite: "<site>"
sourceMarkdown: "https://<site>/<path>.md"
fetchedAt: "YYYY-MM-DD"
language: "en"
---
```

### 4. 翻译

调用 `baoyu-translate`：**quick 模式**、目标语言 `zh-CN`、受众与风格 `technical`。若文章明显面向非技术读者，可调整并在汇报中说明理由。

翻译规则：

- **译**：正文、标题、副标题、列表、表格文字、callout 内文字、图注、简短引用与说明性括号内容。
- **不译**：代码块内容、命令与参数、文件路径、配置键、标识符、URL、JSON/YAML 示例、`SKILL.md`、`schema`、产品/包名。代码注释可译可不译，同一篇内保持一致。
- **内部锚点本地化**：按译文标题生成锚点（如原文 `#running-multiple-times` → `#多次运行`）；跨文章链接改为指向本地译文对应文件与中文标题。改完必须能对应到真实标题。
- **结构保真**：保留 callout 类型（`[!NOTE]`、`[!TIP]` 等）、列表层级、表格列数与标题层级；不要合并、删减或新增章节。
- **术语一致**：先查 `terms.md`，已有译法直接复用；拿不准的术语按第 5 步（术语沉淀）登记。

译文 frontmatter：

```yaml
---
sourceTitle: "<英文原标题>"
sourceUrl: "https://<site>/<path>"
sourceSite: "<site>"
translatedAt: "YYYY-MM-DD"
language: "zh-CN"
---
```

正文保留一个 H1（译后标题），标题层级与原文一一对应。

### 5. 术语沉淀

- 文件：根目录 `terms.md`；按 `## <站点> / <主题>` 分组，表格列为 `English | 中文 | 备注`。
- 时机：每篇译完后先查再补；批量任务最迟在汇报前补全，不允许“稍后再补”。
- 收录标准：影响理解或跨文章一致性的概念、机制、角色、评估术语；普通词汇不收，同义词合并为一行。
- `terms.md` 是译法的唯一依据；译文与术语表冲突时，以术语表为准并回改译文。

### 6. 自检清单（每篇必做）

- [ ] 目录与文件名符合约定，EN/ZH 同目录、同 slug。
- [ ] 两份 frontmatter 字段完整、日期正确、语言标记正确。
- [ ] 标题数量一致（正则 `^#{1,6} ` 计数相同），H1 唯一。
- [ ] 代码围栏成对，EN/ZH 围栏总数一致；无 `theme={null}`、`highlight=`、文档索引、`[tab]` 残留。
- [ ] 代码块、命令、路径、标识符未被翻译。
- [ ] 内部锚点可跳转；跨篇链接指向存在的文件与标题。
- [ ] 术语与 `terms.md` 一致；新增术语已写入。
- [ ] 无截断、无占位符、无漏译；译文长度合理（通常为英文词数的 30%–50%，明显偏低要复查）。

可用脚本快速核对（在文章目录执行，替换 glob 即可）：

```bash
python3 - <<'PY'
import re, glob
for p in sorted(glob.glob('source/*/*/*.md')):
    t = open(p, encoding='utf-8').read()
    print(p, len(t.split()), len(re.findall(r'^#{1,6} ', t, re.M)), t.count('```'))
PY
```

### 7. 汇报

说明：处理了哪些 URL、新增/覆盖了哪些文件、结构与残留校验结果、新增术语、与原计划的偏差（抓取方式、原文缺图/缺段等）及需要用户确认的事项。不要只回复“已完成”。

## 三、环境备忘

- skill 配置：工作区 `.baoyu-skills/`。
- 抓取失败先看是否站点本身提供 `.md`，这比调 Chrome 稳定得多。
- 临时文件（`/tmp/raw-*.md`、chrome profile、fetch 日志）在任务结束后清理，不留在工作区。

## 四、禁止事项

- 不编造原文没有的内容、链接、数据或示例；原文缺失就标注并向用户确认。
- 不翻译代码与命令；不为“看起来完整”而意译技术细节。
- 不跳过清理直接翻译，残留标记会污染译文。
- 不改动既有文件的命名与目录结构，不覆盖无关文章。
- 未完成自检清单前，不宣称任务完成。
