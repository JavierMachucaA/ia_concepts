# 8 — 🧩 Compatibility

## 🛠️ With harnesses

| | Claude Code | Codex | OpenCode |
|---|---|---|---|
| 🔬 **pstack** | ✅ Documented | ✅ Documented | ✅ Listed by the port |
| 🚢 **gstack** | ✅ Documented | ✅ Documented | ❓ See its [`docs/hosts.md`](https://github.com/garrytan/gstack/blob/main/docs/hosts.md) |
| ⚖️ **mstack** | ✅ Tested by the author | ⚠️ Copies files; not tested end to end | ⚠️ Possible through `.agents/skills` |
| 🪶 **Karpathy** | ✅ Documented | ✅ As text in `AGENTS.md` | ✅ As text in `AGENTS.md` |
| 🔁 **tstack** | ✅ Documented | ✅ Documented | ⚠️ Possible through `~/.claude/skills` |

**⚠️ Possible** means: OpenCode reads those folders according to its
[documentation](https://opencode.ai/docs/skills/), but we have **not tested** that stack there. The skills load;
hooks and harness-specific functions may not work.

> 🔁 **Duplicates:** OpenCode reads `~/.config/opencode/skills`, `~/.claude/skills`, and `~/.agents/skills`. If you
> install the same stack in two of them, it may load twice.

## 🤝 With each other

| | pstack | gstack | mstack | Karpathy | tstack |
|---|:---:|:---:|:---:|:---:|:---:|
| **pstack** | — | ⚠️ | ⚠️ | ✅ | ⚠️ |
| **gstack** | ⚠️ | — | ⚠️ | ✅ | ⚠️ |
| **mstack** | ⚠️ | ⚠️ | — | ✅ | ✅ |
| **Karpathy** | ✅ | ✅ | ✅ | — | ✅ |
| **tstack** | ⚠️ | ⚠️ | ✅ | ✅ | — |

✅ They complement each other · ⚠️ They overlap: choose which one directs. *(Deduced from their functions, not tested.)*

**Typical conflicts**

- **Two directors:** pstack and gstack both want to decide the workflow.
- **Two pull request procedures:** gstack `/gstack-ship` and tstack `file-pr`.
- **Two command guards:** gstack and mstack both add hooks.
- **Opposite instructions:** "ask if in doubt" and "finish without asking".

## 🔗 With the other modules

| Module | Connection |
|---|---|
| [1 — Basic concepts](../../1-basic%20concepts/README.md) | A stack packages skills, rules, and subagents |
| [2 — Harness](../../2-harness/README.md) | Install it on a [profile](../../2-harness/2.2-practice/1-config-profiles.md) that is already stable |
| [3 — Mechanisms](../../3-mechanisms/README.md) | It uses the loop, skills, and hooks; evals tell you if it helps |

| Harness profile | Stack that fits |
|---|---|
| 🪶 Minimal | Karpathy |
| ⚖️ Balanced | Karpathy + **one** of pstack, gstack, or tstack |
| 🚀 Max performance | pstack |
| 🛡️ Secure | Karpathy, or reviewed individual skills |
| 🏠 Local models | Karpathy; large stacks can overload a small context |

➡️ Next: [Practice — installation](../4.2-practice/1-installation.md)
