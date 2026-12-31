# 2 — 📖 Glossary

One sentence for each term, and where to read more.

## 🧠 Basics

| Term | Meaning | More |
|---|---|---|
| **LLM** | A model that predicts the next piece of text | [LLM](../../1-basic%20concepts/1-llm-definition.md) |
| **Token** | The unit in which text is measured and charged | [Caching and tokens](../../3-mechanisms/3.1-theory/6-caching-tokens.md) |
| **Prompt** | The instructions and data that you give the model | [Prompting](../../1-basic%20concepts/2-prompting-definition.md) |
| **Hallucination** | A false answer that sounds correct | [Hallucinations](../../1-basic%20concepts/3-hallucinations-definition.md) |
| **Context window** | Everything the model can use at one moment | [Context window](../../1-basic%20concepts/7-context-window-definition.md) |
| **Context rot** | Loss of accuracy as the context grows | [Context](../../2-harness/2.1-theory/5-context-performance.md) |
| **Agent** | An LLM with tools, working in a loop | [Agents](../../1-basic%20concepts/4-agents-definition.md) |

## 🛠️ Harness and mechanisms

| Term | Meaning | More |
|---|---|---|
| **Harness** | The program that runs the agent and gives it tools and limits | [Harness](../../2-harness/2.1-theory/1-what-is-a-harness.md) |
| **MCP** | A standard to connect tools and data | [MCP](../../3-mechanisms/3.1-theory/3-mcp.md) |
| **Skill** | Instructions loaded only when they are needed | [Skills](../../1-basic%20concepts/8-skills-subagents-definition.md) |
| **Subagent** | An agent with its own context for one task | [Subagents](../../1-basic%20concepts/8-skills-subagents-definition.md) |
| **Hook** | A command that the harness always runs at a given moment | [More mechanisms](../../3-mechanisms/3.1-theory/7-more-mechanisms.md) |
| **RAG** | Finding relevant documents before answering | [RAG](../../3-mechanisms/3.1-theory/4-rag-embeddings.md) |
| **Eval** | A test for the behavior of an AI | [Evals](../../3-mechanisms/3.1-theory/5-evals.md) |
| **Stack** | A set of skills and rules with a way of working | [Stacks](../../4-stacks/4.1-theory/1-what-is-a-stack.md) |
| **Worktree** | A second folder of the same Git repository, on another branch | [Minimal factory](../../5-software-factory/5.2-practice/1-minimal-factory.md) |

## 🏭 Software factory

| Term | Meaning | More |
|---|---|---|
| **Software factory** | A repeatable system that turns requests into verified software | [Definition](../../5-software-factory/5.1-theory/1-what-is-a-software-factory.md) |
| **Dark factory** | A factory where nobody looks at the code | [Autonomy levels](../../5-software-factory/5.1-theory/2-autonomy-levels.md) |
| **Spec / SDD** | A description of what to build / working from it | [Specifications](../../5-software-factory/5.1-theory/3-specifications.md) |
| **Orchestration** | Deciding who does each step, and when | [Orchestration](../../5-software-factory/5.1-theory/4-orchestration-verification.md) |
| **Quality gate** | A check that stops the process if it fails | [Orchestration](../../5-software-factory/5.1-theory/4-orchestration-verification.md) |
| **Hidden scenario** | An acceptance test that the agent cannot see | [Orchestration](../../5-software-factory/5.1-theory/4-orchestration-verification.md) |
| **Ralph loop** | Repeating the same prompt in a loop, with progress saved in files ([origin](https://ghuntley.com/ralph/)) | [Agent loop](../../3-mechanisms/3.1-theory/1-agent-loop.md) |
| **Verification tax** | Time saved writing that is spent checking | [Risks and costs](../../5-software-factory/5.1-theory/5-risks-and-costs.md) |

## 🔐 Security

| Term | Meaning | More |
|---|---|---|
| **Prompt injection** | External text that gives orders to the agent | [Permissions](../../2-harness/2.1-theory/4-permissions-security.md) |
| **Sandbox** | An environment that limits the damage | [Permissions](../../2-harness/2.1-theory/4-permissions-security.md) |
| **Least privilege** | Giving only the access that is needed | [Cost and security](../../1-basic%20concepts/9-cost-security-definition.md) |
| **Vault** | A protected place for secrets | [Secrets management](../../2-harness/2.2-practice/6-secrets-management.md) |

➡️ Next: [Practices by phase](../6.2-practice/1-practices-by-phase.md)
