# 5 — 🔐 Data Privacy Layer

> 🗓️ Policies and options checked on **2026-12-31**. The snippets come from the official documentation and have
> **not been tested** on a real project. Concepts first: [Data privacy](../../1-basic%20concepts/10-data-privacy-definition.md).

## 📌 Idea

With several harnesses, privacy cannot depend on remembering. Decide **once** which data may go to which
provider, and enforce it in each tool.

```mermaid
flowchart LR
    A["1. Classify<br/>the data"] --> B["2. Route<br/>to a provider"] --> C["3. Block<br/>permissions"] --> D["4. Isolate<br/>sandbox"] --> E["5. Clean<br/>local logs"]
```

## 1️⃣ Classify and 2️⃣ route

| Data | Provider allowed |
|---|---|
| 🟢 Public or invented | Any, including free models |
| 🟡 Internal code | Only an account approved by the owner of the code, with training off |
| 🟠 Personal or client data | Anonymized, or with explicit authorization |
| 🔴 Secrets | None |

> 🚨 **Free models are often paid for with data.** In OpenCode, data sent to *Big Pickle* during its free period
> "may be used to improve the model", and the free Nemotron endpoints say not to submit confidential data [1].
> The same harness is private or not depending on the **model you select**.

To hide the free models in OpenCode, set `OPENCODE_DISABLE_FREE_MODELS=1` [1].

## 3️⃣ Block and 4️⃣ isolate

What each harness does by default:

| Harness | Permissions | Sandbox on native Windows |
|---|---|---|
| **Codex** | Writes limited to the workspace, network off [2] | ✅ Yes [3] |
| **Claude Code** | Rules per tool; depends on the mode | ❌ Only macOS, Linux, and WSL2 [4] |
| **OpenCode** | Allows almost everything; asks for `.env` [5] | ❌ `shell` runs with your user's access [5] |
| **Pi** | Does not ask before each tool call [6] | ❌ Not built in; use a container or VM [6] |

**OpenCode — `opencode.jsonc`** (V2 uses `permissions`; V1 used `permission`)

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "permissions": [
    { "action": "external_directory", "resource": "*", "effect": "ask" },
    { "action": "read", "resource": "*.env", "effect": "deny" },
    { "action": "read", "resource": "*.env.*", "effect": "deny" },
    { "action": "read", "resource": "*.env.example", "effect": "allow" },
    { "action": "shell", "resource": "*", "effect": "ask" },
    { "action": "shell", "resource": "git status *", "effect": "allow" },
    { "action": "shell", "resource": "git diff *", "effect": "allow" },
    { "action": "shell", "resource": "git push *", "effect": "deny" }
  ]
}
```

**Claude Code — `~/.claude/settings.json`** (add to the existing lists)

```json
{
  "permissions": {
    "ask": ["Bash(git push *)", "PowerShell(git push *)"],
    "deny": [
      "Read(//**/.env)", "Read(//**/.env.local)", "Read(//**/.env.production)",
      "Read(**/secrets/**)", "Read(~/.ssh/**)", "Read(~/.aws/**)"
    ]
  }
}
```

`//**/.env` covers the whole disk; `**/.env` only covers the folder where you started. List each `.env` variant:
`.env.*` would also block `.env.example`.

**Codex — `~/.codex/config.toml`**

```toml
sandbox_mode = "workspace-write"
approval_policy = "on-request"
```

**Pi:** run it in a container or a virtual machine when there is internal code or untrusted content.

> ⚠️ Blocking the *read tool* does not block a script that opens the same file. The real protection is that the
> secret is **not there**.

### 🎣 The three ingredients of a leak

**Private data + untrusted content + a way to send data out** [7]. Remove one per session:

| Session | Remove |
|---|---|
| Work on internal code | Open web access |
| Research on the internet | Private data: use an empty folder |
| Test a new skill, plugin, or MCP server | Private data and credentials |

## 5️⃣ Clean the local logs

Each harness stores conversations on your disk, and they can contain secrets that the agent read.

- 🔎 Search them for secrets with a local scanner that shows the **type**, not the value.
- 🔑 If one is real, **revoke it first**, then delete the log.
- 🕐 Reduce retention where possible (Claude Code: `cleanupPeriodDays`).
- 💾 Keep those folders out of shared backups and repositories.

## ✅ Checklist

- [ ] I know which provider and model each harness uses **by default**.
- [ ] Free models are hidden, or used only with public data.
- [ ] Secrets are outside the project, and reading `.env` is blocked.
- [ ] `git push` asks or is denied.
- [ ] I know what each plugin, MCP server, and local proxy can see.
- [ ] I tested the rules with **fake data** ([Secure profile](2.2.1-profiles/profile-secure.md)).

## 📚 Sources

1. OpenCode — [Console models: privacy](https://opencode.ai/docs/zen/)
2. Codex — [Agent approvals and security](https://developers.openai.com/codex/agent-approvals-security)
3. Codex — [Windows sandbox](https://developers.openai.com/codex/windows)
4. Claude Code — [Sandboxing](https://code.claude.com/docs/en/sandboxing)
5. OpenCode — [Permissions](https://opencode.ai/docs/permissions/)
6. Pi — [Run Pi safely](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/security.md)
7. Simon Willison — [The lethal trifecta](https://simonwillison.net/2025/Jun/16/the-lethal-trifecta/)

➡️ Next: [Secrets management](6-secrets-management.md)
