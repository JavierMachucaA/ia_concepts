# 4 — ⚖️ mstack

| | |
|---|---|
| **Author** | Manju Nani |
| **Repository** | [manjunani/mstack](https://github.com/manjunani/mstack) — MIT, **4 ⭐** |
| **Lens** | The verdict comes from a script, not from the model |
| **Checked** | 2026-12-31; last push 2026-12-20 |

> ⚠️ There are **several projects called "mstack"**. This page is about `manjunani/mstack`. It has a very small
> community, so review the code yourself before trusting it.

## 💡 Idea

The model must not grade its own work. Each skill runs a script and ends in one of four states:

| State | Meaning | What to do |
|---|---|---|
| ✅ `pass` | Checked and correct | Continue |
| ❌ `fail` | Checked and incorrect | Fix |
| ❓ `not verified` | It could not be checked | **Does not count as a pass** |
| 🧱 `blocked` | Something is missing | Unblock |

The third one is the most useful. Many agents turn "I could not test it" into "done".

## ⚙️ Structure

`plan → build → verify → review → commit → land`

- **Base:** `core` + `dev` packs (19 skills).
- **Optional:** 44 more packs for design, data, operations, industries, and others.

| You say | Skill |
|---|---|
| "Is it safe to commit?" | `verify` |
| "Delete the old folder" | `safe-delete`: shows, moves to a trash folder, gives an undo command |
| "Only touch `src/billing`" | `scope-lock` |
| "I'm stopping for today" | `handoff` |
| "Is this skill safe?" | `skill-check` |

## ✅ Recommended for · 🚫 Avoid for

| ✅ | 🚫 |
|---|---|
| Work that needs explicit evidence | Critical use without reviewing the code |
| Learning to design verifiable skills | Installing all the packs |
| Checks that can be automated | Subjective decisions, such as visual design |

## ⚠️ Keep in mind

- It needs Python 3.
- Its tested path is **Claude Code**. The author says that running it in Codex is not tested end to end.
- The guard hook only works in Claude Code. In other harnesses it is only an instruction.
- A script that passes proves only *what the script checks*.

## 💎 What to copy even if you do not install it

Add this to your `AGENTS.md`:

```markdown
Finish each task with one state: PASS, FAIL, NOT VERIFIED, or BLOCKED.
Include the command you ran and its result. NOT VERIFIED is never PASS.
```

➡️ Next: [Karpathy guidelines](5-karpathy-guidelines.md)
