# 1 — 🎛️ Config Profiles

Five documented starting points for **local** use. Pick one, measure it on your project, and adjust it.

> ⚠️ The examples use option names from the official documentation (2026-12-31), but they have **not been
> benchmarked**. The scorecard below tells you whether a profile works for *you*.

## 🗂️ Profiles

| Profile | Best for | 💰 Cost | ⚡ Speed | 🔒 Safety | 🔧 Setup |
|---|---|:---:|:---:|:---:|:---:|
| 🪶 [Minimal](2.2.1-profiles/profile-minimal.md) | Learning, small projects, a baseline | Low | High | Medium | 5 min |
| ⚖️ [Balanced](2.2.1-profiles/profile-balanced.md) | Daily work on a real project | Medium | Medium | Medium–high | 20 min |
| 🚀 [Max performance](2.2.1-profiles/profile-max-performance.md) | Large codebases, many independent parts | High | High* | Medium | 45 min |
| 🛡️ [Secure](2.2.1-profiles/profile-secure.md) | Client data, production, regulated work | Medium | Low | High | 30 min |
| 🏠 [Local models](2.2.1-profiles/profile-local-models.md) | Code that cannot leave the machine | Hardware | Varies | High privacy | 60 min |

\* Only when the work can be split. Ratings and setup times are estimates.

## 🧭 Which one?

```mermaid
flowchart TD
    A["Start"] --> B{"Can the code be sent<br/>to a provider?"}
    B -->|No| L["🏠 Local models"]
    B -->|Yes| C{"Secrets, client data,<br/>or production access?"}
    C -->|Yes| S["🛡️ Secure"]
    C -->|No| D{"First time, or<br/>small project?"}
    D -->|Yes| M["🪶 Minimal"]
    D -->|No| E{"Large, with many<br/>independent parts?"}
    E -->|Yes| X["🚀 Max performance"]
    E -->|No| N["⚖️ Balanced"]
```

## 📏 Scorecard

Run the **same 5 real tasks** with each profile: one question, one bug, one small feature, one refactor,
and one review. Start each from the same commit and in a new session.

| Metric | Minimal | Profile B | Winner |
|---|---:|---:|---|
| Tasks accepted without corrections (of 5) | | | |
| Corrections you had to ask for | | | |
| Total cost or tokens | | | |
| Total minutes | | | |
| Permission questions | | | |
| Unwanted changes | | | |

**Rules for a fair test**

1. Change **one thing** at a time.
2. Write the acceptance criteria *before* running the task.
3. Repeat important tasks 3 times, because results vary between runs.
4. With only 5 tasks, a difference of 1 is noise. Look for clear differences.
5. If there is no clear winner, **keep the simpler profile**.

## 📝 Decision record

```markdown
## Harness profile: <project>
- Date / harness version / model:
- Profile chosen:
- Compared against:
- Result: accepted __/5, cost __, minutes __
- Changes to the base profile, and why:
- Review again on:
```

➡️ Next: [Exercises](2-exercises.md)
