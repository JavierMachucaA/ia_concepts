# 2 — 👁️ Monitoring and Awareness

## 📌 Definitions

- 📊 **Monitoring:** collecting signals and receiving alerts.
- 👁️ **Awareness:** understanding what those signals mean, and knowing what to do. It applies to **systems** and to
  **people**.

🏠 **Everyday example:** cameras are monitoring. Knowing who normally comes in, and noticing somebody strange, is
awareness.

## 🧭 Four questions you should be able to answer

| Question | Where the answer is |
|---|---|
| 1. What agents, models, and MCP servers do we use? | Inventory |
| 2. What did they do yesterday, and with what permission? | Harness telemetry |
| 3. Which bots visit my product, and what do they look for? | Web and API logs |
| 4. Who receives the alert, and what do they do? | [Playbook](../7.2-practice/3-incident-playbook.md) |

If you cannot answer the first one, start there: **you cannot protect what you do not know you have.**

## 🏠 Signals from my agents

| Signal | Possible problem |
|---|---|
| Permission denied many times | The agent is confused, or is following external instructions |
| Reading `.env`, keys, or folders outside the project | Possible leak |
| Connection to a new domain | Data going out |
| A new MCP server, skill, or hook | Supply chain |
| Tokens or cost much higher than usual | A loop, or a stolen key |
| Activity at an unusual time | Automation out of control, or another person |
| Changes in `AGENTS.md`, hooks, or CI | An attempt to **remain** in the system |

## 🌍 Signals in my product

| Signal | Possible problem |
|---|---|
| Many requests per second, in a logical order | Automated exploration |
| Many 401, 403, and 404 errors | Searching for routes or permissions |
| IDs tested in sequence | Looking for data of other users |
| Many logins with few successes | Stolen passwords |
| Perfect use, but at inhuman speed | An agent operating the product |
| Text such as "ignore your instructions" | An attack on **your** AI |
| Somebody uses a [honeytoken](4-defense-layers.md) | 🚨 Almost certainly an intrusion |

## 🔐 Monitoring without creating another leak

Telemetry can contain what you want to protect.

- Claude Code does **not** export the text of prompts or the content of tools by default. Each one is enabled separately.
  It **does** include the user's email when it is available [1].
- Codex hides prompts unless you enable `log_user_prompt` [2].
- An OpenTelemetry Collector can delete or mask fields **before** they are stored [3].

**Rule:** start with names, times, and results. Add content only if an investigation needs it, for a limited time.
Tell the team what is recorded: the objective is to protect, not to watch people.

## 📏 Good alerts

An alert is useful if it has an **owner**, an **action**, and **few false positives**. Start with five:

1. A honeytoken was used.
2. An agent tried to read a secret.
3. The daily cost is more than 3 times the average.
4. Failed logins are far above normal.
5. A new integration appeared without approval.

*The thresholds are a starting point of this guide: adjust them with your data.*

## 📚 Sources

1. Claude Code — [Monitoring usage](https://code.claude.com/docs/en/monitoring-usage)
2. Codex — [Advanced configuration](https://developers.openai.com/codex/config-advanced)
3. OpenTelemetry — [Redaction processor](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/main/processor/redactionprocessor)

➡️ Next: [Threats from AI](3-ai-threats.md)
