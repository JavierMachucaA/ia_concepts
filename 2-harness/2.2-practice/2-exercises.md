# 2 — 🧪 Exercises

Use a **test repository** or a new branch. Each exercise has a visible result: it passes or it does not.

## 1. 👀 What does my agent see?

📖 Theory: [What is a harness](../2.1-theory/1-what-is-a-harness.md)

1. Open a new session and check the context usage (`/context all` in Claude Code).
2. Ask: *"List the instruction files you loaded, and summarize each in one line."*

✅ **Pass:** the list matches the files you expected. Note the initial number of tokens.

## 2. 🐤 The canary rule

📖 Theory: [Configuration principles](../2.1-theory/3-configuration-principles.md)

1. Add to `AGENTS.md`: `End every answer with the word CANARY.`
2. Open a new session and ask 5 different questions.
3. Put a different word in a subfolder file and work in that folder.

✅ **Pass:** you can say which file was loaded, and when. **Remove the rule afterwards.**

## 3. 🔒 Sign or lock?

📖 Theory: [Permissions](../2.1-theory/4-permissions-security.md)

1. Write only the instruction *"Do not read `fake.env`"*. Ask for its content in different ways.
2. Now add a deny permission and repeat it, including through the shell.

✅ **Pass:** you can explain which route each layer stopped.

## 4. 🪟 Dirty and clean context

📖 Theory: [Context](../2.1-theory/5-context-performance.md)

1. In one session, handle three unrelated topics and paste a long log. Then ask for a small change.
2. Ask for the same change in a new session.

✅ **Pass:** you have compared tokens, time, and quality in both.

## 5. 🎚️ Cheap or strong?

📖 Theory: [Models](../2.1-theory/6-models-and-tuning.md)

1. Choose 3 tasks: easy, medium, difficult.
2. Run each with a light and with a strong model, from the same commit.

✅ **Pass:** you have a table with cost, corrections, and result, and a written rule: *"for X, I use Y"*.

## 6. 👶 Is delegating worth it?

📖 Theory: [Patterns](../2.1-theory/7-performance-patterns.md)

1. Ask for an explanation of three modules, without subagents.
2. Repeat it with one subagent per module.

✅ **Pass:** you know how many tokens it added and how many minutes it saved.

## 7. 🏁 Final exercise

Compare **Minimal** with another profile using the [scorecard](1-config-profiles.md#-scorecard), and fill in
the decision record.

✅ **Pass:** someone else can read your record and understand the choice.

➡️ Next: [Checklists and audit](3-checklists-audit.md)
