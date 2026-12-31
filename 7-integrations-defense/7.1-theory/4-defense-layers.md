# 4 — 🛡️ Defense Layers

## 📌 Idea

No defense stops everything. Several layers make an attack slower, more visible, and less harmful.

```mermaid
flowchart LR
    A["🚪 1. Reduce<br/>what is exposed"] --> B["🪪 2. Identify<br/>and authorize"] --> C["🚦 3. Limit<br/>and filter"] --> D["🧱 4. Contain<br/>my AI"] --> E["👁️ 5. Detect"] --> F["🚑 6. Respond<br/>and recover"]
```

## 🧅 The layers

| Layer | What to do | Open source examples |
|---|---|---|
| 🚪 **Reduce** | Close what is not used; update quickly; scan dependencies | [OSV-Scanner](https://github.com/google/osv-scanner) |
| 🪪 **Authorize** | Check permission **on each object**, on the server; MFA or passkeys | — |
| 🚦 **Limit** | Limits per user, key, and operation, not only per IP | [CrowdSec](https://github.com/crowdsecurity/crowdsec), [Anubis](https://github.com/TecharoHQ/anubis) |
| 🧱 **Contain** | Minimum tools; approval for important actions | — |
| 👁️ **Detect** | Central logs, alerts, honeytokens | [Wazuh](https://github.com/wazuh/wazuh), [OpenTelemetry](https://opentelemetry.io/) |
| 🚑 **Respond** | Playbook, key rotation, tested backups | — |

*These are examples to evaluate with the [Tool radar](../../6-best-practices/6.2-practice/2-tool-radar.md), not
recommendations after a test.*

> 🎯 **If you only do one:** authorization on the server. A limit slows down an attacker; bad authorization gives them
> the data on the first try.

## 🤖 Not all bots are bad

| Type | Example | Treatment |
|---|---|---|
| ✅ Useful and identified | Search engines, monitoring | Allow |
| 🟡 AI crawlers | They collect content | Decide: allow, limit, or block |
| 🟡 A user's agent | It buys or books for a person | Allow with limits and confirmation |
| 🔴 Hidden or abusive | It changes identity, ignores rules | Challenge or block |

- 📄 **`robots.txt` is a request, not a lock.** Its own standard says that it is *not* a form of access authorization [1].
- 🪪 **The name can be false.** Anybody can write "Googlebot". There are proposals such as **Web Bot Auth**, where the bot
  signs its requests with cryptography [2].
- ⚖️ **Each block has a cost.** Anubis itself warns that it can stop good bots, such as the Internet Archive.

## 🧱 If my product has AI

The central rule from the NCSC: use **deterministic** protections, which limit what the system can do, and do not trust
only in stopping the malicious text [3].

| ✅ Works better | ❌ Not enough alone |
|---|---|
| The agent acts with the **user's** permissions, not as administrator | "Do not reveal secrets" in the prompt |
| Closed list of tools, with validated parameters | A filter of forbidden words |
| Human confirmation to pay, delete, send, or publish | Another model as the only judge |
| Output treated as untrusted: no direct SQL, HTML, or commands | Trusting because "it is our model" |
| Separate data from each client | One memory shared by all |

> 💡 **Test:** imagine that the attacker controls everything the model writes. What could they do? That is your real risk.

## 🍯 Honeytokens

A **honeytoken** is a false piece of data that nobody should use: a key, a user, a document. If somebody uses it, you
have an alert with very few false positives.

- **Classic:** the [Canarytokens](https://docs.canarytokens.org/guide/) type. They warn when somebody **uses** them.
- **For agents:** Anthropic published in December 2026 a version that also **stops** the model as soon as it *reads* the
  token. It needs inference hooks, available to Claude Enterprise users [4].

⚠️ Never use a real key as a honeytoken, and write down where each one is.

## 📚 Sources

1. IETF — [RFC 9309: Robots Exclusion Protocol](https://www.rfc-editor.org/rfc/rfc9309.html)
2. Cloudflare — [Web Bot Auth](https://developers.cloudflare.com/bots/reference/bot-verification/web-bot-auth/)
3. NCSC — [Prompt injection is not SQL injection](https://www.ncsc.gov.uk/blog-post/prompt-injection-is-not-sql-injection)
4. Anthropic — [Containing AI agents with honeytokens](https://www.anthropic.com/research/honeytokens)
5. OWASP — [LLM prompt injection prevention](https://cheatsheetseries.owasp.org/cheatsheets/LLM_Prompt_Injection_Prevention_Cheat_Sheet.html) ·
   [AI agent security](https://cheatsheetseries.owasp.org/cheatsheets/AI_Agent_Security_Cheat_Sheet.html)

➡️ Next: [Practice — connect monitoring](../7.2-practice/1-connect-monitoring.md)
