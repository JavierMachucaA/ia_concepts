# 4 — 📊 Usage Audit: What Do I Really Use?

> 🗓️ Snapshot: **2026-12-31**, one machine, read from the local session logs. Only counts were extracted:
> no prompts, project names, or paths.

## 📌 Idea

Before you design a harness, measure how you work today. **Usage is not usefulness:** these numbers show where
the work happens, not which tool gives better results.

## 📈 The numbers

| | Claude Code | OpenCode | Codex | Pi |
|---|---:|---:|---:|---:|
| First log found | 2026-11-04 | 2026-11-19 | 2026-10-14 | 2026-12-21 |
| Active days | 22 | 16 | 24 | 9 |
| Sessions | 106 | 81 | 82 ¹ | 90 ² |
| My messages | **1,425** | 436 | Not complete ³ | 532 |
| Tokens processed ⁴ | **3,333 M** | 613 M | 279 M | 461 M |
| Input served from cache | 98% | 90% | 94% ³ | 97% |

1. Without 36 automatic review threads. 77 of the 118 total threads came from the IDE extension.
2. 48 of the 90 have one message or none: mostly short or automated runs.
3. Only 18 of 118 session files were readable without decompressing them.
4. Mostly **cache reads**, which are much cheaper. Do not read this as cost.

**Limits:** each tool counts in its own way, the periods are different, and old logs may have been deleted
(Claude Code removes them after 30 days by default).

## 🔍 What it says

| Finding | 🎯 Consequence |
|---|---|
| Claude Code has the most interactive work | It is the main harness: configure it first |
| Codex has the most active days, mostly from the IDE | Keep it for bounded tasks inside the editor |
| Pi grew fast, with many one-message runs | Good for experiments and automation |
| OpenCode is used with several providers | Good for comparing models, but **check each provider's data policy** |
| Half of the measured Claude Code sessions (54 of 102) passed 150k tokens of context | **The clearest improvement:** close sessions earlier |

## 🌍 What the evidence says

| Evidence | Result | 🛠️ What I do with it |
|---|---|---|
| Same model, only the harness changed [1] | 52.8 → 66.5 on Terminal-Bench 2.0 | Improve the harness before changing the model |
| Same benchmark, different machine resources [2] | Up to 6 points of difference | Ignore small gaps in rankings |
| Context files such as `AGENTS.md` [3] | No general improvement in success; over 20% more cost | Keep only non-obvious rules, no repository overview |
| Developers estimating their own speed (early 2025) [4] | Felt 20% faster; were 19% slower | Measure; do not trust the feeling |

[1] is a vendor writing about its own product, and [4] used older tools. No source here proves that one of these
four harnesses is the best.

## 🧩 One role per tool

```mermaid
flowchart TD
    R["📄 Shared base<br/>AGENTS.md + skills + MCP"] --> C["Claude Code<br/>main, long work"]
    R --> X["Codex<br/>bounded tasks in a sandbox"]
    R --> O["OpenCode<br/>compare models"]
    R --> P["Pi<br/>experiments, automation"]
```

- 📄 **Share the knowledge, not the configuration.** Rules and skills are portable; permissions are not.
- 🔒 **Each harness needs its own permissions.** See [Data privacy layer](5-data-privacy-layer.md).
- 🔁 **Cross-review:** one harness writes, another one reviews with a different model.

## 📝 What is missing: usefulness

The logs do not say whether the result was good. For two weeks, write one line per task:

```markdown
| Date | Harness | Model | Task type | Accepted without corrections? | Minutes |
|------|---------|-------|-----------|-------------------------------|---------|
```

With 10 or more tasks per harness you can compare. For a fair test, use the
[scorecard](1-config-profiles.md#-scorecard) with the same tasks.

## 🔄 Repeat it

- OpenCode: `opencode stats --all --models --tools`
- Claude Code: `/usage` and `/insights`
- Codex and Pi: session files in `~/.codex/sessions` and `~/.pi/agent/sessions`

> ⚠️ Those logs contain your prompts and the files the agent read. Extract **counts**, and never publish them.

## 📚 Sources

1. LangChain — [Improving Deep Agents with harness engineering](https://blog.langchain.com/improving-deep-agents-with-harness-engineering/)
2. Anthropic — [Quantifying infrastructure noise in agentic coding evals](https://www.anthropic.com/engineering/infrastructure-noise)
3. Gloaguen et al. — [Evaluating AGENTS.md](https://arxiv.org/abs/2602.11988)
4. METR — [Early-2025 AI and experienced open-source developers](https://metr.org/blog/2025-07-10-early-2025-ai-experienced-os-dev-study/)

➡️ Next: [Data privacy layer](5-data-privacy-layer.md)
