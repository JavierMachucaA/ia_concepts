# 7 — 🪟 Context Window

> 📖 Brief definition — the detail lives in [Context and performance](../2-harness/2.1-theory/5-context-performance.md).

## 📌 Definition

The **context window** is all the text a model can use when it generates a response, **including the
response itself** [1]. It is measured in **tokens** (pieces of text). Think of it as the model's
*working memory*, different from what it learned during training.

🏠 **Everyday example:** a desk. The training is the library the model studied years ago; the context
window is what fits on the desk right now. If a paper is not on the desk, the model cannot read it.

> 💡 **In one sentence:** the model only knows what it learned in training plus what is in the window.

## 🧮 What takes up space

| Source | 📝 Example |
|---|---|
| 📄 **Instructions** | System prompt, `AGENTS.md` / `CLAUDE.md` ([point 5](5-agent-configuration-definition.md)) |
| 🔧 **Tool definitions** | Built-in tools, MCP servers |
| 💬 **History** | Every previous message, yours and the model's |
| 📂 **Tool results** | Files read, command output, web pages |
| 🤖 **The new answer** | Including the model's reasoning, if it has any |

The history **accumulates**: each turn becomes part of the input of the next one.

```mermaid
flowchart LR
    A["Turn 1<br/>question + answer"] --> B["Turn 2<br/>turn 1 + question + answer"] --> C["Turn 3<br/>turns 1 and 2 + question + answer"] --> D["⚠️ Window almost full"]
```

## ⚠️ Why it matters

There are two different problems:

| Problem | 🔍 What happens | 🕐 When |
|---|---|---|
| 🌫️ <span style="color:darkorange">**Context rot**</span> | Accuracy and recall get worse as tokens grow [1] | Gradually, **before** the window is full |
| 🧱 <span style="color:red">**Overflow**</span> | The request is rejected, the answer is cut off, or the harness summarizes the history | At the limit |

> 🎯 A bigger window is not automatically better. What matters is **what** you put in it.

## 🛠️ What to do

- 🆕 **New topic = new session.**
- 🔍 Ask the agent to **search first** and read only the part it needs.
- ✂️ Paste the relevant lines of a log, not the whole log.
- 📝 Save decisions to a file (`plan.md`). A file survives; a chat message may be summarized or lost.
- 👶 Send noisy work to a **subagent** ([point 8](8-skills-subagents-definition.md)).

## 🧪 Try it

1. Open a new session and check the context usage (in Claude Code: `/context`).
2. Ask the agent to read one long file, then check again.
3. **Compare:** how much did a single file take? What was already loaded before you typed anything?

## 🌉 Next

➡️ [8 — Skills and Subagents](8-skills-subagents-definition.md)

---

### 📚 Sources

1. Anthropic — [Context windows](https://platform.claude.com/docs/en/build-with-claude/context-windows)
2. Anthropic — [Effective context engineering for AI agents](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)

---
*🗓️ Consolidated: 2026-12-31.*
