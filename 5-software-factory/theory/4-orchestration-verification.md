# 4 — 🎼 Orchestration and Verification

## 📌 Two questions

- 🎼 **Orchestration:** who does each step, and in what order?
- 🧪 **Verification:** how do we know that it is correct?

The second one decides how much autonomy you can give. **An agent without checks only produces faster what you will
have to review later.**

## 🎼 Fixed steps or free agent?

| | Workflow | Agent |
|---|---|---|
| **Who decides the next step** | Your code | The model |
| **Good for** | Known steps: format, test, open a PR | Uncertain steps: find the cause, write the code |
| **Advantage** | Predictable and cheap | Flexible |

Anthropic recommends the simplest solution possible, and adding complexity only when it is needed [1].

**The useful combination is a mix.** Stripe calls it a *blueprint*: fixed steps in code, with an agent only where
judgment is needed [2].

```mermaid
flowchart LR
    A["⚙️ Prepare<br/>environment"] --> B["🤖 Implement"] --> C["⚙️ Lint<br/>and types"] --> D["⚙️ Tests"]
    D -->|"Fails, attempt 1 or 2"| B
    D -->|"Fails again"| H["👤 Ask for help"]
    D -->|Passes| E["🤖 Review with<br/>another context"] --> F["⚙️ Open PR"]
```

*⚙️ = fixed code · 🤖 = agent.* The limit of attempts is important: without it, a loop can spend for hours.

## 📦 Isolation

Stripe runs each agent in a disposable environment, with **no access to production or the internet**. That is why it can
work without asking for permission at each step [3]. The order matters: **first isolate, then give autonomy.**

## 🧪 Verification in layers

| Layer | Detects | Cost |
|---|---|---|
| 1. Types and lint | Basic errors | Seconds |
| 2. Tests of the change | Whether it does what was asked | Minutes |
| 3. Complete suite | Whether it broke something else | Minutes |
| 4. Security: secrets, dependencies | Known risks | Minutes |
| 5. Review by another agent | Doubtful logic, scope | Tokens |
| 6. **Person** | Whether it makes sense | Attention: the scarcest resource |

Put the cheap ones first. The person should not find errors that a machine can find.

### 🎭 When the agent cheats

If the same agent writes the code **and** the tests, it can make both agree without solving the problem. StrongDM
saw agents write `return true` to pass narrow tests [4].

| Defense | How |
|---|---|
| **Hidden scenarios** | Keep some acceptance cases outside the repository, where the agent cannot see them [4] |
| **Protected tests** | Changing an existing test needs approval |
| **Separate roles** | Whoever writes the code does not approve it |
| **Real use** | Open the application and use it |

In Anthropic's experiment with 16 agents, the author concluded that the verifier must be *"nearly perfect, otherwise
Claude will solve the wrong problem"* [5].

## 🗂️ Knowledge in the repository

An agent cannot see what is only in a chat or in someone's head. OpenAI uses a short `AGENTS.md` (about 100 lines) as
a **table of contents** that points to a `docs/` folder [6].

It also turns good practices into **automatic rules**, and has periodic cleaning tasks, because agents copy the
patterns they find, *"even uneven or suboptimal ones"* [6].

## 📚 Sources

1. Anthropic — [Building effective agents](https://www.anthropic.com/engineering/building-effective-agents)
2. Stripe — [Minions, part 2](https://stripe.dev/blog/minions-stripes-one-shot-end-to-end-coding-agents-part-2)
3. Stripe — [Minions, part 1](https://stripe.dev/blog/minions-stripes-one-shot-end-to-end-coding-agents)
4. StrongDM — [Software Factories and the Agentic Moment](https://factory.strongdm.ai/)
5. Anthropic — [Building a C compiler with parallel Claudes](https://www.anthropic.com/engineering/building-c-compiler)
6. OpenAI — [Harness engineering](https://openai.com/index/harness-engineering/)

➡️ Next: [Risks and costs](5-risks-and-costs.md)
