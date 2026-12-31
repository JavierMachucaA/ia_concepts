# 2 — 🧭 Choosing a Stack

## 🌳 Decision tree

```mermaid
flowchart TD
    A["Do I have a problem that<br/>repeats?"] -->|No| Z["Do not install anything"]
    A -->|Yes| B{"Is it solved with<br/>3 lines in AGENTS.md?"}
    B -->|Yes| K["🪶 Your rules / Karpathy"]
    B -->|No| C{"Where does it hurt?"}
    C -->|"Bugs, architecture"| P["🔬 pstack"]
    C -->|"Idea to release"| G["🚢 gstack"]
    C -->|"PRs and CI"| T["🔁 tstack"]
    C -->|"It says done without proof"| M["⚖️ mstack or its 4 states"]
```

## 🎯 By task

| Task | Lens | Without installing anything, ask for... |
|---|---|---|
| Change a text | None | The change, directly |
| Bug, unknown cause | 🔬 | "Reproduce it, find the root cause, fix, and show the proof" |
| New product idea | 🚢 | "What single assumption would make this fail?" |
| Review before merging | 🚢 / 🔬 | "Look for bugs that you can demonstrate. Do not edit" |
| Sensitive repository | 🪶 | "Minimum change. List what you will touch, and wait" |
| Delete or migrate | ⚖️ | "Show what will be affected and how to undo it" |
| Waiting for CI | 🔁 | "Check the failures and separate real ones from flaky ones" |

The right-hand column is your **competitor**: the stack must do better than that sentence.

## 🧪 One-week trial

| Day | Do |
|---|---|
| 1 | Choose 5 real tasks. Do them **without** a stack; note cost, time, and corrections |
| 2 | Install **one** stack in a test project |
| 3–4 | Repeat the same tasks from the same commit |
| 5 | Compare and decide |

| | Without stack | With stack |
|---|---:|---:|
| Accepted without corrections | /5 | /5 |
| Total cost | | |
| Total time | | |
| Unrequested changes | | |

**Keep it only if** it clearly improves something you care about, and the additional cost is worth it. If it is a
tie, the simple option wins.

> ⚖️ Doing the tasks twice gives *you* an advantage the second time. Use the same prompts, and do not add clues
> you learned in the first round.

➡️ Next: [Combining stacks](3-combining-stacks.md)
