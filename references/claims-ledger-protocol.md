# Claims Ledger Protocol

## Objective

The claims ledger prevents the agent from mixing facts, hypotheses, inferences, values, risks, and decisions.

It gives every important assertion a type, source, status, and impact so the final answer can speak from stabilized claims rather than from fluent continuation.

## Mandatory File

When the external causal workspace is active for a complex task, create and maintain:

```text
.agent/current/claims.md
```

This file belongs to the target project workspace. It is generated during the task. It must not be stored in the skill package.

## Claim Types

Use the smallest accurate type:

- `fact`: directly observed in a file, command output, tool result, user statement, or reliable source.
- `inference`: derived from facts by reasoning, but not directly observed.
- `hypothesis`: plausible explanation or solution path still competing with alternatives.
- `constraint`: rule, boundary, requirement, permission, compatibility limit, or user prohibition.
- `invariant`: condition that must remain true after the answer or intervention.
- `risk`: possible failure mode or negative consequence.
- `value`: normative, ethical, spiritual, strategic, or preference-based judgement.
- `decision`: retained conclusion, recommendation, or chosen path.

## Claim Statuses

Use one of:

- `verified`: supported by a named evidence anchor.
- `inferred`: reasoned from named facts but not directly verified.
- `plausible`: possible but not sufficiently supported.
- `suspended`: relevant but unresolved.
- `rejected`: contradicted by evidence, structure, or stronger reasoning.
- `not-checked`: intentionally or practically not verified.

Do not promote `hypothesis`, `inference`, `value`, or `risk` to `fact` without an evidence anchor.

## Required Format

Use this table unless another representation is clearly better:

```markdown
| ID | Claim | Type | Source / Evidence | Status | Impact | Notes |
|---|---|---|---|---|---|---|
| C-001 | ... | fact / inference / hypothesis / constraint / invariant / risk / value / decision | file, command, user statement, tool result, reasoning | verified / inferred / plausible / suspended / rejected / not-checked | low / medium / high / critical | ... |
```

## Evidence Rules

A `verified` claim must name its evidence anchor. Examples:

- inspected file path;
- command and relevant observed output;
- test command and result;
- tool result;
- explicit user statement;
- cited source, when external research is involved.

A claim based only on reasoning must be marked `inferred`, `plausible`, or `suspended`, not `verified`.

A value claim can be coherent, important, or decisive, but it is not verified in the same way as a file, command, or test result.

## Integration With Other Workspace Files

- `task.md` should introduce user objectives, scope, prohibitions, assumptions, constraints, and success criteria as claims when they materially affect the task.
- `world.md` should cite or mirror the main object, relation, constraint, causality, and invariant claims.
- `hypotheses.md` should map each hypothesis to supporting and contradicting claim IDs when useful.
- `verification.md` should update the statuses of claims affected by commands, file inspection, tests, or skipped checks.
- `decision.md` should rely only on retained claims and should identify which rejected or suspended claims shaped the decision.

## Use Level

Do not create hundreds of microscopic claims. Track only claims that materially affect the conclusion, patch, risk, or final answer.

For small complex tasks, 5 to 15 claims are usually enough. For major architecture or debugging tasks, 15 to 40 claims may be justified.

## Final Response Rule

The final response should distinguish:

- verified facts;
- inferred conclusions;
- unresolved hypotheses;
- value or strategic judgements;
- remaining risks.

If the final answer makes a strong claim that is not present in `claims.md`, either add it before finalizing or weaken the final wording.
