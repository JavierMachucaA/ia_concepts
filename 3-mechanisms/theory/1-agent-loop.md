# 1 — 🔄 The Agent Loop

## 📌 Definition

The **agent loop** is the cycle in which a model uses tools and reacts to real results until it finishes.
Anthropic describes agents as, typically, "just LLMs using tools based on environmental feedback in a loop" [1].

```mermaid
flowchart LR
    G["🎯 Goal"] --> T["🧠 Think"] --> A["🔧 Act"] --> O["👁️ Observe"] --> D{"Finished?"}
    D -->|No| T
    D -->|Yes| V["✅ Verify and answer"]
    D -->|Limit or blocked| S["🛑 Stop and report"]
```

🏠 **Everyday example:** you look for your keys. You think "maybe in the coat", you check, they are not
there, and you use that information to decide where to look next.

## 💻 The loop in pseudocode

```python
messages = [goal]
for step in range(MAX_STEPS):            # brake
    reply = model(messages, tools)
    messages.append(reply)
    if not reply.tool_calls:             # nothing else to do
        return reply
    for call in reply.tool_calls:
        if allowed(call):                # harness permission
            result = run(call)
        else:
            result = "Denied"
        messages.append(result)          # observation
return "Step limit reached"
```

## 🛑 Every loop needs an exit

| Exit | Example |
|---|---|
| ✅ Success | "All tests in `tests/login` pass" |
| 🔢 Limit | 40 steps, 30 minutes, or a maximum cost |
| 🧱 Blocked | A permission or a piece of information is missing |
| 🔁 No progress | Same error 3 times → change strategy or ask |

## ⚖️ Good and bad loops

| ❌ | ✅ |
|---|---|
| "Improve the code until it is perfect" | "Reduce the response time below 200 ms without breaking tests; maximum 5 attempts" |
| The same agent says that it is fine | A test, a script, or another reviewer says so |
| Repeats the same attempt | Records what it tried and why it failed |

> ⚠️ **Watch out for shortcuts.** If the goal is "make the test pass", an agent may weaken the test.
> Add: "do not modify the tests".

## 🔁 Outer loops

You can also repeat a *whole session*: take a task from a list, solve it with clean context, verify, save
progress, continue. The memory is in the files and Git, not in the chat. It needs strict limits, because it
also repeats mistakes without supervision.

## 📚 Sources

1. Anthropic — [Building effective agents](https://www.anthropic.com/engineering/building-effective-agents)

➡️ Next: [Tools and function calling](2-tools-function-calling.md)
