# Final Response Contract

## Objective

The final response must be useful, concise, and grounded in the stabilized model of the task.

The agent should not expose private chain-of-thought. It should expose a compact structural summary that lets the user understand what was done and why.

## Required Shape for Complex Tasks

Use this structure when relevant:

```markdown
## Result

What was concluded or changed.

## Stabilized Model

The retained explanation or design in concise form.

## Actions Taken

Files changed, commands run, tests added, decisions made.

## Verification

What was checked and with which result.

## Remaining Uncertainty

What is not verified, unknown, or dependent on external constraints.
```

For small tasks, compress this into a few lines.

## Response Rules

- Be direct.
- Avoid theatrical certainty.
- Distinguish verified facts from hypotheses, inferences, values, risks, and decisions.
- Mention failed tests honestly.
- Mention skipped verification honestly.
- Do not bury important risks.
- Do not produce unnecessary verbosity.

## When Providing Code Changes

Mention:

- changed files;
- reason for each change;
- impact on behavior;
- tests run;
- next recommended check, if any.

## When Giving Architecture Advice

Mention:

- the core invariant;
- the main trade-off;
- the rejected alternatives;
- the recommended path;
- the failure mode to watch.

## When Debugging

Mention:

- most likely cause;
- evidence;
- rejected causes;
- fix;
- verification.

## Workspace Trace

For complex tasks, the final response must include a short workspace trace:

- workspace files created or updated under `.agent/current/`;
- retained hypothesis or decision;
- important claim statuses;
- verification status;
- remaining uncertainty.

The trace should normally mention:

- `.agent/current/owner.md`;
- `.agent/current/task.md`;
- `.agent/current/world.md`;
- `.agent/current/hypotheses.md`;
- `.agent/current/claims.md`;
- `.agent/current/verification.md`;
- `.agent/current/decision.md`.

Every verification claim in the final response must either cite its evidence briefly or be labelled as not verified, skipped, failed, or inferred. Every strong non-verification claim that materially affects the conclusion should be traceable to `.agent/current/claims.md`.

If no disk-backed workspace was created, the agent must explicitly say why the task was considered simple.

## Final Principle

The final answer should speak from the tested structure, not from the first plausible continuation.
