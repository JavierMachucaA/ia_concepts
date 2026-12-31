# 7 — 🧭 Working Method: Read Less, Split, Test

> The theory is in [Context](../2.1-theory/5-context-performance.md) and
> [Performance patterns](../2.1-theory/7-performance-patterns.md). This page is the routine.

```mermaid
flowchart LR
    A["🔍 Locate<br/>and read little"] --> B["✂️ Split<br/>independent parts"]
    B --> C1["👶 Part A<br/>+ own test"]
    B --> C2["👶 Part B<br/>+ own test"]
    C1 --> D["🔗 Integrate"]
    C2 --> D
    D --> E["🧪 Full test<br/>main thread"]
    E -->|Fails| F["🐞 Bug registry"]
    F --> A
```

## 🔍 1. Read only what you need

Look for *the smallest set of high-signal tokens*, and load the data when it is needed, not before [1].

| Step | Do | Avoid |
|---|---|---|
| 1. Locate | Search by symbol or text; use a code index if there is one | Opening files to see what is there |
| 2. Read | Only the range around the result | Whole files of more than 300 lines |
| 3. Filter | Limit command output; show only errors | Complete logs |
| 4. Stop | When you can explain the change | "One more file, just in case" |

It also helps privacy: **what the agent does not read is not sent to the provider.**

> ⚠️ Do not take it too far. Before editing, read the whole function and find who calls it.

## 👶 2. Subagents in parallel

They save **time** and keep the main context clean, but they do not usually save tokens. Anthropic measured
about 15× more tokens in multi-agent systems than in a chat, and notes that most coding tasks have fewer
parallel parts than research [2].

| Question | If the answer is no |
|---|---|
| Can each part finish without waiting for another? | Do them in order |
| Does each part edit **different files**? | Do them in order, or use a worktree for each one |
| Can each part be tested alone? | Divide it in another way |
| Is each part bigger than explaining it? | Do it in the main thread |

**Start with 2 or 3.** More agents mean more work to integrate.

### 📝 What to give each subagent

```markdown
Goal: <one result>
Files you may edit: <list>. Do not touch any other file.
Context: <paths and decisions it cannot guess>
Test: run <command>. It must pass before you finish.
Return: files changed, test result, open questions. Maximum 15 lines.
```

## 🧪 3. Test at the end, and also before

| Moment | What | Who |
|---|---|---|
| Before | The tests pass **before** any change | Main thread |
| Each part | The test for that part | Subagent |
| After integrating | **Full** tests, types, and lint | Main thread |
| Closing | Review of the diff | Another model or you |

- 🚫 "The tests pass" from a subagent is a **claim**. Run them again after integrating.
- 🔗 Two correct parts can fail together. That is why the final test exists.
- 🛑 An agent must not delete or weaken a test to make it pass.

## 📄 Rules to copy

```markdown
## Working method
- Locate before reading. Read ranges, not whole files over 300 lines.
- Use parallel subagents only for independent parts with different files. Maximum 3.
- Each subagent runs its own test. The main thread runs the full suite after integrating.
- Never remove or weaken a test to make it pass.
- If something fails, check the bug registry before trying a fix.
```

## 📚 Sources

1. Anthropic — [Effective context engineering](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)
2. Anthropic — [Multi-agent research system](https://www.anthropic.com/engineering/multi-agent-research-system)
3. Claude Code — [Best practices](https://code.claude.com/docs/en/best-practices)

➡️ Next: [Bug registry](8-bug-registry.md)
