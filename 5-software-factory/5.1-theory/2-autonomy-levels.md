# 2 — 🎚️ Autonomy Levels

## 📌 Idea

"Using AI to program" can mean many things. Dan Shapiro proposed a scale inspired by self-driving cars [1]. It is
**one person's opinion, not a standard**, but it gives a common language.

| Level | 🚗 Car | 👤 Your role | 🔍 What you review |
|---|---|---|---|
| **0** | Manual | You write everything | Each character |
| **1** | Lane keeping | You delegate small tasks | Each piece |
| **2** | Autopilot on the highway | You work in pairs with the agent | Each change, live |
| **3** | Safety driver | You manage and review | Each diff |
| **4** | Robotaxi | You write specs and plans | Results and tests |
| **5** | No driver: "dark factory" | You design the system | The system, not the code |

## 🎯 Which one is right?

**A higher level is not better.** The level depends on the task, not on the person:

```mermaid
flowchart TD
    A["New task"] --> B{"If it goes wrong,<br/>can I undo it easily?"}
    B -->|No| L2["Level 2<br/>work together"]
    B -->|Yes| C{"Can a program check<br/>that it is correct?"}
    C -->|No| L3["Level 3<br/>review each diff"]
    C -->|Yes| D{"Isolated, and without<br/>sensitive data?"}
    D -->|No| L3
    D -->|Yes| L4["Level 4<br/>delegate with a spec"]
```

| Task | Suggested level |
|---|---|
| Payments, permissions, data migrations | 2 |
| Normal feature in an existing system | 3 |
| Dependency updates, more tests, documentation | 3–4 |
| Prototype that will be thrown away | 4 |

*This table is the criterion of this guide.* Level 5 is not recommended here: the public cases are few, recent, and
expensive ([Risks and costs](5-risks-and-costs.md)).

## 🪜 How to go up

Go up **one level, for one type of task**, when you have evidence:

1. The last 10 tasks of that type were accepted without important corrections.
2. An automatic check would have detected the errors that did appear.
3. You can undo the result in minutes.

Go down when an error reaches production, or when you notice that **you approve without reading**.

> ⚠️ At level 3, the bottleneck is you. Producing more changes than you can review does not make you faster: it
> creates a queue, or a review that is not real.

## 📚 Sources

1. Dan Shapiro — [The five levels: from spicy autocomplete to the dark factory](https://www.danshapiro.com/blog/2026/01/the-five-levels-from-spicy-autocomplete-to-the-software-factory/)

➡️ Next: [Specifications](3-specifications.md)
