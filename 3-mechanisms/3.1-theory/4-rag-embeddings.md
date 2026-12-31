# 4 — 🗄️ RAG and Embeddings

## 📌 Definitions

- **RAG** (Retrieval-Augmented Generation): retrieve relevant information from a knowledge base and add it
  to the prompt [1].
- **Embedding:** a list of numbers that represents the *meaning* of a text. Texts with similar meanings
  have nearby numbers.

🏠 **Everyday example:** an open-book exam. RAG finds the right pages; the model writes the answer.

## 🔄 How it works

```mermaid
flowchart LR
    subgraph P["1. Prepare (once)"]
        D["📚 Documents"] --> K["✂️ Chunks"] --> E["🔢 Embeddings"] --> V[("Vector DB")]
    end
    subgraph Q["2. Answer (each question)"]
        U["❓ Question"] --> S["🔎 Search"] --> R["📄 Best chunks"] --> M["🧠 Model"] --> A["💬 Answer + sources"]
    end
    V --> S
```

## 🔎 Two ways to search

| | Meaning (embeddings) | Exact words (BM25) |
|---|---|---|
| Finds "car" if you search "vehicle" | ✅ | ❌ |
| Finds the code `TS-999` | ⚠️ May miss it | ✅ |

Combining them works better. In Anthropic's tests, adding context to each chunk and combining both searches
reduced failed retrievals by **49%**, and by **67%** with reranking [1]. These are their data, not a guarantee.

## 🤔 Do I need RAG?

```mermaid
flowchart TD
    A["The model needs my information"] --> B{"Does it fit in<br/>the context?"}
    B -->|Yes| C["Include it directly + caching"]
    B -->|No| D{"Is it code or files<br/>the agent can search?"}
    D -->|Yes| E["Let the agent search<br/>(grep, code index)"]
    D -->|No| F["✅ RAG"]
```

In 2024, Anthropic suggested including the whole knowledge base in the prompt when it was under 200,000 tokens,
about 500 pages [1]. It is a reference point: a large context also has a cost and can suffer
[context rot](../../2-harness/2.1-theory/5-context-performance.md).

## 💥 Common failures

| Symptom | Probable cause |
|---|---|
| The answer exists but is not found | Bad chunks, or only semantic search |
| Correct page, wrong answer | Too many chunks, or missing context |
| Old information | The index was not updated |
| Shows private data | Permissions were not applied **during the search** |

> 🔬 Measure two things separately: did it **find** the right chunk? Did it **answer** well with it?

RAG reduces invented answers but does not eliminate them. Ask for sources, and allow "it is not in the documents".

## 📚 Sources

1. Anthropic — [Contextual Retrieval](https://www.anthropic.com/engineering/contextual-retrieval)

➡️ Next: [Evals](5-evals.md)
