# 6 — 🛠️ Harness

> 📖 Brief definition — the full module lives in `../2-harness/` *(theory + practice)*.

## 📌 Definition

A **harness** ("arness" / orchestration layer) is the **environment that runs the agent**:
it connects the model to tools, files, permissions, and the terminal/IDE, and controls
the whole session lifecycle.

> 💡 **In one sentence:** the model is the 🧠 **engine**; the harness is the 🚗 **car** —
> you only get full performance when the car is well built and well configured.

## ⚙️ What it provides

| Component | 🎯 Purpose |
|---|---|
| 🔌 **Model connection** | Talks to the provider (Anthropic, OpenAI, local...) |
| 🔧 **Tools** | Shell, file edit, search, web — the agent's hands |
| 🔒 **Permissions** | What the agent may read / write / execute |
| 📄 **Instructions** | Loads `AGENTS.md`/`CLAUDE.md` automatically ([point 5](5-agent-configuration-definition.md)) |
| 🗂️ **Sessions & context** | Memory of the conversation, compaction, history |
| 🧩 **Subagents & skills** | Delegation and reusable instruction sets |

## 🗂️ Main local harnesses

| Harness | 🏢 Vendor | 📝 Notes |
|---|---|---|
| **OpenCode** | Open source | Multi-provider, highly configurable (`opencode.jsonc`) |
| **Claude Code** | Anthropic | CLI/IDE, `CLAUDE.md` + settings + hooks |
| **Codex** | OpenAI | CLI, `AGENTS.md` + `config.toml` |

> ☁️ Cloud-hosted agents are a different category — this course focuses on **local**
> harnesses running on your machine.

## ⚠️ Why it matters

- 🎯 A well configured harness = **the same model performs dramatically better**.
- 🛠️ It defines **budgets** (tokens, steps), **safety** (permissions), and **routing**
  (which model/agent for each task) — the three levers of performance.
- 🔁 You stop re-prompting rules: the config does it every session.

## 🌉 Next

📖 **Full module:** [2-harness](../2-harness/README.md) — `2.1-theory/` (concepts, landscape, performance) and
`2.2-practice/` (documented config profiles to evaluate per project, all local).

---

### 📚 Sources

- OpenCode docs — <https://opencode.ai/docs/config/>
- Claude Code docs — <https://code.claude.com/docs/en/memory>
- Codex docs — <https://developers.openai.com/codex/configuration>

---
*🗓️ Consolidated: 2026-12-31.*
