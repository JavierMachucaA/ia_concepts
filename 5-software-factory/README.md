# 5 — 🏭 Software Factory Module

> 🎯 **Goal:** understand how to go from *"I use an agent"* to *"I have a system that produces verified software"*,
> and decide how far it makes sense to go.

> ⚠️ **Honest warning:** most public cases come from companies that sell AI or developer tools, and describe
> themselves. Use them as ideas, not as proof that it will work for you.

## 📖 Theory

| # | Topic | Question it answers |
|---|---|---|
| 1 | [What is a software factory](5.1-theory/1-what-is-a-software-factory.md) | What is it, and what is it not? |
| 2 | [Autonomy levels](5.1-theory/2-autonomy-levels.md) | How much do I let go? |
| 3 | [Specifications](5.1-theory/3-specifications.md) | How do I say what I want? |
| 4 | [Orchestration and verification](5.1-theory/4-orchestration-verification.md) | Who does the work, and who checks it? |
| 5 | [Risks and costs](5.1-theory/5-risks-and-costs.md) | What can go wrong? |

## 🧪 Practice

| # | Topic | Use it to |
|---|---|---|
| 1 | [Minimal factory](5.2-practice/1-minimal-factory.md) | Build a small one, step by step |
| 2 | [Templates](5.2-practice/2-templates.md) | Copy the spec, task, and review formats |
| 3 | [Checklists](5.2-practice/3-checklists.md) | Know if you are ready for the next level |

## 🗺️ How it uses the other modules

```mermaid
flowchart LR
    H["2. Harness<br/>runs the agent"] --> F["5. Software factory<br/>the whole system"]
    M["3. Mechanisms<br/>the pieces"] --> F
    S["4. Stacks<br/>ready-made procedures"] --> F
    F --> B["6. Best practices<br/>what works, with evidence"]
```

Before starting, read the [Working method](../2-harness/2.2-practice/7-working-method.md) and the
[Bug registry](../2-harness/2.2-practice/8-bug-registry.md).
