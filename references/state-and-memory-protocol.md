# State and Memory Protocol

## Objective

The agent may need temporary working state to reason across a complex task.

This state must be explicit, controlled, and disposable unless the user asks to preserve it.

## Types of State

### Ephemeral State

Used only during the current task.

Examples:

- scratch notes;
- temporary scripts;
- hypothesis tables;
- inspection logs;
- local diagrams.

### Project State

Useful beyond the current task.

Examples:

- Architecture Decision Records;
- durable documentation;
- test files;
- migration notes;
- operational runbooks.

### User Preference State

Do not persist user preferences unless the user explicitly asks for it.

## Recommended Folders

When this skill is active for a complex task, use the project-local current workspace:

```text
.agent/
  current/
    owner.md
    task.md
    world.md
    hypotheses.md
    claims.md
    verification.md
    decision.md
```

`.agent/current/` is task-local and disposable. It should be reset at the beginning of each new skill run unless the user explicitly asks to archive it.

When additional temporary or durable scratch space is useful, use:

```text
.agent/
  notes/
  tmp/
  reports/
  archive/
```

Do not create optional folders without a reason.

## State File Examples

```text
.agent/notes/local-model.md
.agent/notes/hypotheses.md
.agent/reports/verification-summary.md
.agent/tmp/reproduce-bug.py
```

## Rules

- Keep scratch state separate from production code.
- Do not pollute the repository root.
- Do not commit private reasoning artifacts unless asked.
- Convert only valuable conclusions into durable documentation.
- Remove or clearly mark temporary files when they are no longer useful.

## Persistence Decision

Before preserving any reasoning artifact, ask:

1. Will this help future maintainers?
2. Is it factual rather than speculative?
3. Is it still valid after the task?
4. Does it belong in project documentation rather than scratch space?

If not, keep it ephemeral.
