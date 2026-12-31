# 5 — ⚠️ Risks and Costs

## 📌 Idea

A factory multiplies what you already have. DORA describes AI as an **amplifier** of the strengths *and* weaknesses of an
organization [1]. With good tests, you get more good software. Without them, you get more problems, sooner.

## 📉 The main risks

| Risk | 🔍 What it looks like | 🛡️ Defense |
|---|---|---|
| **Verification tax** | You save time writing, and lose it checking [2] | Automatic gates, small changes |
| **Instability** | More deliveries, and more failures: DORA found both together [2] | Fast rollback, gradual delivery |
| **Drift** | The code becomes inconsistent little by little | Automatic rules, periodic cleaning |
| **Loss of understanding** | Nobody can explain how it works | A person responsible for each area |
| **False approval** | "Looks good to me" without reading | Small PRs; go down one level |
| **Cost without limit** | A loop that repeats all night | Limit of attempts, time, and money |

OpenAI's team spent every Friday, 20% of the week, cleaning low-quality code before automating it. It also says that it
**does not know yet** how the architecture will evolve over years [3].

## 🔐 Security

A factory gives agents tools, credentials, and external content at the same time. OWASP has a specific list for
agents [4]:

| Code | Risk | In a factory |
|---|---|---|
| ASI01 | Goal hijack | A ticket contains hidden instructions |
| ASI02 | Tool misuse | A permitted command used to delete |
| ASI03 | Identity and privilege abuse | The agent uses **your** credentials |
| ASI04 | Supply chain | A malicious MCP server or skill |
| ASI05 | Unexpected code execution | Installation scripts |
| ASI06 | Memory and context poisoning | A false "lesson" saved for all sessions |
| ASI07 | Insecure communication between agents | One agent trusts another without checking |
| ASI08 | Cascading failures | One error goes through all the stages |
| ASI09 | Human trust exploitation | A convincing explanation of a bad change |
| ASI10 | Rogue agents | It acts outside its objective |

Basic protection: the [Data privacy layer](../../2-harness/2.2-practice/5-data-privacy-layer.md) and
[Secrets management](../../2-harness/2.2-practice/6-secrets-management.md).

## 💰 What it costs

| Public case | Cost reported | Result |
|---|---|---|
| C compiler, 16 agents [5] | About $20,000 | 100,000 lines. It compiles Linux, but is not a full replacement for a real compiler |
| StrongDM [6] | It suggests at least $1,000 a day per engineer | Its own factory |

Simon Willison, who described the StrongDM case with interest, also says that at about $20,000 a month per engineer it
is *"far less interesting"* to him [6].

**Calculate the cost per accepted result:**

```text
(tokens + your review time + corrections) ÷ changes accepted and still in use after 30 days
```

## 🤔 When it is not worth it

- The project is small, or each task is different.
- There are no tests, and nobody will write them.
- You cannot say what "correct" means.
- Review is already the bottleneck.
- The data cannot leave, and you have no approved provider.

In those cases, a good [harness](../../2-harness/README.md) at level 2 or 3 is enough.

## 📚 Sources

1. DORA — [State of AI-assisted Software Development 2025](https://dora.dev/research/2025/dora-report/)
2. DORA — [Balancing AI tensions](https://dora.dev/insights/balancing-ai-tensions/)
3. OpenAI — [Harness engineering](https://openai.com/index/harness-engineering/)
4. OWASP — [Top 10 for Agentic Applications](https://genai.owasp.org/2025/12/09/owasp-top-10-for-agentic-applications-the-benchmark-for-agentic-security-in-the-age-of-autonomous-ai/)
5. Anthropic — [Building a C compiler with parallel Claudes](https://www.anthropic.com/engineering/building-c-compiler)
6. Simon Willison — [How StrongDM's AI team build serious software without even looking at the code](https://simonwillison.net/2026/Feb/7/software-factory/)

➡️ Next: [Practice — minimal factory](../5.2-practice/1-minimal-factory.md)
