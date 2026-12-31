# 2 — 🔬 pstack

| | |
|---|---|
| **Author** | Lauren Tan (`poteto`), at Cursor; member of the React core team |
| **Original** | [cursor/plugins → pstack](https://github.com/cursor/plugins/tree/main/pstack) |
| **Multi-harness port** | [michael-denyer/pstack-claude](https://github.com/michael-denyer/pstack-claude) — MIT, ~6k ⭐ |
| **Lens** | Engineering rigor and *anti-slop* |
| **Checked** | 2026-12-31 |

## 💡 Idea

> *"if you want to go fast, go deep first."* — pstack README

The aim is **less code of higher quality**. If you can trust one agent to work well, you can run several in
parallel.

## ⚙️ How it works

You use one entry point, `/poteto-mode`. It reads your request, picks a **playbook**, and runs the skills it
needs. The original describes 22 playbooks.

```mermaid
flowchart LR
    U["Your request"] --> P["/poteto-mode"]
    P --> A["🔎 Investigation"]
    P --> B["🐛 Bug fix"]
    P --> C["⚡ Performance"]
    P --> D["🏔️ Hillclimb"]
    P --> E["... others"]
```

| Playbook | For |
|---|---|
| Investigation | Read-only questions: how does it work, and why? |
| Bug fix | Reproduce, find the root cause, fix with real evidence |
| Perf | Improve a measured slowness against a baseline |
| Hillclimb | Improve one metric through repeated, measured experiments |
| Runtime forensics | Diagnose a live symptom |

**Example:**

```text
/poteto-mode The scroll jumps every 750 ms even when idle. Reproduce it first, then fix and verify.
```

## ✅ Recommended for · 🚫 Avoid for

| ✅ | 🚫 |
|---|---|
| Bugs with an unknown cause | Changing a text or a color |
| Architecture and large refactors | Very limited budgets |
| Parallel work with several agents | People who want few moving parts |

## ⚠️ Keep in mind

- `/setup-pstack` chooses models. The original's defaults use powerful models with high effort, so **review the cost**.
- It was created for Cursor. In other harnesses, some functions are adapted or skipped.
- The original and the port are **different projects**. Install only one.

## 💎 What to copy even if you do not install it

1. Reproduce before fixing.
2. Evidence from execution, not "it should work".
3. Measure before and after.

➡️ Next: [gstack](3-gstack.md)
