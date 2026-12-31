# 5 — 🪶 Karpathy Guidelines

| | |
|---|---|
| **Author** | Jiayuan (Multica), **inspired by** observations from Andrej Karpathy |
| **Repository** | [multica-ai/andrej-karpathy-skills](https://github.com/multica-ai/andrej-karpathy-skills) — ~244k ⭐ |
| **License** | GitHub detects **no license** in the repository |
| **Lens** | Minimalism against overengineering |
| **Checked** | 2026-12-31; last push 2026-04-20 |

> 📝 Karpathy did not write or publish this file. It is based on a public post of his.

## 💡 Idea

One file with four principles, against three frequent faults: assuming without asking, overcomplicating, and
touching what was not requested.

| Principle | In practice | Test |
|---|---|---|
| 🤔 **Think before coding** | State assumptions, show options, ask | Did it hide any doubt? |
| 🪶 **Simplicity first** | The minimum code that solves the problem | Would a senior engineer say it is too complicated? |
| 🔪 **Surgical changes** | Touch only what is necessary | Does each line come from the request? |
| 🎯 **Goal-driven execution** | Success criteria, and a loop until verified | How do we know it is finished? |

## 🔄 The best trick: turn orders into goals

| Instead of... | Ask for... |
|---|---|
| "Add validation" | "Write tests for invalid inputs, then make them pass" |
| "Fix the bug" | "Write a test that reproduces it, then make it pass" |
| "Refactor X" | "The tests pass before and after" |

## ✅ Recommended for · 🚫 Avoid for

| ✅ | 🚫 |
|---|---|
| Starting out | If you need complete release workflows |
| Sensitive repositories | If your `AGENTS.md` already says the same |
| Any harness: it is only text | Exploratory prototypes, where asking too much slows you down |

## ⚠️ Keep in mind

- They are **instructions**: nothing enforces them.
- They favor caution over speed. For trivial tasks, use common sense.
- Without a declared license, reusing the literal text in a company is legally unclear. Writing the ideas in
  **your own words** avoids the problem.

## 💎 Your own version

```markdown
# Way of working
- State your assumptions. If a doubt changes the result, ask first.
- Choose the simplest solution that satisfies the request.
- Do not touch unrelated code. If you see another problem, mention it.
- Before starting, say how you will check that it works. Then check it.
```

➡️ Next: [tstack and others](6-tstack-and-others.md)
