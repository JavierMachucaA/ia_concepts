# 2 — ✍️ Prompting: A Simple but Complete Definition

> 🎤 Defined through an interview and consolidated from official sources (see [Annexes](#-annexes-sources)).

## 📌 Definition

A **prompt** is the instruction you give to an LLM to tell it *who* it should be,
*what* it should work on, *with what information*, and *how the answer should look*.

**Prompting** is the craft of structuring those instructions so the model consistently
produces the output you need. A vague prompt gives a generic answer; a well-structured
prompt gets you what you want in one shot.

> 💡 **In one sentence:** a prompt translates your intent into instructions a model can follow.

## 🧩 Anatomy of a good prompt

Every good prompt answers **six** questions:

```mermaid
flowchart TB
    P[✍️ Your prompt] --> R[1 🎭 Role]
    P --> C[2 🧳 Context]
    P --> T[6 🎯 Task — scope]
    P --> O[3 🎯 Objective]
    P --> F[4 📐 Format]
    P --> L[5🚧 Constraints]
    O --> OUT[📤 Consistent output]
    F --> OUT
    L --> OUT
```

### 1. 🎭 Role (`role`)

**Who the model should be.**

- 👤 Defines the perspective, expertise, and tone: *"You are a senior backend engineer..."*
- 🎯 A role frames the domain so answers come with the right vocabulary and standards.
- ⚠️ Caution: don't over-constrain it. A simple role works better than an exaggerated one
  ("world-class expert who never makes mistakes" can limit usefulness).

### 2. 🧳 Context (`context`)

**The information the model needs that it cannot know by itself.**

- 📎 Background data, the situation, the audience, the "why" behind the request.
- 👁️ The model only reacts to what is inside the prompt — it cannot see your screen,
  your project, or your intentions unless you paste them.
- 🧠 Explain *why* a rule exists: models make better judgment calls when they understand
  the goal behind the constraint.

### 3. 🎯 Objective (`objective`)

**What you want as a result.**

- 🏁 The task stated directly and explicitly: *"Extract all dates and amounts..."*
- 🔬 Be specific: the more concrete the goal, the fewer reinterpretations.
- 🚀 Don't assume the model will infer it — state it. Lead with action verbs
  (*Write, Analyze, Generate, Create*).

### 4. 📐 Format (`format`)

**How the answer should be shaped.**

- 📊 Output structure: table, JSON, bullet list, prose paragraph, length, language.
- 🖼️ Show instead of tell when possible: give **one example** of the desired output
  (one-shot), add more only if needed (few-shot).
- 🪞 Match your own prompt style to the desired output style (a structured prompt
  tends to produce a structured answer).

### 5. 🚧 Constraints (`constraints`)

**The boundaries the answer must respect.**

- 🚧 Explicit limits: word count, forbidden topics, dietary/budget/technical limits,
  what the model must **never** do.
- ✅ Prefer stating what **to do** instead of what not to do:
  *"Compose flowing paragraphs"* works better than *"Don't use lists"*.
- 🙋 Give permission to express uncertainty: *"If the data is insufficient, say so
  instead of guessing"* — this reduces hallucinations.

### 6. 🎯 Task (`task`) — scope and nesting

**What exactly the task is, and where it sits.**

Before writing the prompt, define the task itself:

- 🔗 **Is this task part of a larger task?** If yes, say so. The model performs better
  when it knows this step is one stage of a bigger workflow
  (*"This is step 2 of 3: summarize, then critique, then rewrite"*).
- 📍 **Is the objective inside or outside the provided context?**
  - 🟢 *Inside*: the goal is achievable with the data you pasted → the model can solve it.
  - 🔴 *Outside*: the goal requires information not in the context → you must either
    supply that data or explicitly authorize the model to ask for it / say it can't.
- 🎯 A focused task with clear boundaries produces better results than multiple
  objectives packed into one prompt.

## 📋 Quick template

```text
🎭 Role:        You are <persona/expertise>.
🧳 Context:     <background, data, audience, why this matters>.
🎯 Task:        This is <a standalone step / step N of M>. The goal is <objective>,
                which is <inside / outside> the context provided below.
🎯 Objective:   <what you want as a result, stated explicitly>.
📐 Format:      <output structure, length, language>. Example: <optional one-shot>.
🚧 Constraints: <limits, forbidden actions, permission to say "I don't know">.
```

## 💥 Common mistakes

- 🐘 **Over-engineering**: longer ≠ better. Add complexity only when it solves a problem.
- 🌫️ **Ambiguity**: leaving room for interpretation gives the model room to misinterpret.
- 🎪 **Using every technique at once**: pick what the task actually needs.
- 🔄 **Not iterating**: the first prompt rarely works perfectly — test and refine.

## 📚 Annexes (Sources)

1. **OpenAI** — *Prompt engineering* (guide: message roles, prompt structure with
   Identity / Instructions / Examples / Context, context window, reasoning-model
   advice: "clear goal, constraints, and output format").
   <https://platform.openai.com/docs/guides/prompt-engineering>

2. **Anthropic** — *Prompt engineering overview* (when to prompt-engineer; success
   criteria first; techniques index).
   <https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/overview>

3. **Anthropic** — *Best practices for prompt engineering* (definition of prompt
   engineering; be explicit, provide context and motivation, be specific —
   constraints/context/output structure/restrictions, examples, permission to
   express uncertainty; role-prompting caveat; common mistakes).
   <https://claude.com/blog/best-practices-for-prompt-engineering>

---
*🗓️ Consolidated: 2026-12-31. Interview-based structure (role, context, objective,
format, constraints + task scope) mapped to the sources above.*
