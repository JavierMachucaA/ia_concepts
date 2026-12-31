# 1 — 🔬 Evidence: What Is Known

> 🗓️ Reviewed on **2026-12-31**. It is a selection of sources read for this guide, not a systematic review.

## 📌 How to read a source

| Type | Trust | Ask yourself |
|---|---|---|
| 🟢 Controlled study | Higher | How many people? Which models? Is it old? |
| 🟡 Large survey | Medium | Does it measure facts or opinions? |
| 🟠 Company describing its own case | Low–medium | What does it sell? What does it not tell? |
| 🔴 Post without data | Low | Can I test it myself? |

A 🟠 or 🔴 source can be right. It only means: **test it before adopting it.**

## 📊 Findings

| Topic | Finding | Type |
|---|---|---|
| **Speed, early 2025** | Experienced developers took 19% **longer** with AI, and believed they were 20% faster [1] | 🟢 |
| **Speed, later study** | Signs of improvement, but the authors call it *"only very weak evidence"* because of selection problems [2] | 🟢 with limits |
| **Organizations** | AI amplifies what already exists; more delivery **and** more instability [3][4] | 🟡 |
| **`AGENTS.md`** | They do not generally improve success, and add over 20% to the cost. Specific instructions are followed; repository overviews do not help [5] | 🟢 |
| **Harness** | From 52.8 to 66.5 points in a benchmark without changing the model [6] | 🟠 |
| **Benchmarks** | Machine resources alone changed the result by up to 6 points [7] | 🟠 |
| **Several agents** | About 15× the tokens of a chat; less useful for code than for research [8] | 🟠 |
| **Context** | More tokens can reduce accuracy and recall [9] | 🟠 |

### The study that is often quoted incorrectly

The 19% is from **early 2025**, with experienced people on projects they knew very well. In the later study, for part of
the original group, the estimate was 18% **faster**, but with a range from 38% faster to 9% slower [2]. The honest
conclusion: **it depends, it is changing, and our own feeling is not a good measure.**

## 🤝 Where the sources agree

- Being able to **verify** matters more than being able to generate.
- **Small** changes are better than large ones.
- Knowledge must be **in the repository**.
- What must always happen goes in **code**, not in an instruction.
- First isolation, then autonomy.

## ⚔️ Where they do not agree

| Question | Position A | Position B | This guide |
|---|---|---|---|
| Must a person review the code? | Yes: Stripe | No: StrongDM | Yes, except for things that can be thrown away |
| Long `AGENTS.md`? | Vendors recommend describing the project | The study found no improvement [5] | Short: only what is not obvious |
| Spec for everything? | Yes: SDD tools | It depends on the size [10] | Depends on the size |

## ❓ What is not known yet

- What happens after years of code written by agents. OpenAI says that it does not know either [11].
- How much understanding a team loses.
- Which harness is best for **your** case. Only [your own test](../../2-harness/2.2-practice/1-config-profiles.md) can tell.

## 📚 Sources

1. METR — [Early-2025 AI and experienced developers](https://metr.org/blog/2025-07-10-early-2025-ai-experienced-os-dev-study/)
2. METR — [Uplift update, February 2026](https://metr.org/blog/2026-02-24-uplift-update/)
3. DORA — [State of AI-assisted Software Development 2025](https://dora.dev/research/2025/dora-report/)
4. DORA — [Balancing AI tensions](https://dora.dev/insights/balancing-ai-tensions/)
5. Gloaguen et al. — [Evaluating AGENTS.md](https://arxiv.org/abs/2602.11988)
6. LangChain — [Harness engineering](https://blog.langchain.com/improving-deep-agents-with-harness-engineering/)
7. Anthropic — [Infrastructure noise](https://www.anthropic.com/engineering/infrastructure-noise)
8. Anthropic — [Multi-agent research system](https://www.anthropic.com/engineering/multi-agent-research-system)
9. Anthropic — [Context windows](https://platform.claude.com/docs/en/build-with-claude/context-windows)
10. Birgitta Böckeler — [Spec-driven development](https://martinfowler.com/articles/exploring-gen-ai/sdd-3-tools.html)
11. OpenAI — [Harness engineering](https://openai.com/index/harness-engineering/)

➡️ Next: [Glossary](2-glossary.md)
