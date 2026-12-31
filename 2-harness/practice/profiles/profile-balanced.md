# ⚖️ Profile: Balanced

**In one sentence:** the daily setup. Common actions flow, risky ones ask, and noisy work is delegated.

## 📦 What it includes

- A project `AGENTS.md` with a workflow
- Permissions by risk level
- A read-only reviewer
- Limits on tool output

**`AGENTS.md`** (add to the [Minimal](profile-minimal.md) version)

```markdown
# Workflow
1. Locate the relevant code before editing.
2. If more than 2 files change, show a plan and wait.
3. Make one change at a time and run the smallest useful check.
4. Finish with: what changed, how it was verified, what is pending.

# Context
- Search first, then read only the range you need.
- Filter long command output.
- Delegate wide searches and log analysis to a subagent.
```

**OpenCode — `opencode.jsonc`**

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "model": "<provider/standard-model>",
  "permissions": [
    { "action": "shell", "resource": "*", "effect": "ask" },
    { "action": "shell", "resource": "git status *", "effect": "allow" },
    { "action": "shell", "resource": "git diff *", "effect": "allow" },
    { "action": "shell", "resource": "npm test *", "effect": "allow" },
    { "action": "shell", "resource": "git push *", "effect": "deny" },
    { "action": "read", "resource": "*.env", "effect": "deny" }
  ],
  "tool_output": { "max_lines": 800, "max_bytes": 40000 },
  "agents": {
    "reviewer": {
      "description": "Reviews current changes for bugs and missing tests. Read-only.",
      "mode": "subagent",
      "system": "List findings by severity with file and line. Do not edit files.",
      "permissions": [
        { "action": "edit", "resource": "*", "effect": "deny" },
        { "action": "shell", "resource": "*", "effect": "deny" },
        { "action": "shell", "resource": "git diff *", "effect": "allow" }
      ]
    }
  }
}
```

**Claude Code — `.claude/agents/reviewer.md`**

```markdown
---
name: reviewer
description: Reviews current changes for bugs and missing tests. Read-only.
tools: Read, Grep, Glob
model: sonnet
---
List findings by severity with file and line. Do not edit files.
```

## ⚖️ Trade-offs

| ✅ | ❌ |
|---|---|
| Good quality with moderate cost | Some permission questions at first |
| The reviewer finds errors with fresh context | More files to maintain |

## 🧪 Try it

1. Request a change in 3 files. It should show a plan first.
2. Say *"use the reviewer on my changes"*. It must not edit anything.
3. Ask for a `git push`. It should be blocked.
4. After a week, allow the safe commands that you always approve.

## 📈 Move on when

You often wait for work that could run in parallel → [Max performance](profile-max-performance.md).
You handle sensitive data → [Secure](profile-secure.md).
