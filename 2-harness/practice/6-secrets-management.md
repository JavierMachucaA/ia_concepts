# 6 — 🔑 Secrets Management

> 🗓️ Checked on **2026-12-31**. This is a design guide: nothing here is installed or tested yet.
> It completes step 3 of the [Data privacy layer](5-data-privacy-layer.md).

## 📌 Idea

Blocking `.env` reduces the risk; **not having the secret there** removes most of it. A **vault** stores the
secrets, and the project keeps only a *reference* to them.

🏠 **Everyday example:** a hotel safe. Your notebook says "passport: safe, room 12". Someone who reads the
notebook learns where it is, but cannot take it.

```mermaid
flowchart LR
    A["🤖 Agent"] -->|"sees only references"| B["📄 .env.example<br/>names, no values"]
    A -->|"asks to run"| C["🧰 Wrapper<br/>approved command"]
    C --> D["🔐 Vault"]
    D -->|"value, only while it runs"| E["⚙️ Your app"]
```

## 🧭 Build it or use one?

**Do not write your own vault.** Encryption, access control, rotation, and audit are easy to get wrong. What is
worth building is a **small wrapper** around an existing vault.

| Option | Good for | ⚠️ Consider |
|---|---|---|
| **Password manager with CLI** (for example 1Password) | One person or a small team, local work | Paid; loads secrets only while a command runs, and masks them in its output [1] |
| **Cloud vault** (for example Azure Key Vault) | Company apps that already use that cloud | Use managed identities, and one vault per app and environment [2] |
| **PowerShell SecretManagement** | Simple scripts on Windows | Feature complete; no longer actively developed [3] |
| **Own encrypted file** | ❌ Avoid | You become responsible for the security |

**Rule:** if the company already has an approved vault, use that one.

## 🧰 The wrapper: minimum design

A script such as `run-with-secrets <task>`:

| It must | It must not |
|---|---|
| Accept only a **fixed list** of tasks (`test`, `dev`, `migrate-dev`) | Accept any command |
| Load only the secrets that task needs | Load the whole vault |
| Pass them to the process, only while it runs | Write them to a file |
| Record who, when, and which **name** | Record the value |
| Use development credentials | Have access to production |

> ⚠️ **Why a fixed list?** If the agent can choose the command, it can ask the wrapper to print the variables.
> Masking helps, but it is not a barrier: the value can be transformed before it is printed.

## 📏 Rules for the agent

```markdown
## Secrets
- Never read, print, or ask for secret values. Use names only.
- To run something that needs secrets, use `run-with-secrets <task>`.
- If you find a secret in a file or a log: stop, tell me the location and type, and do not repeat it.
```

These rules are guidance. The [permissions](5-data-privacy-layer.md) and the vault are the real control.

## 🚨 If a secret leaks

1. **Revoke** it and create a new one. Do this first.
2. Check the access log: was it used?
3. Remove it from files, history, and agent logs.
4. Write it down in the [bug registry](8-bug-registry.md), without the value.

## 🪜 Start small

- [ ] List your secrets by **name**, and where each one is today.
- [ ] Move one development project to the vault.
- [ ] Leave a `.env.example` with names only.
- [ ] Add a secret scanner before each commit (for example Gitleaks [4]; its author now focuses on Betterleaks).
- [ ] Test it with a fake secret: can the agent get the value?
- [ ] Rotate the secrets that were in plain text files.

## 📚 Sources

1. 1Password — [op run](https://developer.1password.com/docs/cli/reference/commands/run/)
2. Microsoft — [Azure Key Vault best practices](https://learn.microsoft.com/en-us/azure/key-vault/general/best-practices)
3. Microsoft — [SecretManagement overview](https://learn.microsoft.com/en-us/powershell/utility-modules/secretmanagement/overview)
4. [Gitleaks](https://github.com/gitleaks/gitleaks)
5. OWASP — [Secrets management cheat sheet](https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html)

➡️ Next: [Working method](7-working-method.md)
