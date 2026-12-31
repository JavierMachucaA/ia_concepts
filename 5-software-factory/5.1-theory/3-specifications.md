# 3 — 📝 Specifications

## 📌 Definition

A **specification** (*spec*) says **what** must exist, **why**, and **how to know that it is finished**. In
**spec-driven development** (SDD), you write and review it before the code.

🏠 **Everyday example:** "make me a kitchen" against a drawing with measurements. Both produce a kitchen; only one
lets you complain.

## 🧬 Three types

Birgitta Böckeler, on Martin Fowler's site, separates three levels [1]:

| Type | What happens with the spec | Comment |
|---|---|---|
| **Spec-first** | It is used for the task, and then forgotten | The most common, and the easiest to start |
| **Spec-anchored** | It is kept and updated with the feature | Useful if somebody maintains it |
| **Spec-as-source** | People edit only the spec; the code is generated | Experimental |

## ✅ A good spec

| It has | Example |
|---|---|
| **Problem** | "Users lose the form if the session expires" |
| **Expected result** | "When they log in again, the form is still filled in" |
| **Acceptance criteria** that can be checked | "With an expired session, 5 of 5 fields are recovered" |
| **Out of scope** | "Attached files are not recovered" |
| **Limits** | "No new dependencies. Do not store personal data in the browser" |

> 💡 **Test for each criterion:** could someone who does not know the project say *yes* or *no*?

## ⚖️ Size matters

In that analysis, a tool turned a **small bug** into 4 user stories with 16 acceptance criteria: *"a sledgehammer to
crack a nut"*. The author also saw agents ignore instructions despite all the documents [1].

| Size | What to write |
|---|---|
| 🟢 Small bug | A test that fails. That **is** the spec |
| 🟡 Feature of 1 or 2 days | One page |
| 🔴 Several weeks | Spec + plan + tasks, in parts |

If reviewing the spec takes longer than reviewing the code, it is too long.

## 🔄 The flow

```mermaid
flowchart LR
    A["📝 Spec"] --> B{"👤 Approve?"} -->|Yes| C["🗺️ Plan"] --> D{"👤 Approve?"} -->|Yes| E["✂️ Tasks"] --> F["🤖 Code"]
    B -->|No| A
    D -->|No| C
```

**The two approvals are the cheapest moment to correct.** An error in the spec is one sentence; in the code, it is
many files.

GitHub's open source [Spec Kit](https://github.com/github/spec-kit) offers a similar flow: principles, specification,
plan, tasks, and implementation [2]. You can also do it with [simple templates](../5.2-practice/2-templates.md).

## 📚 Sources

1. Birgitta Böckeler — [Understanding spec-driven development](https://martinfowler.com/articles/exploring-gen-ai/sdd-3-tools.html)
2. GitHub — [Spec Kit](https://github.com/github/spec-kit)

➡️ Next: [Orchestration and verification](4-orchestration-verification.md)
