<div align="center">

# 🧠 AI Concepts

**📖 Theory and 🧪 practice to get more out of AI agents on your own machine**

🔓 *Software-agnostic: the ideas apply to any agent, model, or tool*

[Basic concepts](1-basic%20concepts/README.md) ·
[Harness](2-harness/README.md) ·
[Mechanisms](3-mechanisms/README.md) ·
[Stacks](4-stacks/README.md) ·
[Software factory](5-software-factory/README.md) ·
[Best practices](6-best-practices/README.md) ·
[Integrations and defense](7-integrations-defense/README.md)

</div>

---

## 📑 Contents

- [📌 About](#-about)
- [🎯 Scope](#-scope)
- [🧭 Where to start](#-where-to-start)
- [📁 Modules](#-modules)
  - [1. Basic concepts](#1-basic-concepts)
  - [2. Harness](#2-harness)
  - [3. Mechanisms](#3-mechanisms)
  - [4. Stacks](#4-stacks)
  - [5. Software factory](#5-software-factory)
  - [6. Best practices](#6-best-practices)
  - [7. Integrations and defense](#7-integrations-and-defense)
- [🔄 How I evaluate a new tool](#-how-i-evaluate-a-new-tool)
- [🚧 Status](#-status)
- [📝 Notes](#-notes)

---

## 📌 About

This is a theoretical and practical collection of what I have learned and done to **optimize how I use AI
agents locally**.

I am constantly looking for new tools and testing ideas to see what is useful for this workflow. This is where
I write down what I find, so it is a **living document**, not a finished course.

It is **software-agnostic**: the concepts do not depend on one product. When a specific tool appears, it is an
example or a comparison, not a requirement.

## 🎯 Scope

| | Topic | Detail |
|---|---|---|
| ✅ | **Included** | Agents in any local harness (for example OpenCode, Claude Code, or Codex) that use models from any provider |
| ⏸️ | **Not for now** | Running models locally. There is only a [reference profile](2-harness/2.2-practice/2.2.1-profiles/profile-local-models.md) |
| 🚫 | **Out of scope** | Agents hosted in the cloud |

## 🧭 Where to start

```mermaid
flowchart LR
    A["1. Basic concepts"] --> B["2. Harness"] --> C["3. Mechanisms"] --> D["4. Stacks"]
    D --> E["5. Software factory"] --> F["6. Best practices"] --> G["7. Integrations and defense"]
```

| If you... | Go to |
|---|---|
| are new to AI agents | [Basic concepts](1-basic%20concepts/README.md) |
| want to configure your agent | [Config profiles](2-harness/2.2-practice/1-config-profiles.md) |
| have a specific problem | [Decision guide](3-mechanisms/3.2-practice/3-decision-guide.md) |
| are looking for ready-made skills | [Choosing a stack](4-stacks/4.2-practice/2-choosing-a-stack.md) |
| want agents to do complete tasks | [Minimal factory](5-software-factory/5.2-practice/1-minimal-factory.md) |
| want to protect a product | [Defense plan](7-integrations-defense/7.2-practice/2-defense-plan.md) |
| only have 10 minutes | [Practices by phase](6-best-practices/6.2-practice/1-practices-by-phase.md) |
| do not understand a word | [Glossary](6-best-practices/6.1-theory/2-glossary.md) |

## 📁 Modules

> 📖 **Theory** = understand it · 🧪 **Practice** = apply it

### 1. Basic concepts

The foundations, with no prior knowledge needed. → [Open module](1-basic%20concepts/README.md)

| Block | Topics |
|---|---|
| 📖 **Base of use** | [LLM](1-basic%20concepts/1-llm-definition.md) · [Prompting](1-basic%20concepts/2-prompting-definition.md) · [Hallucinations](1-basic%20concepts/3-hallucinations-definition.md) |
| 📖 **How an agent works** | [Agents](1-basic%20concepts/4-agents-definition.md) · [Configuration files](1-basic%20concepts/5-agent-configuration-definition.md) · [Harness](1-basic%20concepts/6-harness-definition.md) |
| 📖 **Practical complements** | [Context window](1-basic%20concepts/7-context-window-definition.md) · [Skills and subagents](1-basic%20concepts/8-skills-subagents-definition.md) · [Cost and security](1-basic%20concepts/9-cost-security-definition.md) · [Data privacy](1-basic%20concepts/10-data-privacy-definition.md) |

### 2. Harness

How to configure what surrounds the model. → [Open module](2-harness/README.md)

| Block | Topics |
|---|---|
| 📖 **Theory** | [Landscape](2-harness/2.1-theory/2-harness-landscape.md) · [Configuration](2-harness/2.1-theory/3-configuration-principles.md) · [Permissions](2-harness/2.1-theory/4-permissions-security.md) · [Context](2-harness/2.1-theory/5-context-performance.md) · [Models](2-harness/2.1-theory/6-models-and-tuning.md) · [Performance](2-harness/2.1-theory/7-performance-patterns.md) |
| 🧪 **Practice** | [5 config profiles](2-harness/2.2-practice/1-config-profiles.md) · [Exercises](2-harness/2.2-practice/2-exercises.md) · [Checklists and audit](2-harness/2.2-practice/3-checklists-audit.md) · [Usage audit](2-harness/2.2-practice/4-usage-audit.md) · [Data privacy layer](2-harness/2.2-practice/5-data-privacy-layer.md) · [Secrets](2-harness/2.2-practice/6-secrets-management.md) · [Working method](2-harness/2.2-practice/7-working-method.md) · [Bug registry](2-harness/2.2-practice/8-bug-registry.md) |

### 3. Mechanisms

The pieces that make an agent work, and when to use each one. → [Open module](3-mechanisms/README.md)

| Block | Topics |
|---|---|
| 📖 **Theory** | [Agent loop](3-mechanisms/3.1-theory/1-agent-loop.md) · [Tools](3-mechanisms/3.1-theory/2-tools-function-calling.md) · [MCP](3-mechanisms/3.1-theory/3-mcp.md) · [RAG](3-mechanisms/3.1-theory/4-rag-embeddings.md) · [Evals](3-mechanisms/3.1-theory/5-evals.md) · [Caching and tokens](3-mechanisms/3.1-theory/6-caching-tokens.md) · [More](3-mechanisms/3.1-theory/7-more-mechanisms.md) |
| 🧪 **Practice** | [Exercises](3-mechanisms/3.2-practice/1-exercises.md) · [Eval template](3-mechanisms/3.2-practice/2-eval-template.md) · [Decision guide](3-mechanisms/3.2-practice/3-decision-guide.md) |

### 4. Stacks

Ready-made sets of skills and rules that run on a harness. → [Open module](4-stacks/README.md)

| Block | Topics |
|---|---|
| 📖 **Theory** | [What is a stack](4-stacks/4.1-theory/1-what-is-a-stack.md) · [pstack](4-stacks/4.1-theory/2-pstack.md) · [gstack](4-stacks/4.1-theory/3-gstack.md) · [mstack](4-stacks/4.1-theory/4-mstack.md) · [Karpathy guidelines](4-stacks/4.1-theory/5-karpathy-guidelines.md) · [tstack and others](4-stacks/4.1-theory/6-tstack-and-others.md) · [Comparison](4-stacks/4.1-theory/7-comparison.md) · [Compatibility](4-stacks/4.1-theory/8-compatibility.md) |
| 🧪 **Practice** | [Installation](4-stacks/4.2-practice/1-installation.md) · [Choosing](4-stacks/4.2-practice/2-choosing-a-stack.md) · [Combining](4-stacks/4.2-practice/3-combining-stacks.md) · [Checklists](4-stacks/4.2-practice/4-checklists.md) |

### 5. Software factory

How to build a system that turns requests into verified software. → [Open module](5-software-factory/README.md)

| Block | Topics |
|---|---|
| 📖 **Theory** | [What it is](5-software-factory/5.1-theory/1-what-is-a-software-factory.md) · [Autonomy levels](5-software-factory/5.1-theory/2-autonomy-levels.md) · [Specifications](5-software-factory/5.1-theory/3-specifications.md) · [Orchestration and verification](5-software-factory/5.1-theory/4-orchestration-verification.md) · [Risks and costs](5-software-factory/5.1-theory/5-risks-and-costs.md) |
| 🧪 **Practice** | [Minimal factory](5-software-factory/5.2-practice/1-minimal-factory.md) · [Templates](5-software-factory/5.2-practice/2-templates.md) · [Checklists](5-software-factory/5.2-practice/3-checklists.md) |

### 6. Best practices

What works, the evidence behind it, and how to evaluate what is new. → [Open module](6-best-practices/README.md)

| Block | Topics |
|---|---|
| 📖 **Theory** | [Evidence](6-best-practices/6.1-theory/1-evidence.md) · [Glossary](6-best-practices/6.1-theory/2-glossary.md) |
| 🧪 **Practice** | [Practices by phase](6-best-practices/6.2-practice/1-practices-by-phase.md) · [Tool radar](6-best-practices/6.2-practice/2-tool-radar.md) |

### 7. Integrations and defense

How to connect the harness to monitoring, and protect products from other AIs. → [Open module](7-integrations-defense/README.md)

| Block | Topics |
|---|---|
| 📖 **Theory** | [Integrations](7-integrations-defense/7.1-theory/1-integrations.md) · [Monitoring and awareness](7-integrations-defense/7.1-theory/2-monitoring-awareness.md) · [Threats from AI](7-integrations-defense/7.1-theory/3-ai-threats.md) · [Defense layers](7-integrations-defense/7.1-theory/4-defense-layers.md) |
| 🧪 **Practice** | [Connect monitoring](7-integrations-defense/7.2-practice/1-connect-monitoring.md) · [Defense plan](7-integrations-defense/7.2-practice/2-defense-plan.md) · [Incident playbook](7-integrations-defense/7.2-practice/3-incident-playbook.md) · [Team awareness](7-integrations-defense/7.2-practice/4-team-awareness.md) |

## 🔄 How I evaluate a new tool

I look for tools that are light, customizable, and compatible with the models I use. The complete method is in the
[Tool radar](6-best-practices/6.2-practice/2-tool-radar.md).

```mermaid
flowchart LR
    A["Discover"] --> B["Understand"] --> C["Test on a<br/>real project"] --> D{"Does it help?"}
    D -->|Yes| E["Adopt it"]
    D -->|No| F["Discard it"]
```

## 🚧 Status

| Item | Status |
|---|---|
| Documentation for the seven modules | ✅ Written |
| Connecting monitoring and testing the defense plan | ⏳ Pending |
| Building the minimal factory on a real project | ⏳ Pending |
| Comparing config profiles on a real project | ⏳ Pending |
| Installing and testing the stacks | ⏳ Pending |

Decisions and next steps are in [plan.md](plan.md) *(in Spanish)*.

## 📝 Notes

- Ratings in the tables are my own judgment, not benchmarks.
- Versions, prices, and provider policies change quickly. Check the official source before you rely on them.
