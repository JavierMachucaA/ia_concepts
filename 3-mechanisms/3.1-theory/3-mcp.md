# 3 — 🔌 MCP (Model Context Protocol)

## 📌 Definition

**MCP** is an open standard for connecting AI applications to external systems: data, tools, and
workflows. The official comparison is **a USB-C port for AI applications** [1].

**Without MCP:** 4 applications × 5 systems = up to 20 custom integrations.
**With MCP:** 4 clients + 5 servers = 9 pieces that understand each other.

## 🧩 Participants [2]

```mermaid
flowchart LR
    subgraph H["🖥️ Host: the AI application"]
        C1["Client 1"]
        C2["Client 2"]
    end
    C1 --- S1["Server A<br/>local files"]
    C2 --- S2["Server B<br/>remote service"]
```

| Part | Role |
|---|---|
| **Host** | The application you use: OpenCode, Claude Code, VS Code |
| **Client** | The connection inside the host, one per server |
| **Server** | A program that offers context and actions |

## 🎁 What a server can offer [2]

| Primitive | What it is | Example |
|---|---|---|
| 🔧 **Tools** | Functions that execute actions | Create a ticket |
| 📄 **Resources** | Data to read | A database schema |
| 💬 **Prompts** | Reusable templates | "Summarize this incident" |

## 🚚 Transports [2]

| | Stdio | Streamable HTTP |
|---|---|---|
| Where | Same machine | Usually remote |
| Network | No, between the two processes | Yes |
| Typical use | Local tools | Shared services, with authentication |

> A server that uses stdio runs locally, but the *server itself* may still connect to the internet.

## ⚙️ Example: OpenCode

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "servers": {
      "playwright": { "type": "local", "command": ["bunx", "@playwright/mcp"] }
    }
  }
}
```

## 🤔 Do I need MCP?

| Situation | Better option |
|---|---|
| A good command-line program exists (`git`, `gh`, `docker`) | Use the shell |
| You need to explain a procedure | A skill |
| Several AI applications will use the same system | ✅ MCP |
| It needs a login, or has no command line | ✅ MCP |

## ⚠️ Costs and risks

- **Context:** tool definitions take up space. Enable only what you use.
- **Trust:** a local server is a program with *your* permissions. Review it and pin its version.
- **Injection:** the data it returns can contain malicious instructions.
- **Access:** use limited credentials, read-only if possible.

## 📚 Sources

1. MCP — [Introduction](https://modelcontextprotocol.io/docs/getting-started/intro)
2. MCP — [Architecture](https://modelcontextprotocol.io/docs/learn/architecture)
3. OpenCode — [Config: MCP](https://opencode.ai/docs/config/)

➡️ Next: [RAG and embeddings](4-rag-embeddings.md)
