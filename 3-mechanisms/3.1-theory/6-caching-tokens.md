# 6 — ⚡ Caching and Tokens

## 📌 Definitions

- **Token:** the unit in which text is measured and charged. It can be a word or part of one.
- **Prompt caching:** the provider reuses the work for the *beginning* of a prompt if it has not changed.

🏠 **Everyday example:** a teacher who has already read your 50-page project. If you add one page at the end,
they only read that page. If you change page 1, they start again.

## 💰 Why it matters in an agent

Each step of the [loop](1-agent-loop.md) sends the whole conversation again.

**Anthropic multipliers over the normal input price** [1]:

| Operation | Multiplier |
|---|---:|
| Normal input | 1× |
| Write to the cache (5 minutes) | 1.25× |
| Write to the cache (1 hour) | 2× |
| **Read from the cache** | **0.1×** (lower on some models) |

**Example:** a fixed prefix of 20,000 tokens, used 10 times within 5 minutes of each other.

- Without cache: `20,000 × 10` = **200,000** equivalent tokens
- With cache: `20,000 × 1.25 + 20,000 × 0.1 × 9` = **43,000** → about **78% less** for that prefix

Prices and rules change by provider. Check the current page.

## 🧱 The order matters

In Anthropic, the cache follows `tools → system → messages`. A change at one level invalidates that level and
**all the following ones** [1].

```mermaid
flowchart LR
    A["🔧 Tools"] --> B["📄 System and rules"] --> C["💬 History"] --> D["❓ New message"]
```

**Stable first, variable last.**

| ❌ Breaks the cache | ✅ Instead |
|---|---|
| Enabling an MCP server mid-session | Choose the tools at the start |
| Date and time at the beginning of the prompt | Put it at the end |
| Changing models back and forth | Use a subagent with another model |
| Long pauses | The cache expires; consider closing the session |

## ✂️ Using fewer tokens

In approximate order of impact:

1. Start a new session when you change topic.
2. Do not load full logs or files.
3. Disable MCP servers and skills you do not use.
4. Use a lighter model for simple work.
5. Shorten the rules file.
6. Ask for short answers. Output normally costs more per token than input.

> ⚠️ Saving tokens is not the goal. The goal is a **lower cost per correct result**. Removing necessary
> context causes rework.

## 📚 Sources

1. Anthropic — [Prompt caching](https://platform.claude.com/docs/en/build-with-claude/prompt-caching)
2. OpenAI — [Prompt caching](https://developers.openai.com/api/docs/guides/prompt-caching)
3. OpenCode — [Models: cache lifetime](https://opencode.ai/docs/models/)

➡️ Next: [More mechanisms](7-more-mechanisms.md)
