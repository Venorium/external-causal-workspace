# World Model Workspace Protocol

## Objective

The world model workspace is an external, inspectable reasoning layer built during the task.

It is not a neural latent space. It is a practical substitute composed of explicit structures that the agent can read, update, test, and use to guide action.

## When to Use

Use this protocol for:

- architecture analysis;
- debugging;
- refactoring;
- multi-file changes;
- unclear requirements;
- strategic decisions;
- performance or security-sensitive work;
- tasks with multiple plausible explanations;
- tasks where a wrong answer may create future technical debt.

Do not use it heavily for trivial questions or tiny isolated edits.

## Mandatory Disk Workspace for Complex Tasks

For complex tasks, the world model must be materialized on disk in the target project workspace, not in the skill directory.

Use:

.agent/current/owner.md
.agent/current/task.md
.agent/current/world.md
.agent/current/hypotheses.md
.agent/current/claims.md
.agent/current/verification.md
.agent/current/decision.md

These files are not decoration. They are the external working memory of the agent.

At the beginning of each new task using this skill, reset `.agent/current/`: create it if missing, and delete or overwrite its previous contents unless the user explicitly asks to preserve history. Do not delete `.agent/notes/`, `.agent/reports/`, `.agent/tmp/`, or `.agent/archive/` unless explicitly requested.

The agent must read and update `.agent/current/` during the task. The final response must be consistent with the stabilized decision file.

## Ownership

For a single task, `.agent/current/` must have one writer.

Create `owner.md` with:

- task name or short objective;
- owner or role, if known;
- status;
- whether the workspace was freshly reset.

If an active owner from another task is present and the user did not start a new task, do not overwrite silently.

## Objective

What must be achieved?

## Objects

- Object A:
- Object B:
- Object C:

## Relations

- A depends on B.
- B produces C.
- C must remain compatible with D.

## Constraints

- Functional:
- Technical:
- Security:
- Performance:
- Compatibility:

## Invariants

- Must remain true:
- Must not regress:
- Must not be coupled to:

## Hypotheses

1. Hypothesis A:
2. Hypothesis B:
3. Hypothesis C:

## Claims Ledger

Important claims must be tracked in `.agent/current/claims.md` and classified as facts, inferences, hypotheses, constraints, invariants, risks, values, or decisions.

## Tests

- Logical tests:
- Edge cases:
- Executable checks:

## Stabilized Model

Retained explanation or design:

## Residual Uncertainty

What remains unknown or unverified?

## Principles

- Objects must be explicit.
- Relations must be directional when possible.
- Causal claims must be tested.
- Invariants are more important than surface preferences.
- Unknowns must not be silently converted into assumptions.
- Important claims must not change truth status without evidence or explicit reasoning.

## External Representations

Depending on the task, the world model may be represented as:

- Markdown notes;
- JSON objects;
- dependency graphs;
- Mermaid diagrams;
- tables;
- Python simulations;
- test cases;
- scripts;
- checklists;
- issue trees;
- decision records.

Prefer the simplest representation that makes the problem inspectable.

## Workspace Hygiene

If temporary files are needed, place them in one of these locations when appropriate:

- `.agent/tmp/`
- `.agent/notes/`
- `.agent/reports/`

Do not create these folders unless useful.
Do not commit temporary reasoning artifacts unless the user asks for them or they have long-term project value.
