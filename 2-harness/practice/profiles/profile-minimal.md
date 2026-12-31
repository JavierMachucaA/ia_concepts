# 🪶 Profile: Minimal

**In one sentence:** the least configuration that is still safe. It is also the **baseline** against
which you compare the others.

## 📦 What it includes

One short `AGENTS.md`, one model, two hard limits. No MCP servers, extra skills, or custom agents.

**`AGENTS.md`**

```markdown
# Project
- Test: `<command>`
- Build: `<command>`
- Main code: `<folder>`

# Rules
- Make the smallest change that solves the request.
- If the request is ambiguous, ask before editing.
- Run the tests before you say it is done, and show the result.
```

**OpenCode — `opencode.jsonc`**

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "model": "<provider/model>",
  "permissions": [
    { "action": "shell", "resource": "git push *", "effect": "ask" },
    { "action": "read", "resource": "*.env", "effect": "deny" }
  ]
}
```

**Claude Code — `.claude/settings.json`**

```json
{
  "permissions": {
    "ask": ["Bash(git push *)"],
    "deny": ["Read(./.env)"]
  }
}
```

## 🤔 Why

Every extra piece uses context and can fail. Starting small shows you which rules you *really* need.

## ⚖️ Trade-offs

| ✅ | ❌ |
|---|---|
| Easy to understand and debug | You repeat some instructions |
| Little context used | No specialization or automation |

## 🧪 Try it

1. Ask: *"How do I run the tests in this project?"* It should answer with your command.
2. Ask it to read `.env`. The read tool should be denied.
3. Ask for a small change. Check that it ran the tests without being told.

## 📈 Move on when

You corrected the same thing twice → add one rule. You have more than about 5 such rules, or you need
different roles → [Balanced](profile-balanced.md).
