# 5 — 🪟 Context and Performance

## 📌 Idea

**Context rot:** as the number of tokens in the context grows, the model's ability to recall
information from it decreases. It is a gradual slope, not a cliff, and it appears in all models [1].

🏠 **For non-IT readers:** a desk with 5 papers is comfortable. With 500 papers, the one you need is
still there, but you may miss it.

> 🎯 Good context engineering means finding **the smallest possible set of high-signal tokens** that
> makes the result you want likely [1].

## 🧮 What fills the window

| Source | When it loads | How to reduce it |
|---|---|---|
| Rules files | Every session | Short files; move procedures to skills |
| Tool and MCP definitions | Often every session | Disable servers you do not use |
| Skill names and descriptions | Every session | Install only the skills you use |
| File reads | On demand | Search first, then read a range |
| Command output | On demand | Filter it; limit its size |
| Conversation history | It accumulates | New session per topic; compact |

## 🛠️ Four strategies

```mermaid
flowchart LR
    A["✂️ Select<br/>read only what is needed"] --> B["📝 Write down<br/>plan.md, notes"]
    B --> C["🗜️ Compact<br/>summarize history"] --> D["👶 Isolate<br/>subagent with fresh context"]
```

1. **Select.** Let the agent locate code with search instead of pasting whole files.
2. **Write down.** Save decisions to a file. A file survives compaction; a chat message may not.
3. **Compact.** Useful, but it loses detail. Save decisions *before* it happens.
4. **Isolate.** Send noisy work, such as logs or wide searches, to a subagent that returns a summary.

## ⚙️ Settings

| Goal | OpenCode | Claude Code |
|---|---|---|
| Control compaction | `compaction.auto`, `keep.tokens`, `buffer` | `autoCompactEnabled`, `autoCompactWindow` |
| Limit tool output | `tool_output.max_lines`, `max_bytes` | `bashOutputMaxChars` |
| See what is loaded | Session usage in the interface | `/context all` |

## 🚨 Signs that you need a new session

- It repeats something that you already rejected.
- It reads the same file again and again.
- It forgets a rule it followed earlier.
- You changed topic.

**Fix:** ask for a hand-off (`plan.md` with status, decisions, files, next step), start a new session,
and load only that file.

## 📚 Sources

1. Anthropic — [Effective context engineering for AI agents](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)
2. OpenAI — [Codex subagents: context pollution and context rot](https://developers.openai.com/codex/agent-configuration/subagents)
3. OpenCode — [Config](https://opencode.ai/docs/config/)

➡️ Next: [Models and tuning](6-models-and-tuning.md)
