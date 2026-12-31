# 3 — ✅ Checklists

## 🚦 Am I ready to start?

- [ ] The project is in Git, and I can go back in minutes
- [ ] There are tests, and they pass today
- [ ] One command runs all the checks
- [ ] Secrets are outside the repository
- [ ] I know which provider receives the code, and I am allowed to send it

**If one is missing, start there.** It will help you even without agents.

## 📥 Before giving a task to an agent

- [ ] The result can be checked with yes or no
- [ ] The scope and the limits are written
- [ ] It has the minimum permissions
- [ ] It works in a separate branch or environment
- [ ] There is a limit of attempts, time, and cost

## 🔀 Before merging

- [ ] `check` passes in a clean environment, not only on the agent's machine
- [ ] I read the changes in the **tests** first
- [ ] I can explain what the change does and why
- [ ] There is nothing out of scope
- [ ] I used the feature, not only the tests
- [ ] I know how to undo it

## 🎚️ Before increasing autonomy

- [ ] 10 tasks of this type accepted without important corrections
- [ ] The errors that appeared are now detected automatically
- [ ] The environment is isolated from production and secrets
- [ ] Somebody reviews a sample, even if not everything

## 🗓️ Every month

- [ ] Delete rules, skills, and MCP servers that nobody uses
- [ ] Review errors that came back
- [ ] Check the cost per accepted task
- [ ] Look for duplicated code and different patterns for the same thing
- [ ] Choose a merged change at random: can somebody explain it?

## 🛑 Stop the factory if

- 🔴 A secret or client data left the approved environment
- 🔴 Tests were changed to hide an error
- 🔴 You are approving without reading
- 🔴 Failures in production go up two weeks in a row

⬅️ Back: [Software factory module](../README.md)
