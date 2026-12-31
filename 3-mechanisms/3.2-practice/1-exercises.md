# 1 — 🧪 Exercises

Use a test project. None of these exercises needs real data.

## 1. 🔄 See the loop

📖 [Agent loop](../3.1-theory/1-agent-loop.md)

Ask: *"Find where the application starts and explain it in 3 lines."* Write down each step: what it thought,
which tool it used, what it found.

✅ **Pass:** you can mark *think / act / observe* in at least 3 steps, and the reason it stopped.

## 2. 🛑 Give it an exit

Ask for the same small improvement twice:

- A: *"Improve this function."*
- B: *"Reduce this function to under 30 lines without changing its behavior. The tests must pass. Do not edit the
  tests. Maximum 3 attempts."*

✅ **Pass:** you can explain the differences in steps, changes, and result.

## 3. 🔌 Connect one MCP server

📖 [MCP](../3.1-theory/3-mcp.md)

1. Measure the context of an empty session.
2. Add **one** trusted server and restart.
3. Measure again, and ask for something that needs it.
4. Disable it.

✅ **Pass:** you know how many tokens it uses and whether a normal command could do the same.

## 4. 📚 Create a skill

📖 [Skills](../3.1-theory/7-more-mechanisms.md)

1. Choose something that you have explained at least 3 times.
2. Create `.agents/skills/<name>/SKILL.md`. OpenCode reads this folder; for Claude Code use `.claude/skills/`.
3. Test 3 requests that should activate it and 3 that should not.

✅ **Pass:** 6 of 6. If not, improve the `description` first.

## 5. 🔎 RAG without programming

📖 [RAG](../3.1-theory/4-rag-embeddings.md)

Put 5 documents in a folder and ask 5 questions; **one must have no answer** in the documents. Require the file
name and an exact quote.

✅ **Pass:** the 4 quotes exist, and for the fifth it says that it is not there.

## 6. ⚡ Calculate the saving

📖 [Caching](../3.1-theory/6-caching-tokens.md)

With a 15,000-token prefix used 6 times, how much do you save with the 5-minute cache?

<details>
<summary>Answer</summary>

- Without: 15,000 × 6 = 90,000
- With: 15,000 × 1.25 + 15,000 × 0.1 × 5 = 18,750 + 7,500 = 26,250
- Saving: about 71%

</details>

➡️ Next: [Eval template](2-eval-template.md)
