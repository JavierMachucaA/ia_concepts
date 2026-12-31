# 1 — 📥 Installation

> 🔒 A stack is **third-party code and instructions running with your permissions**. Review it first.
> The commands come from each README (2026-12-31); they were **not executed** for this guide. Check the current version.

## 🧯 Before installing

1. Copy your current configuration:

   ```powershell
   # Windows PowerShell; skips what does not exist
   $backup = "$HOME\ai-config-backup-$(Get-Date -Format yyyyMMdd-HHmm)"
   New-Item -ItemType Directory $backup | Out-Null
   $paths = "$HOME\.claude\settings.json", "$HOME\.claude\CLAUDE.md", "$HOME\.claude\skills", "$HOME\.config\opencode", "$HOME\.codex\config.toml"
   $paths | Where-Object { Test-Path $_ } | ForEach-Object {
     $name = ($_.Substring($HOME.Length + 1)) -replace '[\\/]', '_'
     Copy-Item $_ (Join-Path $backup $name) -Recurse
   }
   ```

   The copy can contain keys. Do not upload it.

2. Read the hooks and scripts of the stack.
3. Try it in a test project.
4. Write down how it is uninstalled.

## 🪶 Karpathy guidelines

**Recommended:** write [your own version](../4.1-theory/5-karpathy-guidelines.md#-your-own-version) in `AGENTS.md`. It
works in every harness and avoids the license question.

Claude Code plugin:

```text
/plugin marketplace add forrestchang/andrej-karpathy-skills
/plugin install andrej-karpathy-skills@karpathy-skills
```

## 🔬 pstack

**Original**, in Claude Code:

```text
/plugin marketplace add cursor/plugins
/plugin install pstack@cursor-plugins
```

**Port**, for several harnesses (Node 20+). First look, then install:

```shell
npx open-pstack --list       # which harnesses it detects
npx open-pstack --dry-run    # shows the steps, changes nothing
npx open-pstack              # asks where to install
```

Then run `/setup-pstack` (or the equivalent name in your harness) and **check the models it assigns**.

## 🚢 gstack

Requirements: Git, Bun 1.4.2+, and Node.js on Windows, where support is basic.

```bash
# Claude Code
git clone --branch stable --single-branch --depth 1 https://github.com/garrytan/gstack.git ~/.claude/skills/gstack
cd ~/.claude/skills/gstack
# Review ./setup before running it
GSTACK_UPDATE_CHANNEL=stable ./setup
```

These are Bash commands: on Windows, use Git Bash or WSL2. For Codex, clone into `~/gstack` and add `--host codex`.

## ⚖️ mstack

Claude Code:

```text
/plugin marketplace add manjunani/mstack
/plugin install mstack-core@mstack
/plugin install mstack-dev@mstack
```

Other harnesses, inside the project (creates `./.agents/skills`):

```bash
python3 tools/install_skills.py --agent project --packs core --dry-run
```

## 🔁 tstack

```bash
git clone https://github.com/t3dotgg/tstack
# Copy only what you need, with its dependencies
cp -R tstack/skills/file-pr tstack/skills/leaving-pr-comments ~/.claude/skills/
```

## ✅ After installing

- [ ] Open a new session: does the skill appear?
- [ ] How many tokens did the empty session gain?
- [ ] What changed in your settings compared with the copy?
- [ ] Are your deny permissions still active?
- [ ] Record the version or commit installed

➡️ Next: [Choosing a stack](2-choosing-a-stack.md)
