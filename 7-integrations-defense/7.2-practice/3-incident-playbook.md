# 3 — 🚨 Incident Playbook

> Fill it in **before** you need it, and keep a copy outside the systems that could fail. For a complete framework, see
> [NIST SP 800-61r3](https://csrc.nist.gov/pubs/sp/800/61/r3/final).

## 📇 Contacts

```markdown
Technical decision:            Substitute:
Security:                      Legal / privacy:
Cloud, domain, and AI providers:
Alternative channel if chat or email is compromised:
```

## 🔁 The sequence

```mermaid
flowchart LR
    A["🔍 Confirm"] --> B["🧯 Contain"] --> C["📸 Preserve<br/>evidence"] --> D["🔑 Eradicate<br/>and rotate"] --> E["♻️ Recover"] --> F["📝 Learn"]
```

**Contain without destroying:** isolate the machine or cut its access, but do not delete it. You will need the logs.

## 📕 Case 1: one of my agents behaves strangely

1. Stop the session. Disconnect its network if data may be going out.
2. **Revoke** the credentials that it could read, not only the ones that it used.
3. Save the session log, the diff, and the list of MCP servers and skills.
4. Look for permanent changes: `AGENTS.md`, hooks, saved memory, CI, scheduled tasks, new keys.
5. Find what it read just before: a page, a ticket, a package.
6. Start from a clean copy. Do not continue the same session.

## 📗 Case 2: bots or an external agent are attacking my product

1. Is it a load problem, abuse, or an intrusion? Look at **what they got**, not only at how much they asked for.
2. Apply limits to the affected route. Block by behavior, because IP addresses change.
3. If there are stolen accounts: close sessions, and request a new password and MFA.
4. Close the vulnerability. A block only gives you time.
5. Check whether good users and bots still have access.
6. Report it to the provider of the infrastructure or of the AI. **Do not attack back.**

## 📘 Case 3: my product's AI was deceived

1. Disable the **tool** that was abused; if necessary, the whole AI function.
2. Find what data it showed, or what actions it did, and for which users.
3. Delete the malicious content from documents, memory, and indexes.
4. Correct the **permission** that allowed it. Changing only the prompt is not a correction.
5. Add the case to the automatic tests.

## 📙 Case 4: a secret was leaked

1. Revoke it and create a new one, **now**.
2. Check its use since the day it was exposed.
3. Remove it from code, history, and logs ([guide](../../2-harness/2.2-practice/6-secrets-management.md)).

## ⚖️ Communication

If there is personal data, the law or a contract may require you to notify within a short period. Call the legal or privacy
team **on the first day**, not at the end. Say what is known, what is not, and when there will be more information.

## 📝 Learn

Within one week, without looking for someone to blame: an entry in the
[bug registry](../../2-harness/2.2-practice/8-bug-registry.md), with a new defense and an owner.

## 🎮 Exercise: 45 minutes, every 3 months

1. Choose one case. One person tells what is happening, step by step.
2. The team says what it would do, and **shows** where: which panel, which button, which permission.
3. Write down each "I do not know" and each "I do not have access".
4. Choose three improvements, with a date.

➡️ Next: [Team awareness](4-team-awareness.md)
