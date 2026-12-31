# 7 — 🚀 Performance Patterns

## 📋 Summary

| Pattern | Improves | Costs | Use it when |
|---|---|---|---|
| 🔁 Explicit success criteria | Quality | Almost nothing | Always |
| 🗺️ Plan, then execute | Quality | Some time | More than 2 files, or unclear scope |
| ⚡ Parallel tool calls | Speed | Nothing extra | Reads are independent |
| 👶 Subagents | Clean context, speed | More tokens | Noisy or independent work |
| 🌳 Worktrees | Safe parallel edits | Merge work | Two agents write code at once |
| 🧊 Stable prefix (caching) | Cost, speed | Discipline | Long sessions |
| 🪝 Hooks | Reliability | Maintenance | A check must *always* run |

## 🔁 1. Give a finish line

The most effective pattern, and the cheapest. The agent can check itself.

| ❌ | ✅ |
|---|---|
| "Fix the login bug" | "Write a test that reproduces the login bug, then make it pass. Do not change other tests." |

## 🗺️ 2. Phases

`investigate → plan → implement → verify`, saving the result of each phase in `plan.md`. Long tasks
work better with one session per phase, because each one starts with a clean context.

## 👶 3. Subagents: do the maths

```mermaid
flowchart TD
    A["Should I delegate?"] --> B{"Will it produce a lot of<br/>text I will not reuse?"}
    B -->|Yes| Y["✅ Delegate"]
    B -->|No| C{"Several independent parts<br/>and time matters?"}
    C -->|Yes| Y
    C -->|No| N["❌ Keep it in the main thread"]
```

- ✅ **Reading** in parallel: exploration, tests, triage, summaries.
- ⚠️ **Writing** in parallel: conflicts and coordination overhead [1].
- A subagent starts **without your conversation**. Give it the goal, the paths, the limits, and the
  exact format of the answer.

## 🧊 4. Keep the prefix stable

Providers reuse the *beginning* of the context if it does not change. During a session, avoid adding
tools or switching models without a reason. Details: [Caching and tokens](../../3-mechanisms/3.1-theory/6-caching-tokens.md).

## 🪝 5. Automate what must not be forgotten

"Always run the formatter" as an instruction works *most* of the time. As a hook or a harness formatter
setting, it runs every time.

## 🧱 Anti-patterns

- 🎪 Ten MCP servers "just in case".
- 📚 A 900-line rules file.
- 👥 Five subagents for a one-file change.
- 🔁 Repeating a failing prompt without changing the context.
- 🧪 Changing three settings at once: you will not know which one helped.

## 📚 Sources

1. OpenAI — [Codex subagents](https://developers.openai.com/codex/agent-configuration/subagents)
2. Anthropic — [Building effective agents](https://www.anthropic.com/engineering/building-effective-agents)

➡️ Next: [Practice — config profiles](../2.2-practice/1-config-profiles.md)
