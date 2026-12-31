# 3 — 🚢 gstack

| | |
|---|---|
| **Author** | Garry Tan, President and CEO of Y Combinator |
| **Repository** | [garrytan/gstack](https://github.com/garrytan/gstack) — MIT, ~147k ⭐ |
| **Lens** | From idea to release, with evidence |
| **Checked** | 2026-12-31, version 1.116.2.0 |

## 💡 Idea

Commands that cover the life of a product: question the idea, review the changes, and open a pull request that
says **what was checked**.

## ⚙️ Main commands

```mermaid
flowchart LR
    A["/office-hours<br/>Is it worth building?"] --> B["/autoplan<br/>One plan to approve"] --> C["You build"] --> D["/review<br/>Find and fix"] --> E["/gstack-ship<br/>Tests, docs, PR"]
```

| Command | What it does |
|---|---|
| `/office-hours` | Finds the point on which the idea depends, and writes a design document. No code |
| `/plan-ceo-review` · `/plan-eng-review` | Question the product / look for technical gaps |
| `/review` | Reviews the branch, fixes provable bugs, asks about design decisions |
| `/gstack-ship` | Tests, docs, search for keys, push, and pull request |
| `/careful` | Asks before commands such as `rm -rf`, force-push, or `DROP TABLE` |
| `/freeze` | Keeps edits inside one folder |

## 🔬 What its own tests say

This is its most valuable feature: it **publishes results that do not favor it**.

| Skill | Result against the same model without gstack |
|---|---|
| `/review` | Unclear |
| `/gstack-ship` | No benefit shown |
| `/qa` | Tie, at about twice the cost → **removed** |
| `/design-review` | Lost → **removed** |

> 📝 **Update to the original notes:** they described gstack by its *browser QA*. In this version `/qa` was
> removed from the core. Browser skills are still available as optional packs.

## ✅ Recommended for · 🚫 Avoid for

| ✅ | 🚫 |
|---|---|
| Founders and small teams | Teams with an established release process |
| Deciding *whether* to build something | Deep debugging (see pstack) |
| Pull requests with evidence | Repositories where the agent must not push |

## ⚠️ Keep in mind

- **Windows:** only basic support. It needs Git, Bun, and Node.js.
- Setup adds hooks to `~/.claude/settings.json`. Make a copy first.
- The command guard can miss cases. It does not replace permissions or backups.
- `/gstack-ship` **pushes**. Asked to release, it also merges and deploys.

## 💎 What to copy even if you do not install it

1. Question the idea before building.
2. A pull request says what was tested and how to undo it.
3. Remove the tools that do not prove their value.

➡️ Next: [mstack](4-mstack.md)
