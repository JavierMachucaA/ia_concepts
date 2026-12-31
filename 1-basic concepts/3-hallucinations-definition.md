# 3 — 👻 Hallucinations and Limitations

> 📖 Defined from official sources (see [Annexes](#-annexes-sources)).

## 📌 Definition

A **hallucination** is a response that sounds confident and plausible but is factually
false: the model invents facts, citations, code, or APIs that don't exist — and presents
them exactly like correct answers.

Why it happens: an LLM predicts the *most likely* next token; it has no internal check
for truth. **Limitations** complement this:

- 🧽 No memory between context windows.
- 👁️ It can't see your screen/project unless you paste it.
- 📅 Its knowledge ends at a **cutoff date**.
- 🎲 Outputs are non-deterministic (OpenAI); giving **permission to express uncertainty**
  reduces speculation (Anthropic).

> 💡 **In one sentence:** the model always answers; it doesn't know whether the answer is true.

## ⚠️ Why it matters

1. 🎭 **It fails silently** — an error looks identical to a correct answer. That's the risk.
2. 🦠 **Errors compound in a harness**: each response becomes the context of the next
   prompt. One early hallucination contaminates every following step:

```mermaid
flowchart LR
    A[💬 Prompt 1] --> B[👻 Hallucinated answer]
    B --> C[💬 Prompt 2<br/>carries the error] --> D[👻 Worse answer] --> E[💥 Compounded cost:<br/>more corrections + tokens]
```

3. 📏 Official docs make it a **measurement problem**, not a vibe: success criteria must be
   **specific and measurable**, not "good responses" (Anthropic).

## 📐 How to measure it

### The concept in plain words

> 🧪 **Measurement = compare what the model answers against what you already know is true.**

That's it. You don't need math, benchmarks, or IT knowledge: it's the same thing you'd do
with a **new employee on their first day** — you don't trust their work blindly, you give
them a few tasks whose correct result you already know, you check how many they got right,
and from that number you decide how much supervision they need.

The number we track is the **verification rate**:

```
                    ❌ answers you had to correct
Verification rate = ──────────────────────────────── × 100
                     ✅ total answers you checked
```

### 🛠️ The method, step by step (worked example)

**Scenario:** you just started using an AI agent to answer questions about *your own project*.

**Step 1 — Pick 10 questions whose answer you already know.**
Example for a small web project:

| # | ❓ Question | ✅ You know the answer is |
|---|---|---|
| 1 | What database does the project use? | PostgreSQL 15 |
| 2 | What command runs the tests? | `npm test` |
| 3 | Where do the API routes live? | `src/api/handlers/` |
| 4 | Which package manager do we use? | `pnpm` |
| 5 | What frontend framework? | React 18 |
| 6 | What port does the dev server use? | 3000 |
| 7 | Which linter is configured? | ESLint |
| 8 | Where are the DB migrations? | `src/db/migrations` |
| 9 | Which CI provider runs the pipelines? | GitHub Actions |
| 10 | What's the minimum Node.js version? | 20 |

**Step 2 — Ask the agent all 10 (no hints, as you normally would).**

**Step 3 — Check each answer against your known truth:**

| # | 🤖 Agent said | ✅ Truth | Result |
|---|---|---|---|
| 1 | PostgreSQL 15 | PostgreSQL 15 | ✅ |
| 2 | `npm test` | `npm test` | ✅ |
| 3 | `src/routes/` | `src/api/handlers/` | ❌ wrong → you corrected it |
| 4 | `pnpm` | `pnpm` | ✅ |
| 5 | React 18 | React 18 | ✅ |
| 6 | 8080 | 3000 | ❌ wrong → you corrected it |
| 7 | ESLint | ESLint | ✅ |
| 8 | `src/db/migrations` | `src/db/migrations` | ✅ |
| 9 | GitLab CI | GitHub Actions | ❌ wrong → you corrected it |
| 10 | Node 20 | Node 20 | ✅ |

**Tally:** ✅ 7 correct · ❌ 3 wrong

**Step 4 — Compute:**

```
Verification rate = 3 wrong ÷ 10 checked × 100 = 30%  ⚠️ high
```

**Step 5 — Act on the number:**

> ⚠️ These limits are a practical starting point of this guide, **not an official standard**. With 10
> questions, one more or one fewer error can be luck. Lower is better: this rate counts *errors*.
> To go further, see [Evals](../3-mechanisms/3.1-theory/5-evals.md).

| 📊 Rate | 🚦 Meaning | 🛠️ What you do |
|---|---|---|
| <span style="color:red">**> 20%**</span> | The agent misunderstands your project | 🔧 Fix the **config file** (point 5): add missing context ("tests = `npm test`", "API routes live in ...") — most errors here are *missing context*, not a "dumb" model |
| <span style="color:darkorange">**10–20%**</span> | Acceptable, some gaps | ➕ Add the missing rules, re-run the same 10 questions |
| <span style="color:green">**< 10%**</span> | ✅ You can trust it for this task type | 🟢 Verify only high-stakes answers; keep the 10 questions as a **regression test** |

**Step 6 — Re-measure whenever something changes** (new prompt wording, new model,
config edit). Same 10 questions, same tally. If the number got worse, the change hurt.

> 💡 **Why these 10 questions and not more?** Because they're your *permanent exam*:
> cheap to run, they give you a comparable number over time. When you scale to real
> work, automate the same idea — that's what official "evals" are: your 10 questions,
> but generated in bulk and graded by script (exact match / accuracy / rubrics).

### 🛡️ How to reduce the rate (once measured)

- 📎 Ask for **quotes/citations** from the source document and verify them (grounding).
- 🙋 *"If the data is insufficient, say so rather than speculating"* (Anthropic).
- ✅ **Self-check**: *"Before you finish, verify your answer against ..."*.
- 🧩 Missing context? Write it in the **config file** (see [point 5](5-agent-configuration-definition.md)) so it's always there — no re-prompting.

### ⏳ When to worry about the number

- 🔴 **High stakes** (code → data you publish, medical/legal/financial): verify **every**
  answer, regardless of the rate.
- 🟡 **Low stakes** (drafts, exploration): verify at the **end**, not per line.
- 🟢 **Rate stable and < 10% + your prompts passed the exam**: relax — but re-run the
  exam on every prompt/model change (OpenAI: pin the model snapshot, run evals on change).

⏳ **Effect on performance:** every extra correction round = more tokens (💰 cost) + more
polluted context (🗑️ worse next answers).

> ✅ **Rule of thumb:** verify **early**, not at the end — the quality of each response
> affects the performance of the whole session.

## 📚 Annexes (Sources)

1. **OpenAI** — *Prompt engineering* (non-determinism, knowledge cutoff, context window,
   "run evals when you change the prompt or switch snapshots", pin model snapshots).
   <https://platform.openai.com/docs/guides/prompt-engineering>

2. **Anthropic** — *Prompting best practices* (self-check instruction, grounding with
   quotes from documents, role/context guidance).
   <https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices>

3. **Anthropic** — *Define success criteria and build evaluations* (specific/measurable
   criteria, held-out test sets, exact match / F1 / rubric evals, automate + volume).
   <https://platform.claude.com/docs/en/test-and-evaluate/develop-tests>

4. **Anthropic** — *Best practices for prompt engineering* ("give permission to express
   uncertainty": "If the data is insufficient to draw conclusions, say so rather than
   speculating"; troubleshooting hallucinations; common mistakes).
   <https://claude.com/blog/best-practices-for-prompt-engineering>

---
*🗓️ Consolidated: 2026-12-31.*
