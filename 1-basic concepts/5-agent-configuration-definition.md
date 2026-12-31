# 5 — ⚙️ Agent Configuration Files (AGENTS.md / CLAUDE.md / .opencode)

> 📖 Defined from official sources (see [Annexes](#-annexes-sources)).

## 📌 Definition

An **agent configuration file** is a persistent Markdown file with instructions the
harness loads automatically at session start. It is how you define *once* what the
agent must always do — **without prompting it every time**.

> 💡 **In one sentence:** the config file is the agent's standing orders; the prompt is the
> order for today's mission.

## 🗂️ The files per tool

| Tool | 📄 File(s) | 🌍 Global scope | 📁 Project scope |
|---|---|---|---|
| **OpenCode** | `AGENTS.md` (falls back to `CLAUDE.md`) | `~/.config/opencode/AGENTS.md` | `AGENTS.md` per directory |
| **Claude Code** | `CLAUDE.md` or `AGENTS.md` | `~/.claude/CLAUDE.md` | `./CLAUDE.md`, `.claude/rules/` |
| **Codex** | `AGENTS.md` (`AGENTS.override.md` to override) | `~/.codex/AGENTS.md` | From git root down to cwd |
| **Cross-tool** | `AGENTS.md` (agents.md standard) | — | One file shared by all tools |

> 💡 Keep **one `AGENTS.md`** as the shared source; Claude Code reads it directly or via
> `@AGENTS.md` import in `CLAUDE.md`.

## 🧅 How files combine in subfolders (layering)

All three tools **combine** the files; they do not replace one with another. Only Codex documents
that the closest file overrides the others. OpenCode does not resolve conflicts, and Claude Code
may pick either rule, so **avoid contradictions between files**:

```mermaid
flowchart BT
    G["🌍 Global<br/>~/.config/opencode/AGENTS.md"] --> R["📁 Project root<br/>build commands, architecture, conventions"]
    R --> S["📂 Subfolder<br/>rules specific to that area"]
    S -.all combined.-> X[✅ Agent behavior]
```

- 🟦 <span style="color:dodgerblue">**OpenCode**</span>: loads global + every `AGENTS.md` from workspace up to home/project root;
  nested files below the workspace load **on demand** as the agent explores.
- 🟩 <span style="color:mediumseagreen">**Claude Code**</span>: parent files at launch; a subfolder's file loads when the agent
  reads/writes a file there. Rules can be scoped with `paths:` frontmatter
  (`.claude/rules/api.md`) so they load only for matching files.
- 🟨 <span style="color:goldenrod">**Codex**</span>: one file per directory from git root to cwd; `AGENTS.override.md` replaces
  the `AGENTS.md` of its directory; cap is `project_doc_max_bytes` (32 KiB default).

> 📏 **Rule of thumb:** global = personal preferences; root = build commands, architecture,
> conventions; subfolder = rules specific to that area. **Never duplicate** — place guidance
> as close as possible to the code it governs.

## 📏 Length recommendations

| ✅ Do | 🚫 Don't |
|---|---|
| **Target < 200 lines** per file (Claude Code official) | Grow one giant file — longer files consume context and **reduce adherence** |
| Concrete, verifiable rules: *"Use 2-space indentation"* | Vague: *"Format code properly"* |
| Group under markdown headers + bullets | Dense paragraphs |
| Move one-area procedures to a **skill** or **path-scoped rule** | Mix everything into the main file |
| Audit periodically (`/doctor prompt-audit`) | Leave contradictions — the model picks one arbitrarily |

> ⚠️ Codex stops concatenating at **32 KiB** — split across nested directories instead of
> growing one file.

## ✅ What to put in it (checklist)

- [ ] 🏗️ Build/test/lint commands (`npm test`, `make lint`)
- [ ] 🗺️ Project layout and where key code lives
- [ ] 👔 Coding conventions and "always do X" rules
- [ ] 🔄 **Internal flows**: step-by-step workflows the agent must follow
      (e.g. "investigate → plan → implement → verify"; "run tests before commit")
- [ ] 📚 **Documentation pointers**: links to `docs/`, architecture notes, style guides
- [ ] ✅ Verification requirements (how the agent proves its work is done)
- [ ] 📝 Commit/PR conventions (or disable the built-in ones and define yours)

## ⏱️ Usage rules: time and tokens

Write budget rules **directly in the config** so you don't restate them in prompts:

```markdown
## Efficiency rules
- Estimate time before starting any task (~5-10 min, ~1-2 h).
- One change per step; verify with the smallest check before continuing.
- Read only the needed file range; never dump full logs/diffs into context.
- Use subagents only when they save tokens vs. doing it in the main thread.
- Stop and ask when scope, data, or security is ambiguous — don't guess.
```

🛠️ Harness-side budgets (config, not prose):

| Concern | 🟦 OpenCode | 🟩 Claude Code |
|---|---|---|
| Max steps per turn | `agents.<id>.steps` | — |
| Context overflow | `compaction` (`keep.tokens`, `buffer: "15%"`) | `autoCompactWindow` |
| Tool output bloat | `tool_output.max_lines` / `max_bytes` | `bashOutputMaxChars` |
| 💰 Money budget | — | `--max-budget-usd` |
| Effort/reasoning cost | per-agent `model` + variant | `effortLevel`, `maxEffortLevel` |

## 🚀 Parallel tasks

- ⚡ **Parallel tool calls**: models run independent calls in parallel — instruct the agent:
  *"If tool calls are independent, run them in parallel; never guess missing parameters."*
- 👶 **Subagents for parallelism**: delegate independent units (research, exploration,
  1-file fixes) to subagents; each runs in a **background child session** with fresh
  context and reports back. Main thread stays clean.
- 🚫 **When NOT to parallelize**: shared files, dependent steps, or when a subagent
  wouldn't save tokens.
- 🔢 Set subagent depth/limits (`experimental.subagent_depth` in OpenCode) so delegation
  can't explode.

## 🤖 Model recommendations (depending on availability)

- ⚙️ Set a **default model** once: OpenCode `"model": "provider/model"`, Claude Code
  `"model"`. Never re-decide it per prompt.
- 🎭 **Assign models per agent/task type**: strong + expensive model for the primary
  architect; fast/cheap model for subagents (explore, review, format).
- 🛟 Add **fallbacks** for when the primary is overloaded (`fallbackModel` in Claude Code).
- 🔒 **Restrict the picker** (`availableModels`) so nobody burns tokens on a wrong model.
- 🏪 If several providers are available, prefer one primary provider for caching/cost
  simplicity and document the choice in the config.

## 📴 Configurations to disable (noise & privacy)

| What | ⚙️ Where | 🎯 Why |
|---|---|---|
| 📡 Telemetry | Claude Code: `DISABLE_TELEMETRY`, `DISABLE_ERROR_REPORTING`, `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC` | Stops usage metrics and error reports you don't need |
| 🔄 Update checks | OpenCode: `"update": "disable"` (or `"notify"`) | No background noise/auto-install |
| 📋 Session surveys | Claude Code: `"feedbackSurveyRate": 0` | No survey prompts |
| 🔥 Cache warming | OpenCode: `warming` (disabled by default) | Avoids silent extra requests/cost |
| 🧩 Unnecessary MCP/skills | `deniedMcpServers`, `skillOverrides`, `disableBundledSkills` | Less context consumed per session |
| 🗄️ Transcript retention | Claude Code: `cleanupPeriodDays` | Data minimization |

> ⚠️ Telemetry settings are *privacy* controls; **hard enforcement** of what the agent may
> do belongs in **permissions/policies** (`permissions.deny`, OpenCode `policies`),
> not in prose instructions.

## 🔒 Permissions (the real safety net)

- 📄 CLAUDE.md/AGENTS.md instructions are **context, not enforcement** — the model may
  ignore them. To *block* something, use `permissions.deny` (Claude Code) or
  `permissions`/`policies` (OpenCode): e.g. deny `git push *`, deny reading `.env*`.
- 🔀 Order matters: broad rules first, exceptions after (last match wins in OpenCode).

## 🔄 Internal flows and docs (so the agent works un-prompted)

Encode the workflow **once, in the config**:

```markdown
## Workflow
1. Investigate → locate the code (codegraph/grep) before editing.
2. Plan if >2 files; show the plan and wait for approval.
3. Implement one step at a time; run the smallest verification after each.
4. Update docs/ when behavior changes; suggest a commit message per changeset.
```

📚 Point to real documentation (`references`/`instructions` in OpenCode, `@imports` in
Claude Code) so the agent reads the docs itself instead of you pasting them.

## 📚 Annexes (Sources)

1. **OpenCode** — *Instructions (AGENTS.md)*: scope, discovery on demand, ordering,
   `instructions` array. <https://opencode.ai/docs/rules/>
2. **OpenCode** — *Config*: locations, model, permissions, compaction, tool_output,
   update, warming. <https://opencode.ai/docs/config/>
3. **OpenCode** — *Agents*: file-based agents, `steps`, `model`, permissions,
   `subagent_depth`. <https://opencode.ai/docs/agents/>
4. **Claude Code** — *How Claude remembers your project*: <200 lines, layering,
   subfolder on-demand load, `.claude/rules/` with `paths`, AGENTS.md behavior,
   `/doctor prompt-audit`. <https://code.claude.com/docs/en/memory>
5. **Claude Code** — *All settings*: Privacy and telemetry (`DISABLE_TELEMETRY`,
   `DISABLE_ERROR_REPORTING`, `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC`),
   `cleanupPeriodDays`, `feedbackSurveyRate`, `maxEffortLevel`, `fallbackModel`.
   <https://code.claude.com/docs/en/settings-reference>
6. **OpenAI Codex** — *Custom instructions with AGENTS.md*: precedence chain,
   `AGENTS.override.md`, `project_doc_max_bytes` (32 KiB), nested overrides.
   <https://developers.openai.com/codex/guides/agents-md>

---
*🗓️ Consolidated: 2026-12-31.*
