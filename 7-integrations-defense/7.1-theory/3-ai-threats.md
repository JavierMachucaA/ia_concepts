# 3 — 🎯 Threats from AI

## 📌 Idea

AI does not create a completely new type of attack: it makes known attacks **faster, cheaper, and more frequent**. In
addition, if your product uses AI, it has a new way in.

## 📰 What has already happened

In September 2025, Anthropic detected a campaign that used Claude Code against about 30 organizations, and succeeded in a
small number of cases [1]:

- AI did **80–90%** of the work, with 4 to 6 human decisions per campaign.
- It made thousands of requests, *often multiple per second*.
- It also **failed**: it invented credentials, and presented public information as secret.

The British NCSC says that the time between publishing a vulnerability and its exploitation *"has shrunk to days"*, and
that AI will almost certainly reduce it further [2].

> 🎯 **Practical consequence:** updating once a month is not enough for what is exposed to the internet.

## 🗺️ Four ways to affect a product

```mermaid
flowchart TD
    A["🤖 External AI"] --> B["1. Attacks the platform<br/>vulnerabilities, passwords"]
    A --> C["2. Abuses the business<br/>scraping, purchases, accounts"]
    A --> D["3. Deceives my AI<br/>prompt injection"]
    A --> E["4. Enters through the supply chain<br/>packages, skills, MCP"]
```

### 1. Attack on the platform

The same failures as always, found sooner: broken access control, weak authentication, bad configuration. The
[OWASP API Top 10](https://owasp.org/API-Security/editions/2023/en/0x11-t10/) is a good list to review.

### 2. Abuse of the business

**Without breaking anything:** copying your content, creating accounts, buying all the stock, or increasing your costs.
OWASP calls these *automated threats* [3]. In APIs, the relevant risks are API4 (consumption without limits) and API6
(sensitive business flows).

### 3. Deception of my AI

If your product has a chat, an assistant, or an agent, somebody can give it orders in a message, a document, or a web
page.

> ⚠️ **It has no complete solution today.** The NCSC says that it may never be fully mitigated like SQL injection,
> because a model does not separate *data* from *instructions*. It recommends reducing the **impact** with controls that
> do not depend on the model [4].

### 4. Supply chain

Models sometimes recommend packages that **do not exist**: at least 5.2% on average in commercial models and 21.7% in open
ones, in a study with 16 models [5]. An attacker can publish a package with that name and wait. *The models are from
2024; today's numbers may be different.*

The same applies to skills, MCP servers, and instructions in repositories.

## 📊 What should I look at first?

| If your product... | Priority |
|---|---|
| Has users and an API | 1: access control and authentication |
| Has valuable public content or limited stock | 2: abuse |
| Includes an assistant or an agent | 3: injection |
| Is developed with agents | 4: supply chain |

## 📚 Sources

1. Anthropic — [Disrupting an AI-orchestrated cyber espionage campaign](https://www.anthropic.com/news/disrupting-AI-espionage)
2. NCSC — [Impact of AI on cyber threat from now to 2027](https://www.ncsc.gov.uk/report/impact-ai-cyber-threat-now-2027)
3. OWASP — [Automated threats to web applications](https://owasp.org/www-project-automated-threats-to-web-applications/)
4. NCSC — [Prompt injection is not SQL injection](https://www.ncsc.gov.uk/blog-post/prompt-injection-is-not-sql-injection)
5. Spracklen et al. — [We have a package for you!](https://arxiv.org/abs/2406.10279)

➡️ Next: [Defense layers](4-defense-layers.md)
