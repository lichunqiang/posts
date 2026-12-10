---
sourceTitle: "Building effective agent automations"
sourceUrl: "https://claude.dev/blog/building-effective-agent-automations/"
sourceSite: "claude.dev"
sourceAuthor: "Lance Martin and CJ Avilla"
sourcePublished: "2026-10-08"
translatedAt: "2026-12-10"
language: "zh-CN"
---

# 构建有效的智能体自动化

> 一份参考实现的分步拆解，以及常见失败模式

随着 AI 加快我们的工作节奏，跟上进度变得越来越难。在 Anthropic，[简单的智能体自动化](https://claude.com/resources/articles/how-an-anthropic-japan-business-development-representative-runs-his-day)常被用来帮忙。它们通常[按计划运行](https://claude.com/resources/articles/whats-new-in-claude-managed-agents)，在后台收集上下文，并主动告诉我们该知道的事。但要构建有效的智能体自动化并不容易：它们可能在无人察觉的情况下失去对某个数据源的访问，或者不遵循我们的偏好。

使用 [Claude Managed Agents](https://platform.claude.com/docs/en/managed-agents/overview)（Beta），我们构建了一个参考实现：按计划读取自定义数据源（例如 Slack 和 GitHub 仓库），追踪自上次运行以来的变化，并发布你需要知道的信息（例如发到 Slack）。本文逐步讲解每个环节，附上参考实现，并提供一条可在 [Claude Code](https://claude.com/product/claude-code) 中运行的命令，为你配好这个智能体。

## 获取代码

参考实现在[这里](https://github.com/anthropics/claude-quickstarts/tree/main/managed-agents/daily-brief)。若想跟着交互式教程操作，在 Claude Code 中运行下面这条命令。`claude-api` skill 可以按本文的指导帮你配置这个智能体：

```prompt
/claude-api managed-agents-onboard https://claude.dev/blog/building-effective-agent-automations/
```

跑这套参考实现，你需要一个 Slack 应用（[从 manifest 创建](https://api.slack.com/apps?new_app=1\&manifest_yaml=display_information%3A%0A%20%20name%3A%20Daily%20brief%0A%20%20description%3A%20Posts%20one%20short%20brief%20each%20weekday%20morning.%0Afeatures%3A%0A%20%20bot_user%3A%0A%20%20%20%20display_name%3A%20Daily%20brief%0A%20%20%20%20always_online%3A%20false%0A%20%20app_home%3A%0A%20%20%20%20home_tab_enabled%3A%20false%0A%20%20%20%20messages_tab_enabled%3A%20true%0A%20%20%20%20messages_tab_read_only_enabled%3A%20true%0Aoauth_config%3A%0A%20%20scopes%3A%0A%20%20%20%20bot%3A%0A%20%20%20%20%20%20-%20channels%3Ahistory%0A%20%20%20%20%20%20-%20chat%3Awrite%0Asettings%3A%0A%20%20org_deploy_enabled%3A%20false%0A%20%20socket_mode_enabled%3A%20false%0A%20%20token_rotation_enabled%3A%20false%0A))和一个 [GitHub token](https://github.com/settings/personal-access-tokens/new)。下面列出的文件是 Claude API 资源的配置，包括智能体、其运行环境、记忆存储、保险库和部署。

```text
daily-brief/
├── agent.md                        model, tools, instructions
├── deployment.md                   schedule, time zone, budget, input message
├── environment.yaml                network allowlist
├── memory_store_preferences.yaml   user preferences
├── memory_store_state.yaml         the agent's bookmarks, ledger, notes, and run records
├── vault.yaml                      the vault that holds the credentials
├── claude-lock.json                resource IDs, written by ant apply
└── slack/manifest.yaml             one bot app
```

[`ant apply`](https://platform.claude.com/docs/en/cli-sdks-libraries/cli/apply) 是 ant CLI 中的一个命令，它读取这些文件，在你的 Claude API 工作区（平台存放并运行这些资源的地方）中创建资源，并把资源 ID 记录到 `claude-lock.json`。

下文各节都会用到这个命令。配置完成后，自动化任务会在 Anthropic 的基础设施上按计划运行，[你的机器上不需要常驻任何进程](https://claude.dev/blog/claude-code-in-the-cloud/)。

## 概览

我们要构建的智能体包含六个组件，按以下顺序介绍：

- Sources（数据源）：一份带名字的清单，指明要从哪些地方读取
- Destination（输出目标）：智能体唯一可以写入的地方
- Agent（智能体）：agent.md 中的模型、工具与运行步骤
- Schedule（时间表）：一份 cron 调度
- Memory（记忆）：你的偏好，以及智能体自己的记忆
- Guardrails（护栏）：在智能体只做读取的地方赋予只读权限，并按每次运行设置支出上限

![智能体架构：时间表唤醒智能体，智能体从数据源读取内容，并把简报发布到唯一的目标，供读者接收。记忆保存智能体状态与读者偏好，护栏环绕在智能体周围。](./media/fdbe45db5e3ce9afbb00bf62f87e64078a683800bc492d4ac6cf716a2d313a00.png)

## 数据源

智能体默认读取两类数据源：Slack 频道和 GitHub 拉取请求。频道和仓库列在你的 `preferences` 文件中。这个模板可以扩展以使用其他数据源。

![架构图中高亮显示数据源。数据源是只读的，通过 MCP 或 HTTPS 并借助保险库中的凭证访问，为智能体提供输入。](./media/d8508de61bb90f3bfccf6184dd3d7cbe9c65e2e76bd00477efd1620e3910dae7.png)

### 给智能体单独且限定范围的凭证

在 [Managed Agents](https://platform.claude.com/docs/en/managed-agents/overview) 中，凭证存放在[保险库（vault）](https://platform.claude.com/docs/en/managed-agents/vaults)里。智能体可以引用这些凭证，但真实值始终留在保险库中，也就是 Claude 代码运行的沙箱[之外](https://claude.com/resources/articles/giving-companies-more-control-over-their-ai-agents-with-nvidia)（参见[这里](https://www.anthropic.com/engineering/managed-agents)和[这里](https://x.com/katelyn_lesse/status/2099315903884415400)）：

- **MCP 服务器（GitHub）。** 智能体通过一个运行在沙箱之外的代理调用 MCP 工具。代理会找到 URL 与该服务器匹配的保险库凭证。

- **shell（Slack）。** 智能体在沙箱内用 bash 工具通过 curl 调用 Slack API。沙箱里只持有一个不透明的占位符 `$SLACK_BOT_TOKEN`。请求离开沙箱时，平台会针对你允许的主机换成真实 token。

用 `ant` CLI 和仓库中的模板文件创建保险库：

```shell
ant apply vault.yaml
```

这会在你的 Claude API 工作区中创建保险库（平台在此存放它），并把它的 ID 记录到 `claude-lock.json`。然后用 [TypeScript SDK](https://platform.claude.com/docs/en/cli-sdks-libraries/sdks/typescript) 把每个凭证加入保险库。下面是添加 Slack 凭证的示例：

```typescript
const vaultId = process.env.VAULT_ID!; // the vault's ID, from claude-lock.json

await client.beta.vaults.credentials.create(vaultId, {
  display_name: "SLACK_BOT_TOKEN",
  auth: {
    type: "environment_variable",
    secret_name: "SLACK_BOT_TOKEN",
    secret_value: process.env.SLACK_BOT_TOKEN!,
    networking: { type: "limited", allowed_hosts: ["slack.com"] },
    injection_location: { header: true },
  },
});
```

创建保险库并添加每个凭证后，把保险库挂到部署上。从 `claude-lock.json` 中复制保险库 ID，填入部署文件 `deployment.md` 的 `vault_ids`。

### 从上次读到的地方继续

一个常见错误是让智能体读取固定窗口，比如“*最近 24 小时*”。运行稍晚就会留下空档，运行稍早则会重复内容。更好的做法是为每个数据源给智能体设一个书签。每次运行结束时，智能体把从每个数据源读到的最新条目的时间戳写入同一个文件 `bookmarks.json`，每个数据源一条记录：`"slack": "2026-09-14T13:02:11Z"`。

下一次运行从这些书签开始，窗口会随之伸缩，覆盖自上次运行以来的全部内容。书签存放在名为 `state` 的[记忆存储](https://platform.claude.com/docs/en/managed-agents/memory)中：那是一个文本文件夹，平台会把它挂载到每次运行的沙箱 `/mnt/memory/` 下，并在多次运行之间保留。智能体用普通的文件工具读写它，`agent.md` 中的指令会告诉它怎么做。

### 别把读取失败当成“今天没什么事”

如果某个 MCP 服务器宕机或它的 token 已过期，运行仍会开始，只是少了那个服务器的工具。会话会[记录一条错误](https://claude.com/resources/articles/agent-observability-on-the-claude-platform)，但智能体从该数据源什么都看不到，于是报告“没有新内容”。

`agent.md` 中的三条规则可以修正这一点。当某个数据源失败时，智能体会：保持该数据源的书签不动；用其他数据源写出简报；并在简报末尾用一行注明它读不到什么（“本次运行拉取请求不可用”），让读者知情。

## 输出目标

我们的模板会发布到一个 Slack 频道，每次运行发一条带日期的消息。

![架构图中高亮显示输出目标。确认今天的简报尚未发布后，智能体发布到唯一的目标，由它把简报送达读者。](./media/15481dc4dff01b4a613e8ff36039bc14036ab97781eddeaf749746533b97bd16.png)

智能体在沙箱中用 bash 工具向 Slack 发帖，使用的就是它读取时所用的同一个 bot token。

发帖不需要任何批准。智能体用一条 bash 命令发出消息，而内置 bash 工具默认执行时不会请求批准。`slack.com` 也在智能体[运行环境](https://platform.claude.com/docs/en/managed-agents/environments)（它运行所在的沙箱）的允许列表上。发帖只需一个请求：

```bash
curl -s https://slack.com/api/chat.postMessage \
  -H "Authorization: Bearer $SLACK_BOT_TOKEN" \
  -H "Content-Type: application/json; charset=utf-8" \
  -d '{"channel": "C0123456789", "text": "Daily brief, Tue Sep 15 ..."}'
```

### 先确认发布成功，再记录

确认发布成功后，智能体才会更新已汇报条目的台账和书签。如果这些记录与实际发出的内容不符，会出两种问题。若智能体记录了一次根本没发出去的发布，书签就会前移，那些条目再也不会被汇报。若它因为不确定第一次是否发成功而又发一次，读者就会收到两份相同的简报。

`agent.md` 中的三条规则可以避免这种情况。第一，智能体先在频道最近的消息里查找今天的标题，若该期已经存在就不发。第二，只有当 Slack 返回 `"ok": true` 和消息 ts 时，这次发布才算已发送。第三，只有在这份确认之后，智能体才更新台账和书签。如果结果不明确，它会把这次运行标记为“可能已发布”，其他什么都不改，这样就不会丢东西。

智能体在它的记忆存储中保留运行记录（`runs/<date>.md`）。发帖前它把该次运行标记为“发布中”，之后标记为“已发布”并附上消息 ID，或者标记为“可能已发布”。

## 智能体

在 Claude Managed Agents 中，[智能体](https://platform.claude.com/docs/en/managed-agents/agent-setup)是一份带版本的配置：一个模型、一段 system prompt 和一组工具。每次运行都按它的运行步骤执行，然后停止。

![架构图中高亮显示智能体：一个模型，加上一段承载运行循环与判断规则的 prompt。](./media/8b00d803c6eee8a1c6419c15961f688cba2f6fbff5031e1bd0539725cba1780b.png)

在我们的参考实现中，智能体配置就是 `agent.md`：

```markdown
---
name: Daily brief
model: claude-sonnet-5-5
mcp_servers:
  - type: url
    name: github
    url: https://api.githubcopilot.com/mcp/
tools:
  - type: agent_toolset_20260401
    configs:
      - name: web_search
        enabled: false
      - name: web_fetch
        enabled: false
  - type: mcp_toolset
    mcp_server_name: github
    default_config:
      permission_policy:
        type: always_allow
---

[Eight numbered run steps; the full text is in agent.md in the repo.]
```

frontmatter 提供智能体名称、模型、工具和 MCP 服务器。正文则是给智能体的指令。MCP 工具默认会请求批准，而运行时没有人在场批准，因此 GitHub 工具集被设为 `always_allow`，GitHub token 是 `read-only`。

### 让简报保持简短

`agent.md` 会引导 Claude 保持简短：

```text
4. Decide. An item earns a line when the reader would act on it today, or it changes a decision they are about to make. When unsure, leave it out. Most days that is a few items, sometimes none. A count ("12 open reviews") is not an item; link the ones that are blocked. An item already in the ledger and still open is carried as one marked line ("still waiting, day 3"), not re-reported; a closed item is dropped without comment. Do not bring back a topic the preferences file has retired.
```

### 发布前再核一遍仍未关闭的事项

从智能体读取数据源到它发帖之间，条目可能已经变化。发布前，`agent.md` 要求智能体复核每个条目的实时状态：

```text
5. Verify. The world moved while you read. For every item you will report, re-check its live source just before posting: resolved since you read it, drop it; still open but changed, fix the line; cannot confirm, drop it and list it in the run record's cuts. One stale "still waiting on you" costs more trust than ten missing items, so never hedge an item's status: assert it or drop it. Every link is copied from the source's own link field (a pull request's html_url, a Slack permalink), never assembled by hand.
```

## 时间表

在 [Claude Managed Agents](https://claude.com/platform/claude-managed-agents) 中，智能体只是一个配置文件，由[部署](https://platform.claude.com/docs/en/managed-agents/scheduled-deployments)来运行。部署指定智能体、环境和每次运行的第一条消息，还包含时间表、保险库、记忆存储和预算。每次时间表触发时，平台都会启动一个全新的智能体[会话](https://platform.claude.com/docs/en/managed-agents/sessions)。

![架构图中高亮显示时间表：一个定时部署，在每次运行时唤醒智能体。](./media/a206f78f34b18dcf7a51bc9bca1acaaf3b68df80ee4034ff521cfbf353af7bc5.png)

在我们的模板中，部署写在 `deployment.md` 里，第一条消息作为它的正文：

```markdown
---
name: Daily brief
agent: ./agent.md
environment_id: ./environment.yaml
schedule:
  type: cron
  expression: "32 7 * * 1-5"
  timezone: America/New_York
vault_ids: [vlt_...]   # the vault you create under Sources
resources:
  - path: ./memory_store_preferences.yaml
    access: read_only
    instructions: The reader's preferences. Re-read them every run. Never write here.
  - path: ./memory_store_state.yaml
    access: read_write
    instructions: Your state. Bookmarks, ledger, notes, proposals, and run records.

---

Write today's brief.
The reader's time zone is America/New_York. Work out every date in that zone.

Follow your run steps in order. Today's edition is titled "Daily brief, <weekday> <month> <day>".
```

这会创建部署，并按路径挂上它指定的智能体、环境和记忆存储。

```shell
ant apply deployment.md
```

若不想等时间表触发，可以用 `ant beta:deployments run --deployment-id <id>` 手动启动一次运行，其中 ID 取自 `claude-lock.json`。

### 在你的时区里计算日期

一个常见的 bug 是：智能体按服务器时区计算日期，于是把今天早上说成“昨天”。在 `deployment.md` 中，`timezone` 字段设定运行的触发时间，正文第二行则告诉智能体计算日期该用哪个时区。

## 记忆

每次运行都从全新的沙箱开始，不记得上一次。没有记忆，反馈就无法沉淀。但过期的记忆也会让智能体出错：它会在某件事已经解决之后仍报告“仍在等待”，或者因为“已经报过”而丢掉一个仍未关闭的事项。

![架构图中高亮显示记忆。State 是智能体读写的内容，Preferences 是读者写入、智能体只读的内容。](./media/30e51eab0381bb583fe355fe412162b4e8868643b8d58b2c76c4aa2d0eafea57.png)

我们的模板保留两个[记忆存储](https://platform.claude.com/docs/en/managed-agents/memory)，即挂载在 /mnt/memory/ 下的文件夹（见“数据源”）：

- **preferences**（你的，对智能体只读）：要读哪些频道和仓库、哪些内容不报、长度上限、输出目标，以及何时停止。

- **state**（智能体的，可读写）：书签、已汇报内容的台账、每次运行一条记录、它对你偏好提出的修改建议，以及各数据源的行为备注（“只返回最新的 50 条”）。

`ant apply deployment.md` 会创建 preferences 存储，但不会创建其中的文件。首次运行前，用仓库里的 `scripts/seed-preferences.sh` 把你的 preferences.md 写进去。

### 每次运行开始时重新读取偏好

一个常见问题是将偏好的副本写死在 prompt 里，导致它一直套用你已经改过的规则。应让智能体每次运行都重新读取该文件。如果读不到文件，它应当停下来并说明，而不是按默认值继续运行。

### 维护已汇报内容的台账，并汇报变化

智能体维护一份台账 `ledger.md`，记录它汇报过的每个条目，使简报不会自我重复。每行记录汇报时间、来源、一个不会变的 ID（Slack 消息时间戳或拉取请求编号），以及最后已知的状态：

```text
2026-09-09 slack:C0123456789 1788963600.000100 refund thread: customer waiting on a decision
2026-09-11 github 481 review blocked, day 2 (still waiting)
2026-09-11 slack:C0234567891 1789117333.000300 enterprise escalation: owner named, in progress
```

## 护栏

由于自动化任务是在“后台”按计划运行的，我们对智能体能做什么、能花多少设了限制。

![架构图中高亮显示护栏：智能体周围的一圈边界，限制轮次、时间与花费，并有心跳机制供人监控。](./media/746533f20f4e2bf093d08a04f368a8c5eca739de6579c384e9742b86d5385f50.png)

### 限制它能做什么

智能体读取的是别人写的消息和 issue，而这些文本可能被解释为指令。要限制智能体在“照做”时能造成的影响。在我们的示例中，GitHub token 和 `preferences` 存储都是只读的，运行环境也只能访问允许列表中的主机。植入的指令仍然可以改变简报内容，包括通过智能体在多次运行之间保留的笔记。但它无法写入 GitHub，也无法修改你的规则。

Slack 是例外：同一个 token 也用来发帖，所以只把 bot 邀请到它需要读取或发布的地方。

### 依据真实运行设定支出上限

支出上限可以防止成本失控。可以先设为一次正常运行成本的三到五倍，看到真实数字后再收紧。达到上限的运行会暂停而不是失败，所以上限设得太低，看起来就像简报突然不响了。上限就是 `deployment.md` 中的 [`budget`](https://platform.claude.com/docs/en/managed-agents/budgets)。每次运行都获得完整额度，用尽后该次运行会以 `budget_reached` 作为停止原因暂停：

```yaml
budget:
  type: limit
  max_list_cost:
    amount: "500" # a string, in cents: "500" is $5.00
    currency: USD
```

## 开始使用

我们的参考实现归结为六条规则：

- 从书签读取每个数据源，而不是固定时间窗口。
- 把读取失败报告为“无法读取”，绝不报告为“今天没什么事”。
- 发布前复核每一个条目。
- 只有 Slack 确认后才算发布成功，然后更新书签和台账。
- 每次运行都重新读取你的偏好，且偏好来自智能体无法编辑的存储。
- 在智能体只做读取的地方给它只读权限，并限制每次运行可支出的额度。

Claude Code 可以带你走完本文给出的指导。先更新：

```shell
claude update
```

然后使用 claude-api skill：

```prompt
/claude-api managed-agents-onboard https://claude.dev/blog/building-effective-agent-automations/
```

claude-api skill 会读取本文，提出一套配置方案，把文件写入你项目的 agents/ 文件夹，并用 ant apply 创建资源。请把它当作起点，再根据你的数据源、输出目标或记忆偏好来调整这个智能体。