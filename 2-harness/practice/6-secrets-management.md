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

The method does not depend on a product. Any tool works if it can:

- [ ] Encrypt the secrets when they are stored
- [ ] Give them to **one process**, without writing them to a file
- [ ] Separate development from production
- [ ] Change or revoke access
- [ ] Record who used what (essential for a team)

**Two types, with open source examples:**

| Type | Example | Good for | ⚠️ Consider |
|---|---|---|---|
| 📄 **Encrypted file** | [SOPS](https://github.com/getsops/sops) (MPL-2.0) + [age](https://github.com/FiloSottile/age) (BSD-3-Clause) | One person or a small team; no server | You must protect the key; no central access log |
| 🏦 **Vault server** | [OpenBao](https://github.com/openbao/openbao) (MPL-2.0) | Teams, several apps, audit log [1] | You must operate it: backups, updates, availability |

**Start with the encrypted file.** Move to a server when you need central access control or audit. If your
organization already has an approved vault, use that one: the method is the same.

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
> Some tools hide known values in the output, but that is not a barrier: the value can be transformed first.

## 🧪 Example: SOPS + age

> Based on the official documentation; **not tested here**. Try it first with fake values.

**1. Create your key**, outside any project. On Windows, SOPS looks for it in `%AppData%\sops\age\keys.txt` [2]:

```powershell
New-Item -ItemType Directory -Force "$env:APPDATA\sops\age"
age-keygen -o "$env:APPDATA\sops\age\keys.txt"
```

It shows a **public** key (`age1...`). The file contains the **private** key: never share it, and keep a safe backup.
If you lose it, you lose the secrets.

**2. Tell the project which key to use**, in `.sops.yaml`. Only the public key goes here:

```yaml
creation_rules:
  - path_regex: secrets\.dev\.enc\.yaml$
    age: age1_your_public_key
```

**3. Create the secrets** in your own terminal, not through the agent. SOPS opens your editor and saves the file encrypted:

```powershell
sops edit secrets.dev.enc.yaml
```

**4. Run with secrets.** `exec-env` gives them only to that process, without writing them to disk [3]. This is the wrapper,
`run-with-secrets.ps1`:

```powershell
param([Parameter(Mandatory)][ValidateSet('test', 'dev')][string]$Task)

$commands = @{ test = 'npm test'; dev = 'npm run dev' }
sops exec-env secrets.dev.enc.yaml $commands[$Task]
```

**5. Close the direct path.** In each harness, block:

| Block | Why |
|---|---|
| Reading the `sops/age` folder | It contains the private key |
| `sops decrypt`, `sops edit`, and `sops exec-env` typed by the agent | They would skip the fixed list |
| Editing `run-with-secrets.ps1` and `package.json` scripts without review | They decide what runs with the secrets |

> ⚠️ **Limit:** the agent runs with your user, so these blocks reduce the risk but do not remove it. For stronger
> protection, run the agent in a container or with another user that has no access to the key.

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

1. OpenBao — [Audit devices](https://openbao.org/docs/audit/)
2. SOPS — [age identities](https://github.com/getsops/docs/blob/main/content/en/docs/usage/identities/age/_index.md)
3. SOPS — [Passing secrets to other processes](https://github.com/getsops/docs/blob/main/content/en/docs/usage/advanced/_index.md)
4. [Gitleaks](https://github.com/gitleaks/gitleaks)
5. OWASP — [Secrets management cheat sheet](https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html)

➡️ Next: [Working method](7-working-method.md)
