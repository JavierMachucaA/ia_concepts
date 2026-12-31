# 5 — 📏 Evals

## 📌 Definition

An **eval** is a test for an AI system: give it an input, then apply grading logic to its output to measure
success [1].

It extends the simple idea in [Hallucinations: how to measure](../../1-basic%20concepts/3-hallucinations-definition.md).

🏠 **Everyday example:** a driving test. The same route and the same criteria for everyone. "I think they
drive well" is not enough.

## 🧩 Vocabulary [1]

| Term | Meaning | Driving test |
|---|---|---|
| **Task** | One test with inputs and success criteria | "Park here" |
| **Trial** | One attempt at a task | First attempt |
| **Grader** | The logic that scores | The examiner |
| **Transcript** | Complete record of the attempt | The video |
| **Outcome** | Final state of the environment | Is the car parked? |
| **Suite** | Collection of tasks | The whole test |

> 🔑 **Transcript ≠ outcome.** The agent can say "your flight is booked". The outcome is whether the
> booking *exists in the database* [1].

## ⚖️ Three kinds of grader

| Grader | Good for | Weakness |
|---|---|---|
| 💻 **Code**: tests, exact match | Clear, verifiable results | Rejects valid but unexpected answers |
| 🤖 **Model**: another LLM with a rubric | Tone, clarity, open answers | Can be wrong; must be calibrated |
| 🧑 **Human** | Defining quality, difficult cases | Slow and expensive |

Use code when you can, a model when you must, and people to check the other two.

## 🔄 Cycle

```mermaid
flowchart LR
    A["Real failures"] --> B["Write tasks"] --> C["Measure baseline"] --> D["Change ONE thing"]
    D --> E["Measure again"] --> F{"Better, with no<br/>regressions?"}
    F -->|Yes| G["Keep"] --> A
    F -->|No| H["Discard"] --> D
```

## 🎲 Why repeat?

Results vary between runs. If a task passes 1 of 1, you know little. If it passes 5 of 5, you know more.

With 10 tasks, going from 7 to 8 correct **can be luck**. Repeat the trials or add tasks before you
celebrate.

## 📐 What to measure

| Dimension | Metric |
|---|---|
| ✅ Quality | % of tasks that pass |
| 🔁 Consistency | % that pass in *all* trials |
| 💰 Efficiency | Cost and time per **successful** task |
| 🛡️ Safety | Forbidden actions (target: 0) |

## 💡 A real, honest example

The **gstack** project compares its skills with the same model *without* them and publishes the losses. In its
own tests, `/qa` tied at about twice the cost and `/design-review` lost, so both were **removed** [2].

> **Lesson:** "more configuration" does not mean "better". Always compare with the simple version.

## 💥 Common mistakes

- Only testing easy cases, or only cases where it *should* act.
- Using the same examples to improve the prompt and to grade it.
- Looking only at the average and hiding a serious failure.
- Not reading the transcripts. Sometimes the test itself is wrong.

## 📚 Sources

1. Anthropic — [Demystifying evals for AI agents](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents)
2. gstack — [README and results](https://github.com/garrytan/gstack)
3. Anthropic — [Define success criteria](https://platform.claude.com/docs/en/test-and-evaluate/develop-tests)

🧪 Practice: [Eval template](../3.2-practice/2-eval-template.md) · ➡️ Next: [Caching and tokens](6-caching-tokens.md)
