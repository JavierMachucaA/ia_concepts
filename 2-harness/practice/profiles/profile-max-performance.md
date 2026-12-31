# 🚀 Profile: Max Performance

**In one sentence:** several specialized agents, each with the right model, for work that can be split.

> 💸 This profile spends **more tokens** to save time and keep contexts clean. If your tasks are small,
> it will be slower *and* more expensive than Balanced.

## 📦 What it includes

Start from [Balanced](profile-balanced.md) and add:

| Role | Model tier | Can edit? |
|---|---|---|
| 🎯 Main agent: decides and integrates | 🔴 Strong | Yes |
| 🔎 Explorer: finds code | 🟢 Light | No |
| 🛠️ Worker: a well-defined change | 🟡 Standard | Yes, in its own files |
| 🧐 Reviewer: looks for errors | 🔴 Strong, ideally another provider | No |

**OpenCode — `opencode.jsonc`** (in addition to Balanced)

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "model": "<provider/strong-model>",
  "agents": {
    "explore": { "model": "<provider/light-model>" },
    "worker": {
      "description": "Implements one well-defined change in the files it is given.",
      "mode": "subagent",
      "model": "<provider/standard-model>",
      "steps": 40,
      "system": "Edit only the assigned files. Run the related tests. Report changes and results in under 15 lines."
    }
  },
  "compaction": { "auto": true, "keep": { "tokens": 15000 }, "buffer": "15%" },
  "experimental": { "subagent_depth": 1 }
}
```

**Codex — `.codex/config.toml`**

```toml
[agents]
max_concurrent_threads_per_session = 4
default_subagent_model = "<light-model>"
default_subagent_reasoning_effort = "medium"
```

**`AGENTS.md`**

```markdown
# Delegation
- Delegate only independent work or work with noisy output.
- Never give the same file to two agents.
- Each assignment includes: goal, paths, limits, how to verify, answer format.
- The main agent runs the full test suite after integrating.
```

## ⚖️ Trade-offs

| ✅ | ❌ |
|---|---|
| Less waiting on large tasks | Higher total consumption |
| The main thread stays clean for longer | Risk of conflicts between agents |
| A second opinion finds blind spots | Harder to understand what happened |

## 🧪 Try it

1. *"Explain modules A, B, and C"*: three explorers in parallel. Compare the time with a single agent.
2. A feature with separate backend and frontend parts: two workers, preferably in separate **worktrees**.
3. Compare the total cost with Balanced on the **same** tasks.

## 🛑 Go back to Balanced if

- The cost rises more than the time you save is worth.
- You spend your time resolving conflicts.
- Most of your tasks touch 1–3 files.
