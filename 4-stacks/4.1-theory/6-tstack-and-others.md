# 6 — 🔁 tstack and Others

Found during the research. Checked on 2026-12-31.

## 🔁 tstack

| | |
|---|---|
| **Author** | Theo (`t3dotgg`) |
| **Repository** | [t3dotgg/tstack](https://github.com/t3dotgg/tstack) — MIT, ~5.6k ⭐ |
| **Lens** | Taking pull requests to the end |
| **Works in** | Claude Code and Codex, according to its README |

| Skill | What it does |
|---|---|
| `file-pr` | A short pull request that starts with the problem |
| `babysit-pr` | Watches CI and review bots, and fixes real findings |
| `council` | Review by three models from different providers until they agree |
| `full-stop` | Takes it to "ready", and **you** merge |
| `full-send` | ⚠️ The same, but **it merges on its own** |
| `catch-up` | Gets you back into old work |

- ✅ **For:** repositories with many GitHub pull requests.
- 🚫 **Not for:** projects without GitHub, or where merging requires a person.
- **Needs:** GitHub CLI (`gh`); Python 3 for `babysit-pr`; `council` needs models from several providers.
- **Tip:** start with `file-pr` and `full-stop`. Leave `full-send` for when you trust your tests.

## 🧠 MemStack

[cwinvestments/memstack](https://github.com/cwinvestments/memstack) — MIT, ~430 ⭐, last push 2026-11-12.

Persistent memory and skills for Claude Code: a session diary and recall of facts. It solves *forgetting*, not
*the way of working*, so it complements a stack. First check whether your harness's own memory and a `plan.md`
are enough.

## ❓ estack and astack

| Name | Result |
|---|---|
| **estack** | Several small, unrelated projects (the largest: 12 ⭐, for Elixir). There is no single reference |
| **astack** | Not researched separately; your original notes already say there is no consolidated project |

> 🔎 With names like these, always note **`owner/repository`**. "mstack" alone can mean at least five projects.

➡️ Next: [Comparison](7-comparison.md)
