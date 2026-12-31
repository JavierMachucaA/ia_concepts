# 8 — 🧩 Skills and Subagents

> 📖 Brief definition — the detail lives in [More mechanisms](../3-mechanisms/3.1-theory/7-more-mechanisms.md).

## 📌 Definitions

- 📚 **Skill:** a reusable set of instructions that the agent loads **only when it needs it**. It is a
  folder with a `SKILL.md` file, plus optional scripts and references [1].
- 👶 **Subagent:** a separate agent that receives one task, works in **its own context window**, and
  returns only the result [2].

🏠 **Everyday example:** a skill is a **recipe** you take from the shelf when you need it. A subagent is an
**assistant** you send to the market: you don't see every shop they visited, only the bag they bring back.

> 💡 **In one sentence:** a skill adds *knowledge* to the agent; a subagent takes *work* away from it.

## ⚖️ Which one do I need?

| | 📚 Skill | 👶 Subagent |
|---|---|---|
| **Solves** | Repeating the same instructions | Noisy work that fills the context |
| **Where it runs** | Normally in your conversation | In a separate context |
| **What you see** | Every step | Only the final summary |
| **Example** | "How we write release notes" | "Find where login is validated in 300 files" |
| **Main risk** | A vague description: it never activates | A vague task: it returns something useless |

They can be combined: a subagent can also use skills.

```mermaid
flowchart TD
    A["❓ What is the problem?"] --> B["I repeat the same<br/>instructions"]
    A --> C["The task produces<br/>a lot of noise"]
    A --> D["It applies to<br/>every session"]
    B --> E["📚 Skill"]
    C --> F["👶 Subagent"]
    D --> G["📄 Rules file<br/>(point 5)"]
```

## ⚠️ Common mistakes

- 💰 **Thinking subagents are free.** They keep *your* context clean, but their own requests also consume
  tokens [2]. For a small task, doing it directly is usually cheaper.
- 🧽 **Forgetting that a subagent usually starts without your conversation.** Give it the goal, the paths,
  the limits, and the format of the answer.
- 📦 **Installing too many skills.** The name and description of each one take up context.
- 🔓 **Installing skills without reading them.** A skill can include scripts that run on your machine.

## 🧪 Try it

1. Write down an instruction you have repeated to the agent three times or more.
2. Turn it into a skill: name, *when to use it*, and 3–5 steps.
3. Open a new session and ask for the task **without naming the skill**.
4. **Compare:** did it activate? If not, improve the description, not the steps.

## 🌉 Next

➡️ [9 — Cost and Security](9-cost-security-definition.md)

---

### 📚 Sources

1. [Agent Skills](https://agentskills.io/home) — open format
2. Claude Code — [Subagents](https://code.claude.com/docs/en/sub-agents)

---
*🗓️ Consolidated: 2026-12-31.*
