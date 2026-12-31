# 2 — 📋 Templates

Copy them and **delete what you do not need**. A field that is always empty should not exist.

## 📝 Spec — maximum one page

```markdown
# Spec: <name>
Status: draft | approved | done        Size: S | M | L

## Problem
Who has it, and what happens today.

## Expected result
What will be different, seen by the user.

## Acceptance criteria
- [ ] Given <situation>, when <action>, then <result that can be checked>

## Out of scope
-

## Limits
Security, data, performance, dependencies.

## Open questions
(The agent does not start while there are questions here.)
```

## 🗺️ Plan

```markdown
# Plan: <spec>
- Approach, in 3 lines:
- Files to change:
- Existing code to reuse:
- Tests to add:
- Risks, and how to undo:
- Tasks, in order. Mark with [P] the ones that can run in parallel:
```

## 🤖 Task for an agent

```markdown
Goal: <one result>
Read first: <spec, plan, 2 or 3 files>
You may edit: <list>
Do not: change existing tests, add dependencies, push, or go out of scope
Finished when: `check` passes and <criterion>
Limit: 2 attempts. Then stop and explain the problem
Return: files, tests, doubts. Maximum 15 lines
```

## 🔍 Reviewer

```markdown
You receive a spec and a diff. You did not write this code.
Look for, in this order:
1. Criteria of the spec that are not met
2. Errors, with a specific case that fails
3. Security: secrets, permissions, input without validation
4. Changes out of scope
5. Tests that were removed, weakened, or that would pass even if the code were wrong

For each finding: file:line, severity, evidence, and proposal.
Do not comment on style. If there are no problems, say so. Do not invent findings.
```

## 🧭 Decision

```markdown
# <number>: <decision>
Date:            Status: active | replaced by <n>
- Context:
- Options considered:
- Decision, and why:
- Consequences:
- Review if:
```

## 📄 Block for `AGENTS.md`

```markdown
## Factory
- Specs: `docs/specs/` · Decisions: `docs/decisions/` · Bugs: `docs/bugs/INDEX.md`
- Do not write code without an approved spec, except for bugs with a test that fails.
- Always finish with `scripts/check`. "It should work" is not a result.
- If the spec and the code contradict each other, stop and ask.
```

➡️ Next: [Checklists](3-checklists.md)
