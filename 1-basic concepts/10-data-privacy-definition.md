# 10 — 🔒 Data Privacy

> 📖 Brief definition — related: [Permissions and security](../2-harness/2.1-theory/4-permissions-security.md)
> and the [local-models profile](../2-harness/2.2-practice/2.2.1-profiles/profile-local-models.md).
> To apply it: [Data privacy layer](../2-harness/2.2-practice/5-data-privacy-layer.md).

## 📌 Definition

**Data privacy** here means deciding **what information leaves your machine**, who receives it, how long
they keep it, and whether they can use it to train models.

🏠 **Everyday example:** sending a document to an external translator. Before you send it, you ask who will
read it, whether they keep a copy, and whether you are allowed to share it.

> 💡 **In one sentence:** if the agent can read it, assume it can reach the provider.

## 📡 What leaves your machine

```mermaid
flowchart LR
    A["💻 Your machine<br/>prompts, files read,<br/>command output"] --> B["🛠️ Local harness"]
    B --> C["☁️ Model provider"]
    B --> D["🔌 MCP servers<br/>and websites"]
    B -.-> E["🏠 Local model<br/>stays on your machine"]
```

- ⚠️ A **local harness** is not a **local model**. The harness runs on your machine, but the prompts and the
  files it reads go to the provider.
- 🔌 Each external MCP server is **another recipient**, with its own policy.
- 💾 There may also be copies **on your disk**. Claude Code, for example, keeps session transcripts in
  plain text for 30 days by default [1].

## 🏢 What the provider does with it

It depends on the **type of account**, not only on the company. As of 2026-12-31:

| Account | 🎓 Used for training? | 🕐 Standard retention |
|---|---|---|
| **Anthropic — consumer** (Free, Pro, Max, Ultra) | Only if the setting is on | 30 days; 5 years if it is on [1] |
| **Anthropic — commercial** (Team, Enterprise, API) | No, unless the customer opts in | 30 days [1] |
| **OpenAI — API** | No, unless you opt in | Abuse logs: up to 30 days; some features keep data until you delete it [2] |

> ⚠️ This is a summary with exceptions, and it expires. Check the current policy of **your** plan before you
> send anything sensitive. If you use the agent for work, your company's policy comes first.

## 🚦 What can I send?

| Level | 📝 Examples | ✅ What to do |
|---|---|---|
| 🟢 <span style="color:green">**Public**</span> | Open source code, public documentation | Send it |
| 🟡 <span style="color:goldenrod">**Internal**</span> | Company code, internal processes | Only with an approved tool and account |
| 🟠 <span style="color:darkorange">**Personal or confidential**</span> | Customer data, contracts, health data | Anonymize it, or don't send it without authorization |
| 🔴 <span style="color:red">**Secrets**</span> | Passwords, API keys, tokens, certificates | **Never** |

*This classification is a practical starting point of this guide, not legal advice.*

## 🛠️ How to protect yourself

- 🔑 Keep secrets **outside** the project folder, and block reading `.env` with permissions.
- 🎭 Replace real data with made-up data: `Ana Pérez` → `Customer A`.
- ✂️ Before you paste a log, look for tokens, emails, and internal addresses.
- ⚙️ Review the training setting of your account, and turn off the telemetry you don't need.
- 🏠 For data that cannot leave, use a **local model** and no external tools.

> 🚨 **Did you paste a secret by mistake?** Deleting the message is not enough: **revoke it and create a new
> one**, then check whether it was used.

## 🧪 Try it

1. Find the training setting of your account. Is it on or off?
2. List the files in your project that the agent should never read.
3. Check that they are blocked by a **permission**, not only by a sentence in `AGENTS.md`.

## 🌉 Next

🎉 You have finished the basic concepts. Continue with [2 — Harness](../2-harness/README.md).

---

### 📚 Sources

1. Claude Code — [Data usage](https://code.claude.com/docs/en/data-usage)
2. OpenAI — [Data controls in the OpenAI platform](https://developers.openai.com/api/docs/guides/your-data)

---
*🗓️ Consolidated: 2026-12-31.*
