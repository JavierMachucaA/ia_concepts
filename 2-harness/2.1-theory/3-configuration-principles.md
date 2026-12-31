# 3 — 🧅 Configuration Principles

## 📌 The key distinction

| | 📄 Instructions | ⚙️ Settings |
|---|---|---|
| Files | `AGENTS.md`, `CLAUDE.md`, rules | `opencode.jsonc`, `settings.json`, `config.toml` |
| Read by | The **model** | The **harness** |
| Effect | Guidance: it may be ignored | Applied by the program |
| On conflict | Texts are combined; the model has to interpret | A precedence order decides |

> 🔑 If breaking a rule would cause **damage**, make it a setting. If it would only be **annoying**,
> an instruction is enough.

## 🧭 Where does each rule belong?

```mermaid
flowchart TD
    A["I have a new rule"] --> B{"Must it never be broken?"}
    B -->|Yes| P["🔒 Permission or hook"]
    B -->|No| C{"Needed in every session?"}
    C -->|No| D{"Is it a procedure?"}
    D -->|Yes| S["📚 Skill or command"]
    D -->|No| R["📂 Subfolder or path-scoped rule"]
    C -->|Yes| E{"Only my preference?"}
    E -->|Yes| G["🌍 Global file"]
    E -->|No| T["📁 Project root file, committed"]
```

## 🧅 How layers combine

| | Instructions | Settings |
|---|---|---|
| **OpenCode** | Global plus every `AGENTS.md` up the tree. It **does not resolve conflicts** [1] | Global → outer folder → inner folder → system [2] |
| **Claude Code** | Concatenated from the outer folder to the inner one; on conflict it may pick arbitrarily [3] | User, project, local, and managed scopes |
| **Codex** | From Git root to current folder; closer files come later and override [4] | `config.toml`, user and project |

⚠️ So "the closest file always wins" is **not a safe assumption** for instructions. Write rules that do
not contradict each other.

## ✍️ Writing rules that get followed

| ❌ Weak | ✅ Strong |
|---|---|
| "Format code properly" | "Use 2-space indentation" |
| "Test your changes" | "Run `npm test` before you finish" |
| "Keep things organized" | "API handlers live in `src/api/handlers/`" |
| "NEVER do X!!!" | "Do Y instead of X, because Z" |

- 📏 Claude Code recommends **fewer than 200 lines** per file [3]. Codex stops adding files at 32 KiB combined [4].
- ➕ Add a rule when the same mistake happens **twice**, not "just in case".
- ➖ Remove rules the agent could learn by reading the code.

## 🔁 Portability

Keep one shared `AGENTS.md`. In Claude Code, if you also need a `CLAUDE.md`, import the shared file:

```markdown
@AGENTS.md

## Claude Code only
- Use plan mode for changes under `src/billing/`.
```

## 📚 Sources

1. OpenCode — [Instructions](https://opencode.ai/docs/rules/)
2. OpenCode — [Config](https://opencode.ai/docs/config/)
3. Claude Code — [Memory](https://code.claude.com/docs/en/memory)
4. Codex — [AGENTS.md](https://developers.openai.com/codex/guides/agents-md)

➡️ Next: [Permissions and security](4-permissions-security.md)
