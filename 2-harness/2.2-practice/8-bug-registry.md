# 8 — 🐞 Bug Registry: Do Not Repeat the Same Mistake

> A proposed design, based on known practices. It has not been tested on a real project yet.

## 📌 Idea

An agent does not remember the previous session unless something is written down. A registry turns each error
into a **defense**. Google's SRE teams do this with *postmortems*: a record of the incident, its impact, its
root cause, and the actions that prevent it from happening again [1].

> 💡 **In one sentence:** writing down the bug is not the goal; the goal is that something **stops it** next time.

## 🔁 The cycle

```mermaid
flowchart LR
    A["🐞 Bug"] --> B["🧪 Test that<br/>reproduces it"] --> C["🔧 Fix"] --> D["🔍 Root cause"]
    D --> E["🛡️ Strongest<br/>possible defense"] --> F["📝 Registry"]
    F -.->|"consulted before the next task"| A
```

## 🛡️ Which defense?

Choose the **highest one possible**. A note depends on the agent reading it; a test does not.

| Level | Defense | Example |
|---|---|---|
| 🥇 1 | Make it impossible | A type, a database constraint, a permission |
| 🥈 2 | Detect it automatically | Regression test, lint, hook, CI |
| 🥉 3 | Rule in `AGENTS.md` | "Dates are stored in UTC" |
| 4 | Entry in the registry only | A rare case, still being studied |

> ⚠️ Do not turn every bug into a rule. Long rules files cost more and do not generally improve results
> ([evidence](4-usage-audit.md#-what-the-evidence-says)).

## 📁 Structure

```text
docs/bugs/
├── INDEX.md              one line per bug: the agent reads this
└── 0007-utc-dates.md     the detail: read only if it is relevant
```

**`INDEX.md`**

```markdown
| ID | Area | Symptom | Root cause | Defense | Status |
|----|------|---------|------------|---------|--------|
| 0007 | reports | Totals off by one day | Local time mixed with UTC | Test `reports/utc.test` | closed |
```

**Each entry**

```markdown
# 0007 — Totals off by one day
- Date / area / severity:
- Symptom: what was seen, with the exact error message
- Reproduce: steps or test
- Root cause: why it happened, not only where
- Why it was not detected earlier:
- Fix: commit or PR
- Defense: level 1–4, and where it is
- Failed attempts: what was tried and did not work
```

- 🔎 **Exact error message:** it is what the agent will search for.
- 🧱 **Failed attempts:** they prevent the most expensive mistake, trying the same thing again.
- 🤝 **No blame:** describe the cause, not the person or the model.
- 🔒 **No secrets or client data:** the registry is in Git.

## 🤖 Make it work on its own

```markdown
## Bugs
- Before fixing a bug, search `docs/bugs/INDEX.md` by area and error message.
- Every fix starts with a test that fails.
- When you finish, propose an entry and the strongest possible defense. Wait for my approval.
- If a closed bug returns, reopen it: the defense was not enough. Move it up one level.
```

| Part | 🤖 Automatic | 👤 You |
|---|---|---|
| Search for similar bugs | ✅ | |
| Write the test and the draft entry | ✅ | Review |
| Run the tests in CI | ✅ | |
| Add a permanent rule | Proposes | **Approve** |
| Remove old rules | Proposes | **Approve** |

**Why approve?** A wrong lesson repeats in every session. "Self-sustaining" should mean that it *detects and
proposes* on its own, not that it changes its own rules without control.

Some harnesses also have their own memory: Claude Code, for example, can save what it learns from your
corrections [2]. It is useful, but it belongs to one tool. The registry in Git works for all of them.

## 📊 Is it working?

Review it once a month:

| Metric | What you want |
|---|---|
| Bugs that came back | 0 |
| Bugs closed with a level 1 or 2 defense | Most of them |
| Rules added and removed | Both: if you only add, the file grows without limit |
| Areas with more bugs | A candidate for redesign |

## 🧪 Try it

1. Take the last 3 bugs you fixed, and write one entry for each.
2. Did any of them have the same cause?
3. Add one regression test for the most expensive one.
4. In a new session, describe the symptom **without mentioning the registry**. Does the agent find the entry?

## 📚 Sources

1. Google SRE — [Postmortem culture](https://sre.google/sre-book/postmortem-culture/)
2. Claude Code — [Memory](https://code.claude.com/docs/en/memory)
3. Shinn et al. — [Reflexion](https://arxiv.org/abs/2303.11366): agents that write down reflections on their errors
   and use them in the next attempt improved in the authors' tests

⬅️ Back: [Harness module](../README.md)
