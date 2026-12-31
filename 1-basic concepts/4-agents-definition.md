# 4 — 🤖 AI Agents

> 📖 Defined from official sources (see [Annexes](#-annexes-sources)).

## 📌 Definition

An **agent** is an LLM connected to **tools** (read files, run commands, search web...)
that **decides by itself** how to reach a goal: it plans, acts, observes the result, and
decides the next step — in a loop — until the task is done.

The key distinction (Anthropic):

> 💡 **Workflow**: LLMs and tools orchestrated through **predefined code paths** (someone
> decided the steps).
> **Agent**: the LLM **dynamically directs its own process and tool usage** — *it* decides
> the steps.

**In one sentence:** an agent is a model that doesn't just answer — it *does*, using tools
and feedback from the environment until the goal is reached.

## ⚙️ The core loop

```mermaid
flowchart LR
    A[🎯 Goal / prompt] --> B[🧠 Think & plan]
    B --> C[🔧 Call a tool<br/>read · edit · shell · search]
    C --> D[👁️ Observe the result<br/>ground truth from environment]
    D --> B
    B -->|task done / stop condition| E[✅ Final answer]
```

> ⚠️ **Ground truth matters**: at each step the agent must check *real* results (tool
> output, test results, code execution) — not what it *imagines* happened. This is the
> main defense against [👻 hallucinations](3-hallucinations-definition.md).

## 🧱 Building block: the augmented LLM

The foundation of every agent is a plain LLM **augmented** with:

| Augmentation | 🎯 Purpose |
|---|---|
| 🔧 **Tools** | Act on the world: files, commands, APIs |
| 🗄️ **Retrieval** | Bring in data it doesn't know (RAG, docs) |
| 🧠 **Memory** | Keep context across steps/sessions ([context window](README.md)) |

The model itself *generates search queries, selects tools, and decides what to keep*.

## ⚖️ Workflow vs. Agent (when to use which)

| | 🔀 **Workflow** | 🤖 **Agent** |
|---|---|---|
| **Steps** | Fixed, predefined by code | Chosen dynamically by the model |
| **Best for** | Well-defined, predictable tasks | Open-ended problems, unpredictable # of steps |
| **Tradeoff** | ✅ Predictable, consistent, cheaper | ⚠️ Flexible but higher latency/cost |
| **Control** | You keep control | You must **trust** its decisions |

> 🧭 **Anthropic's advice:** find the **simplest solution first** — often a single
> optimized LLM call with retrieval and examples is enough. Add agentic complexity
> **only when it demonstrably improves outcomes**.

Common workflow patterns (before jumping to full agents): 🔗 prompt chaining · ↔️ routing
· ⚡ parallelization (sectioning/voting) · 🎼 orchestrator-workers · 🔄 evaluator-optimizer.

## 📋 Agent lifecycle

1. 🗣️ Starts with a **command or discussion** with the human → task becomes clear.
2. 🗺️ **Plans and operates independently** (may come back for info/judgment).
3. 👁️ Gets **ground truth from the environment** at every step (tool results, execution).
4. 🛑 Can **pause at checkpoints** or on blockers for human feedback.
5. ⏹️ Ends on completion — always with **stopping conditions** (max iterations, budget).

## ⚠️ Risks (why you configure it)

- 💰 **Higher costs** — many model calls per task.
- 🦠 **Compounding errors** — a mistake early poisons later steps
  (see [point 3](3-hallucinations-definition.md)).
- 🛡️ Anthropic recommends **extensive testing in sandboxed environments** + guardrails
  (permissions — see [point 5](5-agent-configuration-definition.md)).

## ✅ The 3 principles for building/using agents (Anthropic)

1. 🪶 **Simplicity** — keep the design simple; don't add complexity for its own sake.
2. 🪟 **Transparency** — show the agent's planning steps (make it explain *why*).
3. 🔧 **Tool design (ACI)** — invest in tools & their documentation as much as in prompts:
   clear descriptions, examples, error-proof arguments ("poka-yoke"), tested usage.

> 💡 In practice Anthropic spent **more time optimizing tools than the overall prompt**
> when building their coding agent.

## 🆚 Agent vs. simple chat (the difference)

| 💬 Simple chat | 🤖 Agent |
|---|---|
| 1 prompt → 1 answer | 1 goal → many steps |
| No actions | Reads/edits files, runs commands |
| You do the work between answers | It chains the work itself |
| No external data | Pulls live data via tools |

## 🗂️ Agent catalog by complexity (💡 expert · ✅ recommended for · 🚫 avoid for)

> 📜 **LEMA:** *always be checking which harness/agent is the **lightest**, the most
> **customizable**, and the most **compatible with your models** — the landscape changes
> fast; re-evaluate often.*

Ordered lightest → heaviest. "Complexity" = how much context/tokens/power it consumes.

### 🟦 OpenCode (built-ins)

| Agent | Level | 💡 Experts in | ✅ Recommended for | 🚫 Avoid for |
|---|---|---|---|---|
| **Explore** | 🟢 subagent · light | Searching & reading code (read-only) | Locating code fast, quick lookups | Anything that needs edits |
| **Plan** | 🟢 subagent · light | Exploring + designing without editing | Planning the implementation first | Executing the plan |
| **General** | 🟡 subagent · mid | Research + multi-step, broad tools | Multi-step research needing action | Deep delegation chains (limited by `experimental.subagent_depth`) |
| **Build** | 🔴 primary · heavy | Everything: edit, shell, full workspace | The main coding work of the session | Pure read-only research — wastes context; delegate to Explore |

### 🟩 Claude Code (built-ins)

| Agent | Level | 💡 Experts in | ✅ Recommended for | 🚫 Avoid for |
|---|---|---|---|---|
| **Explore** | 🟢 subagent · light | Fast codebase search (skips CLAUDE.md → cheap & fast) | quick / medium / very thorough exploration | Edits of any kind |
| **Plan** | 🟢 subagent · light | Designing implementation plans | Plan mode designs | Execution |
| **general-purpose** | 🟡 subagent · mid | Complex multi-step: explore **and** modify | Dependent multi-step tasks | Narrow tasks a specialist handles better |
| **claude** (catch-all) | 🔴 primary · heavy | All tools, background sessions | Fallback when nothing fits | Read-heavy narrow tasks (context pollution) |
| **helpers** (`web-fetch`, `claude-code-guide`...) | ⚪ tiny | One job each, usually on Haiku | Cheap web reads, tool questions | Real work — they're utilities |

### 🟨 Codex (built-ins)

| Agent | Level | 💡 Experts in | ✅ Recommended for | 🚫 Avoid for |
|---|---|---|---|---|
| **explorer** | 🟢 subagent · light | Read-heavy codebase exploration | Mapping code, gathering evidence | Edits |
| **worker** | 🟡 subagent · mid | Execution: implementation & fixes | Fixing once the problem is understood | Researching before understanding |
| **default** | 🔴 primary · heavy | General-purpose fallback | When no agent fits | Overuse on narrow tasks |

**Codex model tiers** (match agent ↔ model):

| Model | 🎯 Use for |
|---|---|
| `gpt-6.3-astra` | Complex investigations spanning several services |
| `gpt-6.2-sol` | Everyday agents that plan, use tools, check their work |
| `gpt-6-luna` | Fast, narrow, high-volume/low-cost work |

### 🟪 Kilo Code (main built-ins)

| Agent | Level | 💡 Experts in | ✅ Recommended for | 🚫 Avoid for |
|---|---|---|---|---|
| **ask** | 🟢 light | Answering without changing the code | Explanations, learning, investigation | Edits |
| **plan** | 🟢 light | Design; it only edits plan files | Planning before building | Executing the plan |
| **code** (default) | 🔴 heavy | Everything: full tool access | Features and debugging | Questions that only need reading |

Source: [Kilo Code — Using agents](https://kilo.ai/docs/code-with-ai/agents/using-agents)

### ⚖️ Cross-cutting rules (all tools)

- 💸 **Subagents consume more tokens** than single-agent runs (each does its own
  model+tool work) — but they **protect the main thread** from *context pollution/rot*
  by returning **summaries instead of raw noise** (logs, stack traces, search results).
- ⚡ **Parallelize read-heavy work** (exploration, tests, triage, summaries).
- ⚠️ **Be careful parallelizing write-heavy work** — agents editing the same code
  conflict and add coordination overhead.
- 🪶 Rule: **delegate only when it saves tokens or context** vs. doing it in the main thread.

## 🛠️ The harness is what unlocks the agent (⚠️ emphasis)

> 🎯 **The model is the engine; the harness is the car.** The same engine in a bad
> chassis performs badly — and a great chassis with a bad engine doesn't move. **You get
> the maximum benefit only when the harness is well configured.**

Why the harness matters more than people think:

| ⚙️ Harness config | 🚀 What it unlocks |
|---|---|
| 📄 Instructions (`AGENTS.md`/`CLAUDE.md`) | Agent works **without re-prompting** every rule ([point 5](5-agent-configuration-definition.md)) |
| 🔒 Permissions/policies | Agent can **act autonomously safely** (it knows its boundaries) |
| 🤖 Model per agent/task | Light work on light models → **cheaper + faster**; hard work on strong models |
| 🔢 Budgets (steps, tokens, compaction) | No runaway cost or **context rot** mid-task |
| 🧩 Subagent routing | Main thread stays clean → **longer, more reliable sessions** |
| 📚 Docs/references wired in | Agent **reads the docs itself** instead of you pasting them |

A poorly configured harness = you re-explain everything every session, the agent burns
tokens on the wrong model, pollutes its context, and stops early. A well configured
harness = **the same model delivers dramatically better results.**

> 📜 Remember the lema: constantly review **which harness is lightest, most
> customizable, and most compatible with your models** — configure it well, and the
> agent does its job without prompting it.

## 📚 Annexes (Sources)

1. **Anthropic** — *Building effective agents* (workflows vs agents, augmented LLM,
   agent loop with ground truth, when to use/not use, 3 principles, ACI/tool design,
   compounding errors + sandboxing).
   <https://www.anthropic.com/engineering/building-effective-agents>
2. **OpenAI** — *Agents* guide (agents plan and complete tasks with tools, work with
   other agents, maintain context across steps; runtime options).
   <https://platform.openai.com/docs/guides/agents>
3. **OpenCode** — *Agents* (agent = system prompt + model + permissions; primary vs
   subagent modes, background child sessions).
   <https://opencode.ai/docs/agents/>
4. **Claude Code** — *Create custom subagents* (built-ins Explore/Plan/general-purpose/
   claude and helpers, model routing, tool restrictions, context preservation).
   <https://code.claude.com/docs/en/sub-agents>
5. **OpenAI Codex** — *Subagents* (built-ins default/worker/explorer, context
   pollution & context rot, parallel read-heavy vs write-heavy, model tiers
   astra/sol/luna, custom TOML agents).
   <https://developers.openai.com/codex/agent-configuration/subagents>

---
*🗓️ Consolidated: 2026-12-31.*
