# 3 — ⚙️ Mechanisms Module

> 🎯 **Goal:** understand the pieces that make an agent work, and know which one to use for each problem.

## 🗺️ How they fit together

```mermaid
flowchart TB
    L["🔄 Agent loop"] --> T["🧰 Tools"]
    T --> M["🔌 MCP: external tools"]
    T --> R["🗄️ RAG: find knowledge"]
    L --> C["⚡ Caching: cheaper repeats"]
    E["📏 Evals: does it work?"] -.measures.-> L
    G["🛡️ Hooks and guardrails"] -.controls.-> T
```

## 📖 Theory

| # | Topic | In one sentence |
|---|---|---|
| 1 | [Agent loop](3.1-theory/1-agent-loop.md) | Think, act, observe, repeat |
| 2 | [Tools and function calling](3.1-theory/2-tools-function-calling.md) | The model asks; your program executes |
| 3 | [MCP](3.1-theory/3-mcp.md) | A standard plug for external tools and data |
| 4 | [RAG and embeddings](3.1-theory/4-rag-embeddings.md) | Find the right pages before answering |
| 5 | [Evals](3.1-theory/5-evals.md) | Tests for AI behavior |
| 6 | [Caching and tokens](3.1-theory/6-caching-tokens.md) | Do not pay the full price for repeated text |
| 7 | [More mechanisms](3.1-theory/7-more-mechanisms.md) | Skills, memory, hooks, structured outputs, A2A... |

## 🧪 Practice

| # | Topic |
|---|---|
| 1 | [Exercises](3.2-practice/1-exercises.md) |
| 2 | [Eval template](3.2-practice/2-eval-template.md) |
| 3 | [Decision guide and checklists](3.2-practice/3-decision-guide.md) |

## 🧭 I have this problem...

| Problem | Look at |
|---|---|
| "It does not know my documents" | Direct files → then [RAG](3.1-theory/4-rag-embeddings.md) |
| "It cannot reach my system" | [Tools](3.1-theory/2-tools-function-calling.md) → [MCP](3.1-theory/3-mcp.md) |
| "I do not know if the change helped" | [Evals](3.1-theory/5-evals.md) |
| "It is too expensive" | [Caching and tokens](3.1-theory/6-caching-tokens.md) |
| "It never stops, or stops too soon" | [Agent loop](3.1-theory/1-agent-loop.md) |
| "I explain the same procedure every time" | [Skills](3.1-theory/7-more-mechanisms.md) |

Related: [2-harness](../2-harness/README.md) · [4-stacks](../4-stacks/README.md)
