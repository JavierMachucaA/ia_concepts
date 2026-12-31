# 3 — ✅ Checklists and Audit

## 🆕 New project

- [ ] `AGENTS.md` has the test, build, and lint commands, and they **work**
- [ ] It says where the main code is
- [ ] It defines what "finished" means
- [ ] Secrets are outside the project or denied
- [ ] `git push` and deploy ask or are denied
- [ ] Default model chosen
- [ ] Only the MCP servers and skills this project needs
- [ ] The configuration is committed; personal files are ignored by Git

## ▶️ Before a long task

- [ ] New session and clean Git state
- [ ] Goal, limits, and acceptance criteria are written
- [ ] The agent can verify its own work
- [ ] There is a `plan.md` if it will take more than one session
- [ ] There is a limit on cost, steps, or time

## 🏁 Before accepting the work

- [ ] I read the diff, not only the summary
- [ ] The tests ran, and I saw the **result**
- [ ] No unrelated files changed
- [ ] No tests were deleted or weakened
- [ ] No keys or personal data in the diff

## 🔍 Monthly audit (~20 min)

| Check | Question | Action |
|---|---|---|
| 📏 Size | Does any rules file exceed 200 lines? | Split or delete |
| 💥 Conflicts | Do two files contradict each other? | Keep one |
| 🕸️ Dead rules | Do the commands and paths still exist? | Fix |
| 🔌 MCP and skills | Did I use it this month? | Disable it |
| 🔒 Permissions | Did I add "temporary" access? | Remove it |
| 💰 Cost | Which 3 tasks used the most? | Change the model or context |
| 📜 Motto | Is there something lighter or more compatible? | Test it with the scorecard |

Claude Code can look for outdated or contradictory instructions with `/doctor prompt-audit`.

## 🩺 Troubleshooting

| Symptom | Likely cause | First thing to check |
|---|---|---|
| Ignores a rule | Not loaded, vague, or contradictory | [Exercise 2](2-exercises.md) |
| Claude Code does not read `AGENTS.md` | A `CLAUDE.md` exists in the path | Import it with `@AGENTS.md` |
| Codex cuts off instructions | Over the 32 KiB limit | Split by folder |
| A permission has no effect | Rule order | In OpenCode, the last match wins |
| Gets worse over time | Full context | New session with a hand-off |
| Unexpected cost | Subagents inherit an expensive model | Set the model per agent |
| Asks for permission all the time | Safe commands not listed | Allow exact commands, not `*` |
| Says "done" without testing | No finish line | Add the check and ask for evidence |

⬅️ Back to the [module index](../README.md)
