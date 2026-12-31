# 7 — 🧩 More Mechanisms

Short definitions of other concepts that you will meet. Each one says when it is useful.

## 📊 Summary

| Mechanism | Problem it solves | Priority for you |
|---|---|:---:|
| 📚 Skills | Repeating the same procedure | 🔴 High |
| 🧠 Context engineering | Too much, or the wrong, information | 🔴 High |
| 🪝 Hooks | Something must *always* happen | 🟡 Medium |
| 💾 Memory | It forgets between sessions | 🟡 Medium |
| 🗜️ Compaction | The window fills up | 🟡 Medium |
| 🛡️ Guardrails and sandbox | Preventing damage | 🔴 High |
| 🧾 Structured outputs | A program reads the answer | 🟡 If you program |
| 🔭 Observability | Not knowing what the agent did | 🟡 For teams |
| 🤝 A2A and ACP | Connecting agents or editors | ⚪ Low at first |

## 📚 Agent Skills

A folder with a `SKILL.md` file: a name, a description, and instructions, plus optional scripts and
references. It is an **open format** used by several agents [1].

It uses **progressive disclosure** [1]:

```mermaid
flowchart LR
    A["1. Discovery<br/>name + description"] --> B["2. Activation<br/>full SKILL.md"] --> C["3. Execution<br/>scripts and references"]
```

```markdown
---
name: release-notes
description: Writes release notes from Git history. Use when the user asks for a changelog or a release.
---
1. List the commits since the last tag.
2. Group them: new, fixed, breaking.
3. Show a draft and wait for approval.
```

**Skill or MCP?** A skill teaches *how* to do something. MCP gives *access* to something. They work well together.

## 🧠 Context engineering

The step after prompt engineering: choosing *all* the information the model sees (rules, tools, history, data),
not only the words of the request [2]. See [Context and performance](../../2-harness/2.1-theory/5-context-performance.md).

## 🪝 Hooks

Commands that the harness runs at fixed moments: before a tool, after an edit, at the end. They do not depend
on the model remembering. Example: format each edited file.

## 💾 Memory and 🗜️ compaction

| | Memory | Compaction |
|---|---|---|
| Lasts | Between sessions | Within a session |
| How | Files or a database | Summarizes the history |
| Risk | Keeping something false or old | Losing a detail |

## 🛡️ Guardrails and sandbox

- **Guardrail:** checks an input, action, or output, and can stop it.
- **Sandbox:** isolates execution to limit the damage.

See [Permissions and security](../../2-harness/2.1-theory/4-permissions-security.md).

## 🧾 Structured outputs

They make the answer follow a schema, normally JSON. This guarantees the **shape**, not the **truth**: a valid
JSON can contain a false value.

## 🔭 Observability

Recording steps, tools, cost, and errors, in order to diagnose. Be careful: the records may contain private data.

## 🤝 Communication protocols

| Protocol | Connects | Example |
|---|---|---|
| **MCP** | Agent ↔ tools and data | OpenCode ↔ database |
| **A2A** | Agent ↔ agent, between different systems [3] | Purchasing agent ↔ supplier's agent |
| **ACP** (Agent Client Protocol) | Editor ↔ agent [4] | Zed ↔ Crush |

## 📚 Sources

1. [Agent Skills](https://agentskills.io/home)
2. Anthropic — [Effective context engineering](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)
3. [A2A Protocol](https://a2a-protocol.org/latest/)
4. Crush — [README, ACP section](https://github.com/charmbracelet/crush)

➡️ Next: [Practice](../3.2-practice/1-exercises.md)
