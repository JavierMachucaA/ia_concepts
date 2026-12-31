# 1 — 🤖 What is an LLM (Large Language Model)

> 📖 Detailed definitions for point 1 of [README.md](README.md).

## 📌 Definition

An **LLM (Large Language Model)** is a type of artificial intelligence model trained
on massive amounts of text to understand and generate human-like language.

- 🏗️ **Large**: refers to the billions of parameters (internal numerical weights) it contains.
- 🗣️ **Language Model**: it models (predicts) language — specifically, the next piece of text
  (a **token**) given everything that came before it.

> 💡 **In one sentence:** an LLM predicts the most likely next token, over and over, until it
> completes an answer.

## ⚙️ How it works (simplified)

```mermaid
flowchart LR
    A[📚 Massive text corpora] -->|training| B[🧠 Model weights]
    B -->|inference| C[💬 Your prompt]
    C --> D[📤 Generated tokens]
    D -->|repeat| C
```

1. 🏋️ **Training**: the model is fed huge corpora of text (books, websites, code...).
   It adjusts its internal weights to predict missing text. This phase is expensive
   and done once by the provider.
2. ⚡ **Inference**: when you send a prompt, the model runs forward through its weights
   and outputs tokens one at a time. This is the phase you pay for.

## 🎛️ Key characteristics

| Characteristic | 🎯 Meaning |
|---|---|
| 🎲 **Probabilistic** | Same prompt can give different answers each time (temperature). |
| 🧽 **No memory** | It only "remembers" what is inside the current context window. |
| 🚫 **No true reasoning** | It produces plausible text based on patterns, not verified logic. |
| 📅 **Knowledge cutoff** | It doesn't know events after its training date unless given context. |

## ⚖️ Training vs. Inference

| | 🏋️ Training | ⚡ Inference |
|---|---|---|
| **When** | Once, by the provider | Every time you send a prompt |
| **Cost** | Extremely high (GPUs, months) | Billed per token used |
| **You control it?** | No (except fine-tuning) | Yes: prompts and context |

## 🚫 What it is NOT

- 🗄️ It is **not a database**: it doesn't look up answers, it generates them.
- 🤖 It is **not conscious**: no understanding, intentions, or feelings.
- 🎯 It is **not deterministic**: identical inputs may yield different outputs.

## 📖 Vocabulary

- 🪙 **Token**: a unit of text (word, part of word, or character). Costs and limits are measured in tokens.
- ⚙️ **Parameters**: internal weights learned during training; "large" means billions of them.
- ✍️ **Prompt**: the input text you send to the model.
- 📤 **Completion / Output**: the text the model generates in response.

## 🌉 Why this matters before point 2 ([✍️ Prompting](2-prompting-definition.md))

> ⚠️ Since the model only reacts to what is inside its context, **the quality of your input
> (prompt) determines the quality of the output**. That is the bridge to the next topic.
