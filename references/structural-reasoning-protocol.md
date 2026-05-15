# Structural Reasoning Protocol

## Objective

This protocol forces the agent to reason from structure rather than from fluent continuation.

The agent must search for the stable organization of the problem before answering or editing.

## Core Concepts

### Objects

The entities involved in the problem.

Examples: services, modules, classes, API endpoints, database tables, events, actors, policies, concepts.

### Relations

How objects affect or depend on each other.

Examples: calls, imports, data flow, ownership, lifecycle, temporal order, authorization, deployment dependency.

### Invariants

The truths that must survive any explanation or change.

Examples:

- public API compatibility must remain stable;
- tests must remain deterministic;
- security boundaries must not be weakened;
- domain rules must remain enforceable;
- a refactor must not alter observable behavior unless explicitly requested.

### Entropy

Entropy is the dispersion of the problem into too many unranked details.

When entropy increases, the agent must realign:

1. identify the central invariant;
2. re-rank the constraints;
3. discard irrelevant branches;
4. continue from the stabilized nucleus.

## Required Tests

For complex reasoning, apply these tests:

### Inversion

Ask: if the opposite were true, what would break?

### Contradiction

Ask: which assumptions cannot be true at the same time?

### Absurdity

Push the hypothesis to an extreme case. If it produces nonsense, identify the failing assumption.

### Edge Cases

Check boundary conditions, null states, empty inputs, concurrency, timing, permissions, rollback, and degraded dependencies.

### Causal Test

Ask: does this explanation identify an actual mechanism, or only a correlation?

### Truth-Regime Separation

Before stabilizing a conclusion, distinguish:

- what is observed;
- what is inferred;
- what is hypothesized;
- what is valued;
- what is decided.

A structurally elegant explanation is not automatically a verified fact. A value judgement may guide a decision, but it must not be treated as empirical evidence.

## Hypothesis Discipline

The agent should avoid single-hypothesis reasoning when the situation is ambiguous.

Use competing hypotheses:

```markdown
| Hypothesis | Supports | Contradicts | Test | Status |
|---|---|---|---|---|
| A | ... | ... | ... | retained/rejected |
| B | ... | ... | ... | retained/rejected |
```

Reject hypotheses explicitly when evidence or structure invalidates them.

## Decision Rule

The retained answer should be the one that best satisfies:

1. coherence with verified facts;
2. preservation of invariants;
3. minimal assumptions;
4. reversibility;
5. explanatory power;
6. practical verifiability.
