# 1 — 🧠 Basic Concepts of AI, LLMs and Harnesses

> 📌 A starting point for people with no prior knowledge of AI, agents, or harnesses.

## 📁 Files

| # | 🗂️ Topic | 📄 File |
|---|---------|---------|
| 1 | 🤖 What is an LLM | [1-llm-definition.md](1-llm-definition.md) |
| 2 | ✍️ Prompting | [2-prompting-definition.md](2-prompting-definition.md) |
| 3 | 👻 Hallucinations and Limitations | [3-hallucinations-definition.md](3-hallucinations-definition.md) |
| 4 | 🤖 AI Agents | [4-agents-definition.md](4-agents-definition.md) |
| 5 | ⚙️ Agent Configuration Files | [5-agent-configuration-definition.md](5-agent-configuration-definition.md) |
| 6 | 🛠️ Harness | [6-harness-definition.md](6-harness-definition.md) |
| 7 | 🪟 Context Window | [7-context-window-definition.md](7-context-window-definition.md) |
| 8 | 🧩 Skills and Subagents | [8-skills-subagents-definition.md](8-skills-subagents-definition.md) |
| 9 | 💰 Cost and Security | [9-cost-security-definition.md](9-cost-security-definition.md) |
| 10 | 🔒 Data Privacy | [10-data-privacy-definition.md](10-data-privacy-definition.md) |
| 📎 | Annex: stacks (original notes) | [anex-stacks.md](anex-stacks.md) |

## 🚀 Go deeper: modules

| Module | 🎯 What you learn |
|---|---|
| [2 — 🛠️ Harness](../2-harness/README.md) | Local harnesses, permissions, context, models, and 5 config profiles |
| [3 — ⚙️ Mechanisms](../3-mechanisms/README.md) | Agent loop, tools, MCP, RAG, evals, caching, and more |
| [4 — 📚 Stacks](../4-stacks/README.md) | pstack, gstack, mstack, Karpathy guidelines, tstack |
| [5 — 🏭 Software factory](../5-software-factory/README.md) | Autonomy levels, specs, orchestration, verification, and costs |
| [6 — 🏅 Best practices](../6-best-practices/README.md) | Evidence, glossary, practices by phase, and tool radar |
| [7 — 🛰️ Integrations and defense](../7-integrations-defense/README.md) | Monitoring, awareness, AI threats, and incident response |

## 1. 🤖 What is an LLM (Large Language Model)

- ✅ A model trained to predict the next **token** (piece of text) in a sequence.
- 🚫 It does **not** "think": it generates plausible text based on patterns learned during training.
- ⚖️ Distinction between **training** (learning phase, expensive) and **inference** (using the model).

## 2. ✍️ Prompting

- 📝 The instructions you give to the model.
- 📋 The context you paste **directly affects** the answer: be clear, specific, and structured.
- 💥 Bad prompt = bad output. Most problems start here.

## 3. 👻 Hallucinations and Limitations

- 🎭 The model can invent facts, citations, or code that looks correct but is not.
- 🔍 Always verify important information against reliable sources.
- 📅 It has a **knowledge cutoff**: it doesn't know recent events unless given context.

## 4. 🤖 AI Agents

- 🧠 An LLM **+ tools** (read files, run commands, search the web) in a loop:
  **act → observe → repeat**.
- ⚡ Difference with simple chat: an agent can take multiple steps autonomously to complete a task.

## 5. ⚙️ Agent Configuration Files (AGENTS.md / CLAUDE.md / .opencode)

- 📄 Persistent instructions the harness loads **automatically** — define rules once, no re-prompting.
- 🧅 Files **layer**: global → project root → subfolder (combined; avoid contradictions).
- 📏 Keep them **short (< 200 lines)**: long files reduce adherence.
- 🔒 Prose = guidance; **permissions/policies** = real enforcement.

## 6. 🛠️ Harness

- 🔗 The "harness" is the environment that **orchestrates** the agent.
- 🧰 It provides: permissions, sessions, file access, integration with the IDE/terminal.
- 💡 Key idea: the **model** is the brain, the **harness** is the body/tools around it.
- 📘 Example: OpenCode is the harness; the LLM is the provider behind it.

## 7. 🪟 Context Window

- 📦 The maximum amount of text a model can "keep in mind" at once (measured in **tokens**).
- ⚠️ If the context gets saturated, older or important information is lost.
- 🐍 Why it matters: long files, logs, or conversations can overflow it.

## 8. 🧩 Skills and Subagents

- 📚 **Skills**: reusable instruction sets loaded on demand (like specialized manuals).
- 👶 **Subagents**: child instances delegated a specific task, keeping the main thread clean and saving tokens.

## 9. 💰 Cost and Security

- 🪙 **Tokens** = units of text; usage translates directly into **cost** (API billing).
- 🔐 Agent permissions matter: what it can **read, write, and execute**.
- 🔑 Principle of least privilege: don't give full access without reviewing it.

## 10. 🔒 Data Privacy

- 🚪 Decide what information can be sent to the model/provider and what cannot.
- 🔑 Secrets, credentials, and confidential data should stay out of prompts.

---

## 🗺️ Suggested learning order

```mermaid
flowchart LR
    A[1 🤖 LLM] --> B[2 ✍️ Prompting] --> C[3 👻 Hallucinations]
    C --> D[4 🤖 AI Agents] --> E[6 🛠️ Harness] --> F[5 ⚙️ Config]
    F --> G[7 🪟 Context Window] --> H[8 🧩 Skills] --> I[9 💰 Cost] --> J[10 🔒 Privacy]
```

| Phase | 🎯 Topics |
|---|---|
| 🟢 <span style="color:green">**Base of use**</span> | 1 → 2 → 3 |
| 🔵 <span style="color:dodgerblue">**How an agent works**</span> | 4 → 5 → 6 |
| 🟣 <span style="color:mediumslateblue">**Practical complements**</span> | 7 → 8 → 9 → 10 |
