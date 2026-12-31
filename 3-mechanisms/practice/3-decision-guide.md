# 3 — 🧭 Decision Guide and Checklists

## 🪜 Start at the lowest step

```mermaid
flowchart LR
    A["1. Better prompt"] --> B["2. Give it the file"] --> C["3. Rule in AGENTS.md"] --> D["4. Skill"] --> E["5. Tool or MCP"] --> F["6. RAG"] --> G["7. Several agents"]
```

Go up **only** when the previous step is not enough and you can show it with an example.

## 🔀 Which one do I use?

| I need... | Use | Not |
|---|---|---|
| It to know a permanent rule | `AGENTS.md` | A skill |
| It to follow a procedure sometimes | Skill | A longer `AGENTS.md` |
| Access to an external system | Command line or MCP | Pasting data by hand |
| Something to always happen | Hook | An instruction in capital letters |
| Something to never happen | Permission | "NEVER do..." |
| To search thousands of documents | RAG | Loading everything |
| To know whether it improved | Eval | Intuition |

## ✅ Before adding an MCP server

- [ ] I know who maintains it and have reviewed the source
- [ ] No simple command does the same
- [ ] The version is pinned
- [ ] Its credentials have minimum permissions
- [ ] I know how much context it adds

## ✅ Before installing a skill

- [ ] I read `SKILL.md` **and its scripts**
- [ ] It does not download or execute unknown code
- [ ] The description says when to use it
- [ ] It does not duplicate or contradict another one
- [ ] I tested it in a copy of the project

## ✅ Before leaving a loop unattended

- [ ] The finish line can be checked by a program
- [ ] There is a limit of steps, time, **and** cost
- [ ] It cannot push, deploy, pay, or send messages
- [ ] It works in a branch, a worktree, or a sandbox
- [ ] It saves progress that I can review

⬅️ Back to the [module index](../README.md)
