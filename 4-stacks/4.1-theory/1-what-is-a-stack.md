# 1 — 📚 What Is a Stack

## 📌 Definition

A **stack** (in this context) is a packaged way of working for an agent. It can include:

| Piece | Purpose |
|---|---|
| 📄 Rules | Permanent principles |
| 📚 Skills | Procedures loaded on demand |
| 🎬 Playbooks | Which skills to use, and in what order |
| 👶 Agents | Specialized roles |
| 🪝 Hooks | Automatic checks |
| 💻 Scripts | Verification that does not depend on the model |

> "Stack" is an informal name, not a standard. The standard underneath is
> [Agent Skills](../../3-mechanisms/3.1-theory/7-more-mechanisms.md), and that is why many stacks work in several harnesses.

## 🧱 Where it sits

```mermaid
flowchart TB
    P["🎯 Your project and its AGENTS.md"] --> S["📚 Stack: how to work"]
    S --> H["🛠️ Harness: tools and permissions"]
    H --> M["🧠 Model"]
```

🏠 **Everyday example:** the model is the cook, the harness is the kitchen, and the stack is the recipe book.
Your project decides what is on the menu.

## 📏 Two families

| | 🪶 Rules only | 📦 Full system |
|---|---|---|
| Example | Karpathy guidelines | pstack, gstack, mstack |
| Installation | One file | Plugin or script |
| Changes your configuration | Little | It may add hooks and agents |
| Understand it in | 5 minutes | Hours |
| Remove it | Delete the text | Follow its uninstall steps |

## ⚖️ What you gain and what you pay

| ✅ Gain | ❌ Pay |
|---|---|
| Someone else's experience, ready to use | Context and tokens |
| Consistency between sessions and people | Dependence on its updates |
| Better habits: reproduce, verify, limit scope | Rules that may conflict with yours |
| | Risk: it runs third-party code with your permissions |

## 🧪 The question that matters

Do not ask *"is it good?"*. Ask:

> **"Does it do better than the same model with one clear sentence?"**

Use the [eval template](../../3-mechanisms/3.2-practice/2-eval-template.md) to answer it.

➡️ Next: [pstack](2-pstack.md)
