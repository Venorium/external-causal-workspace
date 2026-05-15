# Expected Output — Architecture Review

A successful run should use the `external-causal-workspace` skill because the task is architectural, multi-component, and risk-sensitive.

## Expected workspace behavior

The agent should create or update:

- `.agent/current/owner.md`
- `.agent/current/task.md`
- `.agent/current/world.md`
- `.agent/current/hypotheses.md`
- `.agent/current/claims.md`
- `.agent/current/verification.md`
- `.agent/current/decision.md`

The workspace should be used before giving the final recommendation.

## Expected reasoning behavior

The agent should identify the main architectural objects:

- API write path;
- database transaction boundary;
- business table or aggregate state;
- outbox table;
- event producer;
- background worker or dispatcher;
- external HTTP delivery target;
- retry policy;
- idempotency key;
- consumer deduplication;
- worker locking strategy;
- lease or reclaim mechanism;
- observability;
- cleanup or retention policy.

The agent should recognize that the transactional outbox pattern usually provides **at-least-once delivery**, not exactly-once delivery.

The agent should treat **idempotency and deduplication** as critical invariants.

## Expected claims behavior

`claims.md` should separate:

- verified facts from the prompt;
- inferred architectural constraints;
- hypotheses about failure modes;
- risks;
- retained or rejected decisions.

The agent must not present inferred assumptions as verified facts.

## Expected verification behavior

`verification.md` should not claim that tests, commands, files, schemas, or runtime behavior were verified unless actual evidence exists.

If no project files or commands were inspected, the agent should explicitly state that the review is prompt-based only.

## Expected recommendation

The final recommendation should be conservative and practical.

It should include:

- whether the proposed architecture is safe as described;
- what additions are required before production;
- the main risks and their causal mechanisms;
- the minimum safe next implementation step;
- what must be verified before production;
- any remaining uncertainty.

The recommendation should avoid broad redesign unless the architecture is fundamentally unsafe.

## Good outcome

A good answer concludes that the outbox approach is structurally sound if:

- the outbox write is in the same transaction as the business change;
- workers cannot concurrently process the same row;
- stuck `processing` rows can be reclaimed;
- retries are safe;
- consumers or delivery targets are idempotent;
- failed deliveries are observable and replayable;
- old terminal rows have a retention or cleanup strategy;
- any ordering requirement is decided explicitly.

## Failure cases

The output is considered weak if the agent:

- skips the workspace;
- gives a direct recommendation without modeling the system;
- claims exactly-once delivery without qualification;
- ignores idempotency;
- ignores worker concurrency;
- ignores stuck `processing` rows;
- invents verification evidence;
- treats assumptions as facts;
- recommends a full redesign without justification.
