# 2 — 📡 Tool Radar

## 📌 Idea

New tools appear every week. Without a method, you spend the time testing and not working. A **radar** is a list with
four states, inspired by the [Technology Radar](https://www.thoughtworks.com/radar) from Thoughtworks.

```mermaid
flowchart LR
    A["👀 Watch"] -->|"solves a real problem"| B["🧪 Trial"] -->|"improves a metric"| C["✅ Adopt"]
    A -->|"90 days without need"| D["🗑️ Discard"]
    B -->|"no clear improvement"| D
    C -->|"not used, or abandoned"| D
```

**Limit: one tool in 🧪 Trial at a time.** If you test two, you will not know which one helped.

## 🚪 Filter: 5 minutes

If one answer is "no", leave it in 👀 Watch.

- [ ] Can I name the **problem I have today** that it solves?
- [ ] Is what I already use not enough?
- [ ] Has it had activity in the last 60 days, and do I know who maintains it?
- [ ] Do I know what data it receives, and where it sends it?
- [ ] Can I uninstall it without losing my work?

## 🧪 Trial: one week

1. **Safely:** in a copy of the project, with fake data and without credentials. Read the scripts first.
2. **Write what you expect:** "reduces corrections from 4 to 2 in 5 tasks".
3. **Compare:** the same 5 tasks, with and without it.
4. **Decide** on the planned day. If there is a tie, the simpler option wins.

## 📝 Card

```markdown
## <tool>, version
State: watch | trial | adopted | discarded     Date:        Review:
- Problem it solves:
- What I expected / what happened:
- Data it sees, and where it sends it:
- Cost: money, context, maintenance:
- Decision, and why:
```

**Keep the discarded ones, with the reason.** You will avoid testing the same thing again in three months.

## 📋 My radar

*Starting point on 2026-12-31. The state shows **use**, not proven quality: none has passed the comparison yet.*

| Tool | Type | State | Next step |
|---|---|---|---|
| Claude Code | Harness | In use | Measure accepted tasks |
| Codex | Harness | In use | Measure accepted tasks |
| OpenCode | Harness | In use | Measure accepted tasks |
| Pi | Harness | 🧪 Trial | Try it inside a container |
| SOPS + age | Secrets | 👀 Watch | Test with fake values |
| Spec Kit | Specifications | 👀 Watch | First, try the [simple templates](../../5-software-factory/5.2-practice/2-templates.md) |
| OpenBao | Secrets | 👀 Watch | Only if a team needs it |
| [Stacks](../../4-stacks/README.md) | Skills | 👀 Watch | Choose one for a trial |

## 🗓️ Routine

| When | What | Maximum time |
|---|---|---|
| Weekly | Write down new things, without installing them | 15 min |
| Monthly | Choose one trial, and close the previous one | 30 min |
| Every 3 months | Review adopted tools, versions, and data policies | 1 h |

⬅️ Back: [Best practices module](../README.md)
