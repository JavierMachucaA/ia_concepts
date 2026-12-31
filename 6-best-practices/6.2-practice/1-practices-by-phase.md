# 1 — 🧭 Practices by Phase

> A summary with links. The support for each one is in [Evidence](../6.1-theory/1-evidence.md); where there is no source, it
> is the criterion of this guide.

```mermaid
flowchart LR
    A["⚙️ Prepare"] --> B["🎯 Define"] --> C["🔍 Explore"] --> D["🔨 Build"] --> E["🧪 Verify"] --> F["📝 Learn"]
    F -.-> A
```

## ⚙️ 1. Prepare

| ✅ Do | ❌ Avoid | More |
|---|---|---|
| A short `AGENTS.md`: commands and rules that are not obvious | Describing the whole project | [Configuration](../../2-harness/2.1-theory/3-configuration-principles.md) |
| One command for all the checks | Asking the agent to "remember" to test | [Minimal factory](../../5-software-factory/5.2-practice/1-minimal-factory.md) |
| Minimum permissions, secrets outside | Allowing everything "to go faster" | [Data privacy layer](../../2-harness/2.2-practice/5-data-privacy-layer.md) |
| Few tools, all reviewed | Ten MCP servers just in case | [Decision guide](../../3-mechanisms/3.2-practice/3-decision-guide.md) |

## 🎯 2. Define

| ✅ Do | ❌ Avoid | More |
|---|---|---|
| Say how to know that it is finished | "Improve this" | [Prompting](../../1-basic%20concepts/2-prompting-definition.md) |
| Say what is **out of scope** | Leaving it to be guessed | [Specifications](../../5-software-factory/5.1-theory/3-specifications.md) |
| A spec proportional to the size | 16 criteria for a small bug | [Specifications](../../5-software-factory/5.1-theory/3-specifications.md) |

## 🔍 3. Explore

| ✅ Do | ❌ Avoid | More |
|---|---|---|
| Search first, then read a part | Loading complete files | [Working method](../../2-harness/2.2-practice/7-working-method.md) |
| Ask for a plan, and correct it | Starting with code if there are doubts | [Performance patterns](../../2-harness/2.1-theory/7-performance-patterns.md) |
| Check whether the bug is already known | Trying the same solution again | [Bug registry](../../2-harness/2.2-practice/8-bug-registry.md) |

## 🔨 4. Build

| ✅ Do | ❌ Avoid | More |
|---|---|---|
| One intention for each change | Mixing refactor, feature, and format | [Working method](../../2-harness/2.2-practice/7-working-method.md) |
| Parallel only for independent parts | Two agents in the same file | [Working method](../../2-harness/2.2-practice/7-working-method.md) |
| A new session if the topic changes | A session that lasts all day | [Context](../../2-harness/2.1-theory/5-context-performance.md) |
| Stop after 2 failed attempts | "Try again" without new information | [Agent loop](../../3-mechanisms/3.1-theory/1-agent-loop.md) |

## 🧪 5. Verify

| ✅ Do | ❌ Avoid | More |
|---|---|---|
| Run the checks yourself | Believing "all tests pass" | [Orchestration](../../5-software-factory/5.1-theory/4-orchestration-verification.md) |
| Read the changes in the tests first | Accepting weaker tests | [Checklists](../../5-software-factory/5.2-practice/3-checklists.md) |
| Review with another context or model | The author approving its own work | [Templates](../../5-software-factory/5.2-practice/2-templates.md) |
| Use the feature | Reviewing only the diff | [Checklists](../../5-software-factory/5.2-practice/3-checklists.md) |

## 📝 6. Learn

| ✅ Do | ❌ Avoid | More |
|---|---|---|
| Turn an error into a test or a check | Adding another rule to `AGENTS.md` | [Bug registry](../../2-harness/2.2-practice/8-bug-registry.md) |
| Measure accepted results | Measuring lines or tokens | [Usage audit](../../2-harness/2.2-practice/4-usage-audit.md) |
| Delete what is not used | Only adding | [Tool radar](2-tool-radar.md) |

## 🧱 Warning signs

- 🔴 You approve without reading.
- 🔴 You cannot explain a change that you merged.
- 🟠 The agent repeats an error that you already corrected.
- 🟠 You spend more time configuring tools than using them.
- 🟡 Each session starts by explaining the same thing.

## 🧪 Try it

Choose **one** practice that you do not follow today. Use it for a week, on real tasks. Keep it only if you can say what
it improved.

➡️ Next: [Tool radar](2-tool-radar.md)
