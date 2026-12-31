# 4 — ✅ Checklists

## 🔍 Before trusting a stack

- [ ] It is the right `owner/repository`, not a similar name
- [ ] The license allows my use
- [ ] It had activity recently
- [ ] I read the installer, hooks, and scripts
- [ ] I know what it writes outside the project
- [ ] I know how to uninstall it
- [ ] I know whether it can push, merge, or deploy

## 🧭 Way of working, by lens

**🔬 pstack — rigor**
- [ ] The bug was reproduced before the fix
- [ ] The cause is demonstrated, not supposed
- [ ] There is a before-and-after measurement
- [ ] The final code is the minimum necessary

**🚢 gstack — product**
- [ ] The riskiest assumption was questioned
- [ ] The plan was approved before building
- [ ] The pull request says what was tested and how to undo it

**⚖️ mstack — verdict**
- [ ] Each check has a command and a result
- [ ] What was not tested says `NOT VERIFIED`
- [ ] The model did not grade itself

**🪶 Karpathy — minimalism**
- [ ] The assumptions are written
- [ ] Each changed line comes from the request
- [ ] There are no functions "for the future"

**🔁 tstack — pull requests**
- [ ] The pull request starts with the problem
- [ ] CI failures were classified: real or flaky
- [ ] A person decides the merge, unless otherwise agreed

## 🗓️ Every 3 months

- [ ] Is it still maintained?
- [ ] Did I use it in the last month?
- [ ] Does it still beat a clear sentence with the **current model**? Models improve, and a stack can become unnecessary
- [ ] Can I replace it with 3 lines of my own?

## 🗑️ Uninstall

1. Use its official method (`/plugin`, or its script).
2. Compare your settings with the backup copy and remove leftover hooks.
3. Look for remains in `~/.claude/skills`, `~/.agents/skills`, and `~/.codex/skills`.
4. Open a new session and confirm that it no longer appears.

⬅️ Back to the [module index](../README.md)
