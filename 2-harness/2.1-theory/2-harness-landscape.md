# 2 — 🗺️ Local Harness Landscape

> 🗓️ Snapshot: **2026-12-31**, from the GitHub API and each project's README.
> Stars measure attention, **not quality**. Refresh this page before making a decision.

## 📊 Facts

| Harness | ⭐ Stars | License | Last push | Main language |
|---|---:|---|---|---|
| [OpenCode](https://github.com/anomalyco/opencode) | 238k | MIT | 2026-12-31 | Rust |
| [Claude Code](https://github.com/anthropics/claude-code) | 161k | None declared on GitHub | 2026-12-31 | TypeScript |
| [Codex](https://github.com/openai/codex) | 141k | Apache-2.0 | 2026-12-28 | Rust |
| [Pi](https://github.com/earendil-works/pi) | 131k | MIT | 2026-12-31 | TypeScript |
| [Gemini CLI](https://github.com/google-gemini/gemini-cli) | 110k | Apache-2.0 | 2026-12-31 | TypeScript |
| [OpenHands](https://github.com/OpenHands/OpenHands) | 97k | MIT | 2026-12-31 | TypeScript |
| [Cline](https://github.com/cline/cline) | 72k | Apache-2.0 | 2026-12-30 | TypeScript |
| [goose](https://github.com/aaif-goose/goose) | 58k | Apache-2.0 | 2026-12-29 | Rust |
| [Aider](https://github.com/Aider-AI/aider) | 51k | Apache-2.0 | ⚠️ 2026-05-22 | Python |
| [Continue](https://github.com/continuedev/continue) | 37k | Apache-2.0 | 2026-12-31 | TypeScript |
| [Qwen Code](https://github.com/QwenLM/qwen-code) | 32k | Apache-2.0 | 2026-12-31 | TypeScript |
| [Crush](https://github.com/charmbracelet/crush) | 30k | Custom (see repo) | 2026-12-31 | Go |
| [Kilo Code](https://github.com/Kilo-Org/kilocode) | 28k | MIT | 2026-12-31 | TypeScript |
| ~~[Roo Code](https://github.com/RooCodeInc/Roo-Code)~~ | 24k | Apache-2.0 | 🛑 **Archived** | TypeScript |

## ✨ What makes each one stand out

| Harness | Distinctive idea | Local models (as documented) |
|---|---|---|
| **OpenCode** | Many providers; detailed permissions, agents, and policies | ✅ Auto-discovers Ollama, LM Studio, vLLM |
| **Claude Code** | Deep ecosystem: hooks, skills, plugins, subagents | Not checked here |
| **Codex** | OS sandbox and custom agents in TOML | Not checked here |
| **Pi** | Minimal core; no subagents or plan mode by default, you add them | Not checked here |
| **goose** | Desktop, CLI, or backend; Linux Foundation project | ✅ Its oi-kit library loads models in-process (alpha) |
| **Cline** | SDK, IDE extension, or CLI | ✅ Ollama, LM Studio |
| **Aider** | Builds a map of the whole repository; Git integration | ✅ |
| **Qwen Code** | Multi-model, with IDE, desktop, and chat integrations | ✅ Ollama, vLLM |
| **Crush** | Uses language servers (LSP) for extra context | ✅ |
| **Kilo Code** | VS Code, JetBrains, and CLI; 500+ models | Not checked here |

## 📜 Scoring with the motto

Do not copy someone else's score: it depends on *your* models and project. Fill this in yourself.

| Criterion | Weight | How to check it in 10 minutes |
|---|---:|---|
| 🪶 **Light** | 30% | Start an empty session. How many tokens are used before you type? |
| 🎛️ **Customizable** | 30% | Can you set rules, permissions, agents, skills, and hooks in files? |
| 🔌 **Model-compatible** | 30% | Do *your* models work with tool calls, not only chat? |
| 🔧 **Alive** | 10% | Any release in the last 60 days? Not archived? |

`score = Σ (points 1–5 × weight)`

## 🧭 Where to start (editorial opinion)

| You want... | Try first |
|---|---|
| Many providers and local models | OpenCode |
| The most integrated Claude or OpenAI experience | Claude Code / Codex |
| The smallest core to build on | Pi |
| To stay inside an IDE | Cline or Kilo Code |

> ⚠️ **Lesson from Roo Code:** a popular tool can be archived. Keep your knowledge in portable formats
> (`AGENTS.md`, `SKILL.md`, MCP) so that changing harness is cheap.

➡️ Next: [Configuration principles](3-configuration-principles.md)
