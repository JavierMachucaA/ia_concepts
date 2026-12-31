# 1 — 🧪 Minimal Factory

> A proposed design for **one person and one repository**. It has not been tested on a real project yet. It works with
> any harness.

## 🎯 What you will have

One type of task that goes from a spec to a reviewed pull request, with automatic checks and a person at the end.

```mermaid
flowchart LR
    A["👤 Spec"] --> B["🤖 Plan"] --> C["👤 Approve"] --> D["🤖 Code<br/>in a worktree"] --> E["⚙️ check"]
    E -->|"Fails, max. 2"| D
    E -->|Passes| F["🤖 Review"] --> G["👤 Merge"] --> H["📝 Registry"]
```

## 📁 Structure

```text
AGENTS.md            short: a map with links
docs/
├── specs/           one file per feature
├── decisions/       why we chose something
└── bugs/            INDEX.md + one file per bug
scripts/
└── check            one command: format, types, lint, tests
```

## 🪜 Steps

Do **one per week**. Each one is useful even if you stop there.

### 1. One command that says yes or no

Create `check`: format, types, lint, tests, and secret scanning. It must finish with an error if something fails, and
show **only** the important lines.

> ✅ **Done when:** you break something on purpose, and `check` detects it.

### 2. Choose one type of task

Small, frequent, and easy to verify: for example, bugs that can be reproduced with a test.

> ✅ **Done when:** you can write its acceptance criterion in one sentence.

### 3. Spec and plan with approval

Use the [templates](2-templates.md). The agent proposes the plan and **stops**.

> ✅ **Done when:** you corrected at least one plan before there was code.

### 4. Isolate

A branch and a worktree for each task, without production credentials. For more autonomy, use a container.

```bash
git worktree add ../project-task-12 -b task-12
```

> ✅ **Done when:** you can delete the folder without losing anything important.

### 5. Loop with a limit

The agent runs `check`, corrects, and tries again: **2 attempts maximum**. After that, it explains the problem and stops.

> ✅ **Done when:** a task without a solution stops by itself.

### 6. Review with another context

A new session, preferably with another model, receives **only the spec and the diff**. Then you review.

> ✅ **Done when:** the reviewer finds a defect that you introduced on purpose.

### 7. Learn

Each error that passed the checks creates an entry in the [bug registry](../../2-harness/2.2-practice/8-bug-registry.md) and,
if possible, a new check.

> ✅ **Done when:** an old error is detected automatically.

## 📊 Measure from the first day

| Metric | Why |
|---|---|
| Accepted without corrections (%) | Quality of the spec and the agent |
| Minutes of **your** time per task | The real saving |
| Errors found after merging | Quality of the checks |
| Cost per accepted task | Whether it is worth it |

Compare with 5 similar tasks done in your usual way. **If after 10 tasks there is no improvement, simplify.**

➡️ Next: [Templates](2-templates.md)
