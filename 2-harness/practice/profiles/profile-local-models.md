# 🏠 Profile: Local Models

**In one sentence:** the harness **and** the model run on your machine.

## 📦 What it includes

A local model server (Ollama, LM Studio, or vLLM) and a harness that supports it. OpenCode discovers all
three automatically at their default addresses [1].

**OpenCode — `opencode.jsonc`**

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "model": "ollama/<model-with-tool-support>",
  "permissions": [
    { "action": "webfetch", "resource": "*", "effect": "deny" },
    { "action": "websearch", "resource": "*", "effect": "deny" },
    { "action": "shell", "resource": "*", "effect": "ask" }
  ],
  "policies": [
    { "action": "provider.use", "resource": "*", "effect": "deny" },
    { "action": "provider.use", "resource": "ollama", "effect": "allow" }
  ],
  "tool_output": { "max_lines": 300, "max_bytes": 15000 }
}
```

The `policies` block stops the session from using a cloud provider by accident.

## 🔎 Choosing the model

| Requirement | Why |
|---|---|
| 🔧 **Tool calling** | Without it, the model can chat but not act as an agent |
| 🪟 Enough **context**, really configured | Servers may use a small default; rules and tools alone can fill it |
| 💾 It fits in memory **with** that context | Longer context needs more memory |
| 📜 A license that allows your use | "Open weights" does not always mean free commercial use |

## 🎯 Adapt the way you work

Smaller models need more help:

- Smaller tasks: one file, one goal.
- A shorter `AGENTS.md`.
- No unnecessary MCP servers.
- Clear examples of the expected result.
- Tests as the judge.

## ⚖️ Trade-offs

| ✅ | ❌ |
|---|---|
| The code does not go to a model provider | Usually weaker on long or complex tasks |
| No cost per token; works offline | Hardware, electricity, and maintenance |
| The version does not change unless you change it | Speed depends on your machine |

> 🔒 Local inference is not automatic isolation. MCP servers, plugins, update checks, and shell commands
> can still use the network.

## 🧪 Try it

1. Ask it to read a file and quote line 10. This proves that tool calls work.
2. **Disconnect from the internet** and repeat it. This proves that it is local.
3. Run the 5 scorecard tasks and compare with [Balanced](profile-balanced.md), if your data allows it.

## 🔀 Hybrid option

Local for searches and summaries, cloud for difficult tasks. It only works if the code **may** be sent out;
otherwise stay fully local.

## 📚 Sources

1. OpenCode — [Models: Local](https://opencode.ai/docs/models/)
2. OpenCode — [Config: Policies](https://opencode.ai/docs/config/)
