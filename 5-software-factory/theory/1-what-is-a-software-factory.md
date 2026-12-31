# 1 — 🏭 What Is a Software Factory

## 📌 Definition

A **software factory** is a repeatable system that turns a request into verified software. In its current meaning, AI
agents do most of the production, and people design the system: what to build, the limits, and the checks.

🏠 **Everyday example:** a cook makes one dish at a time. A restaurant kitchen has recipes, stations, and someone who
tastes each dish before it goes out. The factory is not a faster cook; it is **the kitchen**.

> 💡 **In one sentence:** you stop improving each result, and start improving the system that produces the results.

## 🕰️ Two meanings

| | Classic | With agents |
|---|---|---|
| **Idea** | Reusable templates, components, and processes, inspired by manufacturing [1] | Agents write the code from specifications |
| **Who writes code** | People, with generators | Mostly agents |
| **What is reused** | Components | Specs, skills, rules, tests, and environments |

There is no single agreed definition for the second one. StrongDM, for example, uses a strict version: *"specs +
scenarios drive agents that write code, run harnesses, and converge without human review"* [2]. This guide uses a
wider one, where **human review is allowed and recommended**.

## 🧱 The parts

```mermaid
flowchart LR
    A["📥 Intake<br/>request"] --> B["📝 Spec<br/>what and why"] --> C["🗺️ Plan<br/>small tasks"]
    C --> D["🤖 Production<br/>isolated agents"] --> E["🧪 Verification<br/>automatic gates"]
    E -->|Fails| D
    E -->|Passes| F["👤 Review"] --> G["🚀 Delivery"]
    G --> H["📊 Learning<br/>bugs, metrics"]
    H -.->|"improves rules and tests"| B
```

| Part | If it is missing |
|---|---|
| 📝 Spec | The agent builds the wrong thing, correctly |
| 📦 Isolation | One mistake affects your machine or production |
| 🧪 Verification | You become the only quality control |
| 📊 Learning | The same errors come back |

## 🚫 What it is not

- ❌ One long prompt that asks for a complete application.
- ❌ Many agents at the same time without tests.
- ❌ A product you buy: tools help, but the specs, the tests, and the limits are yours.

## 🌍 Three public cases

| Case | What they report | Human review |
|---|---|---|
| **Stripe** — *Minions* [3] | More than 1,000 merged pull requests a week with no human-written code | ✅ Yes, always |
| **OpenAI** — internal product [4] | About 1 million lines and 1,500 pull requests in 5 months; it started with 3 engineers | Optional |
| **StrongDM** — *Software Factory* [2] | Code neither written nor reviewed by people | ❌ No |

What they share is not the model. It is the **environment**: isolated workspaces, automatic checks, and knowledge
written in the repository. OpenAI says its early progress was slow because *"the environment was underspecified"* [4].

> ⚠️ Lines of code and number of pull requests measure **activity**, not value.

## 📚 Sources

1. Wikipedia — [Software factory](https://en.wikipedia.org/wiki/Software_factory)
2. StrongDM — [Software Factories and the Agentic Moment](https://factory.strongdm.ai/)
3. Stripe — [Minions, part 1](https://stripe.dev/blog/minions-stripes-one-shot-end-to-end-coding-agents)
4. OpenAI — [Harness engineering](https://openai.com/index/harness-engineering/)

➡️ Next: [Autonomy levels](2-autonomy-levels.md)
