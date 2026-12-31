# 1 — 🔌 Integrations

## 📌 Idea

A harness can connect to other systems in two directions:

- **Input:** the agent *reads or uses* a system: tickets, documentation, metrics.
- **Output:** the harness *reports* what it does: logs, alerts, costs.

> 💡 The output is the safer place to start: it gives visibility without giving the agent more power.

## 🧰 Ways to connect

| Method | Direction | Good for | ⚠️ Consider |
|---|---|---|---|
| **OpenTelemetry** (OTel) | Output | Metrics and events, with an open standard | May include sensitive data |
| **Hooks and plugins** | Both | Blocking or recording an action at the moment | They run code on your machine |
| **MCP** | Input | Giving the agent access to a system | Each server is new attack surface |
| **Command line** | Input | Simple tasks with tools you already have | Uses *your* credentials |
| **CI/CD** | Both | Automatic checks and controlled delivery | Protect its secrets |
| **Webhooks** | Output | Notices to a chat or a ticket | Do not send code or data |

## 🛠️ What each harness offers

| Harness | OpenTelemetry | Control of each action |
|---|---|---|
| **Claude Code** | ✅ Metrics, events, and traces (beta); off by default [1] | Hooks |
| **Codex** | ✅ `[otel]` section; off by default [2] | Hooks, and `notify` when a turn ends |
| **OpenCode** | Not found in the pages reviewed | Server plugins with hooks [3] |
| **Pi** | Not found in the pages reviewed | Extensions: `tool_call` can block or change an action [4] |

If a harness has no OTel, a small plugin can write the same basic events to a local file.

## 🔗 Useful integrations

| Integration | What for | Minimum permission |
|---|---|---|
| 📊 Monitoring | Ask "what failed last night?" | **Read** only |
| 🎫 Tickets | Read the task, propose a comment | Read; writing with approval |
| 🔀 Git server | Open pull requests | Branches yes; main branch no |
| 🛡️ Vulnerability scanner | Prioritize and propose the fix | Read only |
| 🔔 Alerts | Tell a person | Send to **one** channel |
| 🚀 Production | — | **None** for the agent |

> ⚠️ **Logs are untrusted content.** An attacker can write instructions in a form or in a *user agent*, and these end
> up in your logs. If an agent reads them and can also act, that is a way in. Give the agent that investigates **read
> only access**.

## 📚 Sources

1. Claude Code — [Monitoring usage](https://code.claude.com/docs/en/monitoring-usage)
2. Codex — [Advanced configuration](https://developers.openai.com/codex/config-advanced)
3. OpenCode — [Build plugins](https://opencode.ai/docs/build/plugins/)
4. Pi — [Extensions](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/extensions.md)

➡️ Next: [Monitoring and awareness](2-monitoring-awareness.md)
