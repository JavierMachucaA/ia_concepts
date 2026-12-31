# 1 — 🧬 What Is a Harness

## 📌 Definition

An **agent harness** is the system that lets a model act as an agent: it processes inputs,
orchestrates tool calls, and returns results [1].

> 💡 When you evaluate "an agent", you are evaluating **the harness and the model working together** [1].
> The same model can behave differently in two harnesses.

🏠 **For non-IT readers:** the model is a talented new hire. The harness is the office: the desk, the
keys, the manual, the phone, and the rule about which doors stay locked.

## 🧩 Anatomy

| Part | What it does | If it is badly set up |
|---|---|---|
| 🔌 Provider layer | Connects to one or many models | You are locked to one model or price |
| 📄 Context builder | Assembles system prompt, rules, skills, history | The agent ignores or never sees your rules |
| 🔧 Tool runtime | Runs file, shell, search, and MCP tools | The agent guesses instead of checking |
| 🔒 Permission engine | Allows, asks, or denies | Accidents, or constant interruptions |
| 🗂️ Session manager | Stores history, compacts it, resumes it | Long tasks lose decisions |
| 👶 Delegation | Starts subagents with fresh context | The main thread fills with noise |
| 🪝 Extension points | Skills, commands, hooks, plugins | You repeat the same prompt every day |

## 🔄 Life of one request

```mermaid
sequenceDiagram
    participant U as You
    participant H as Harness
    participant M as Model
    participant T as Tools
    U->>H: Prompt
    H->>H: Add system prompt, rules, skills, history
    H->>M: Full context
    M-->>H: "Call this tool"
    H->>H: Check permission
    H->>T: Run it
    T-->>H: Real result
    H->>M: Context + result
    M-->>H: Final answer
    H-->>U: Answer
```

Two consequences:

1. **The model never touches your computer.** It only *asks*; the harness executes. That is why
   permissions belong to the harness.
2. **Everything in the context is sent again on each step.** A long rules file has a cost on every
   turn, although [caching](../../3-mechanisms/3.1-theory/6-caching-tokens.md) lowers it.

## 📥 Example of load order (OpenCode) [2]

1. Agent or provider system prompt
2. Tool guidance (when enabled)
3. MCP, reference, and skill guidance
4. Global and project `AGENTS.md`, then configured instructions
5. Date and environment
6. Session-specific entries

Other harnesses use a different order. The idea is the same: **sources are combined, not replaced**.

## 📚 Sources

1. Anthropic — [Demystifying evals for AI agents](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents)
2. OpenCode — [Instructions](https://opencode.ai/docs/rules/)

➡️ Next: [Landscape](2-harness-landscape.md)
