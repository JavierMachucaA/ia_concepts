# 9 — 💰 Cost and Security

> 📖 Brief definition — the detail lives in [Caching and tokens](../3-mechanisms/3.1-theory/6-caching-tokens.md)
> and [Permissions and security](../2-harness/2.1-theory/4-permissions-security.md).

## 📌 Definitions

- 🪙 **Cost:** what you pay for the **tokens** the model reads (input) and writes (output). With an API you
  pay per token; with a subscription, tokens use up your plan limits.
- 🔐 **Security:** controlling what the agent can **read, write, and execute**.

They go together because both answer the same question: *how much do I let the agent do without looking?*

> 💡 **In one sentence:** cost limits what the agent *spends*; security limits what it can *break*.

## 💰 Cost: why an agent spends more than a chat

An agent works in a loop ([point 4](4-agents-definition.md)), and **each step sends the whole conversation
again**.

**Example:** a task of 10 steps, where each step adds 2,000 tokens.

| Starting context | 🧮 Total input | Result |
|---|---|---:|
| 🔴 20,000 tokens | `20,000 × 10 + 2,000 × (0+1+…+9)` | **290,000** |
| 🟢 5,000 tokens | `5,000 × 10 + 2,000 × (0+1+…+9)` | **140,000** |

Same task, about half the input. *Simplified: prompt caching lowers the **price** of repeated text, but not
the amount the model reads.*

**What helps most:**

1. 🆕 Start a new session when you change topic.
2. 🎯 Give specific requests: "validate the email in `login.ts`", not "improve the project".
3. 🧠 Use a lighter model for simple tasks.
4. ✋ Stop the agent early if it goes in the wrong direction.

> ⚠️ The goal is not to spend less; it is to spend less **per correct result**.

## 🔐 Security: least privilege

Give the agent **only the access the task needs**, and add more when there is a reason.

| Level | 📝 Actions | 🚦 Suggested setting |
|---|---|---|
| 🟢 <span style="color:green">**Low risk**</span> | Read code, `git status` | Allow |
| 🟡 <span style="color:goldenrod">**Can be undone**</span> | Edit project files, run tests | Allow or ask |
| 🟠 <span style="color:darkorange">**Leaves the project**</span> | Install packages, use the network | Ask |
| 🔴 <span style="color:red">**Hard to undo**</span> | `git push`, deploy, delete data | Deny or ask |

Two ideas to remember:

- 📄 **A rule in `AGENTS.md` is a request; a permission is a lock.** Use permissions for what must never happen.
- 🎣 **Prompt injection:** a web page or a file can contain hidden instructions, and the agent may obey them.
  Be careful when it has private data, untrusted content, and internet access at the same time.

## ✅ Quick checklist

- [ ] The project is in Git, with no pending changes, before the agent starts.
- [ ] Destructive commands are set to *ask* or *deny*.
- [ ] I read a command before approving it.
- [ ] I have a spending limit or I check usage regularly.

## 🧪 Try it

1. Look at the usage of your last session (in Claude Code: `/usage`).
2. Find the permissions of your harness and list what is allowed **without asking**.
3. **Decide:** is there anything on that list that you could not undo?

## 🌉 Next

➡️ [10 — Data Privacy](10-data-privacy-definition.md)

---

### 📚 Sources

- Claude Code — [Manage costs effectively](https://code.claude.com/docs/en/costs)
- Claude Code — [Permissions](https://code.claude.com/docs/en/permissions)
- OpenCode — [Permissions](https://opencode.ai/docs/permissions/)

---
*🗓️ Consolidated: 2026-12-31.*
