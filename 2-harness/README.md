# 2 — 🛠️ Harness Module

> 🎯 **Goal:** get more out of *any* model, task, and project by configuring what surrounds the model.
> Tool-agnostic and **local-first**; cloud agents are out of scope.

> 📜 **Motto:** *keep checking which harness is the lightest, the most customizable, and the most
> compatible with your models.*

New here? Start with the short definition: [Harness (basic concepts)](../1-basic%20concepts/6-harness-definition.md).

## 📖 Theory

| # | Topic | Question it answers |
|---|---|---|
| 1 | [What is a harness](2.1-theory/1-what-is-a-harness.md) | What happens between my prompt and the answer? |
| 2 | [Landscape](2.1-theory/2-harness-landscape.md) | Which local harnesses exist, and how do they differ? |
| 3 | [Configuration principles](2.1-theory/3-configuration-principles.md) | Where does each rule belong? |
| 4 | [Permissions and security](2.1-theory/4-permissions-security.md) | What is really enforced? |
| 5 | [Context and performance](2.1-theory/5-context-performance.md) | Why do long sessions get worse? |
| 6 | [Models and tuning](2.1-theory/6-models-and-tuning.md) | Which model and effort for which task? |
| 7 | [Performance patterns](2.1-theory/7-performance-patterns.md) | When do parallelism and subagents pay off? |

## 🧪 Practice

| # | Topic | Use it to |
|---|---|---|
| 1 | [Config profiles](2.2-practice/1-config-profiles.md) | Choose and compare 5 documented setups |
| 2 | [Exercises](2.2-practice/2-exercises.md) | Prove that your configuration works |
| 3 | [Checklists and audit](2.2-practice/3-checklists-audit.md) | Keep it healthy over time |
| 4 | [Usage audit](2.2-practice/4-usage-audit.md) | See what you really use, and give each tool a role |
| 5 | [Data privacy layer](2.2-practice/5-data-privacy-layer.md) | Decide which data goes to which provider |
| 6 | [Secrets management](2.2-practice/6-secrets-management.md) | Keep secrets in a vault, away from the agent |
| 7 | [Working method](2.2-practice/7-working-method.md) | Read less, split the work, and test at the end |
| 8 | [Bug registry](2.2-practice/8-bug-registry.md) | Turn each error into a defense |

## 🗺️ Reading paths

```mermaid
flowchart LR
    A["Theory 1"] --> B["Theory 3 + 4"] --> C["Practice 1: pick a profile"]
    C --> D["Practice 2: measure it"] --> E["Theory 5 + 6 + 7: tune it"]
    E --> D
```

Related: [3-mechanisms](../3-mechanisms/README.md) (loop, tools, MCP, evals) ·
[4-stacks](../4-stacks/README.md) (ready-made skill sets that run on a harness).
