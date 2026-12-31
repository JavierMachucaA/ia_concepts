# 6 — 🎚️ Models and Tuning

## 📌 Idea

You have two dials: **which model** and **how much effort** (reasoning). Using the maximum on both for
everything is slow and expensive. Using the minimum creates rework.

> 💰 Compare the **cost per finished task**, not the price per token. A cheap model that needs four
> attempts can cost more than a strong one that needs one.

## 🧭 Match the task to the tier

| Task | Tier | Effort | Why |
|---|---|---|---|
| Find files, summarize logs | 🟢 Light | Low | Easy to verify, high volume |
| Small, well-defined change | 🟢 / 🟡 | Low–medium | Tests catch mistakes |
| Normal feature | 🟡 Standard | Medium | Best balance for daily work |
| Unknown bug, architecture, security | 🔴 Strong | High | A wrong decision is expensive |
| Review of important work | 🔴 A *different* model | High | It has different blind spots |

Tiers are relative, and names change quickly. Examples at this date: Haiku / Sonnet / Opus and Fable
(Anthropic), or Luna / Sol / Astra (OpenAI).

## 🔬 How to tune

```mermaid
flowchart LR
    A["Start with the<br/>standard tier"] --> B["Run your 10 test tasks"]
    B --> C{"Quality OK?"}
    C -->|Yes| D["Try a lighter model<br/>or lower effort"] --> B
    C -->|No| E["Fix context first"] --> F{"Still failing?"}
    F -->|Yes| G["Raise effort,<br/>then the model"] --> B
    F -->|No| B
```

**Order matters:** fix the context, then raise effort, then change the model. A stronger model does not
know your project's rules either.

## ⚙️ Settings

| Goal | OpenCode | Claude Code | Codex |
|---|---|---|---|
| Default model | `model` | `model` | `model` |
| Effort | `#variant` in an agent's model | `effortLevel`, `maxEffortLevel` | `model_reasoning_effort` |
| Model per agent | `agents.<id>.model` | `model` in the agent file | `model` in the agent TOML |
| Backup model | — | `fallbackModel` | — |
| Default for subagents | Inherits from the parent | `CLAUDE_CODE_SUBAGENT_MODEL` | `agents.default_subagent_model` |

`—` means that I did not find it in the pages consulted, not that it cannot exist.

> 💡 If you do not set a model, subagents normally **inherit the parent's**. This is a common hidden
> cost: an expensive model doing simple searches.

## 📚 Sources

- OpenCode — [Agents](https://opencode.ai/docs/agents/) · [Models](https://opencode.ai/docs/models/)
- Claude Code — [Subagents](https://code.claude.com/docs/en/sub-agents) · [Settings](https://code.claude.com/docs/en/settings-reference)
- Codex — [Subagents](https://developers.openai.com/codex/agent-configuration/subagents)

➡️ Next: [Performance patterns](7-performance-patterns.md)
