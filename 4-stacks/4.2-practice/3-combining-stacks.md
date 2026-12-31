# 3 — 🧬 Combining Stacks

## 📏 The rule

> **One director, a few specialists, and your project rules on top.**

```mermaid
flowchart TB
    A["📁 Your AGENTS.md<br/>has the last word"] --> D["🎬 One director<br/>pstack OR gstack"]
    D --> S["🔧 1–3 individual skills<br/>for what is missing"]
    H["🔒 Harness permissions"] -.limit everything.-> D
    H -.-> S
```

## 🍱 Combinations to try

| Name | Mix | For |
|---|---|---|
| 🪶 **Light** | Your minimal rules + the 4 states of mstack, as text | Almost everyone |
| 🔬 **Engineering** | Your rules + pstack | Complex code |
| 🚢 **Product** | Your rules + gstack | From idea to release |
| 🔁 **Pull requests** | Your rules + `file-pr` and `babysit-pr` | Teams on GitHub |

They are starting hypotheses; confirm them with the [one-week trial](2-choosing-a-stack.md#-one-week-trial).

## 📄 The "Light" combination, ready to copy

It installs nothing and works in any harness that reads `AGENTS.md`:

```markdown
# Way of working
- State your assumptions. If a doubt changes the result, ask first.
- Make the smallest change that solves the request. Do not touch unrelated code.
- For a bug: reproduce it, find the cause, fix it, and prove that it no longer happens.
- Do not weaken or delete tests to make them pass.

# Closing
Finish with: what changed, how it was checked, what is pending, and one state:
PASS | FAIL | NOT VERIFIED | BLOCKED. NOT VERIFIED is never PASS.
```

## 🚦 If you install more than one

Say in `AGENTS.md` who does what:

```markdown
# Skills
- Work and debugging: pstack.
- Pull requests: `file-pr`. Do not use other skills to create them.
- If a skill contradicts this file, follow this file and tell me.
- Never merge or deploy without my approval.
```

The last rule must **also** be a permission. An instruction alone does not guarantee it.

## 🚨 Signs of too much

- Two skills respond to the same request.
- The agent explains its process more than it advances.
- You do not know where a behavior comes from.
- An empty session already uses a noticeable part of the context.

**Fix:** disable everything, go back to "Light", and add one thing at a time.

➡️ Next: [Checklists](4-checklists.md)
