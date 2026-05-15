# Prompt

Review the following proposed transactional outbox + worker architecture before implementation.

Use `external-causal-workspace` because the decision is architectural, multi-component, and may create future technical debt.

Do not ask for clarification unless the proposal is impossible to analyze. If no project files are available, analyze only the proposal below and clearly state that verification is prompt-based.

## Proposed architecture

When a user action changes business data, the API writes both the business change and an outbox row in the same PostgreSQL transaction.

The outbox row contains:

- `id`;
- `event_type`;
- `aggregate_id`;
- JSON `payload`;
- `created_at`;
- `status`: `pending`, `processing`, `sent`, or `failed`;
- `retry_count`;
- `last_error`.

A background worker polls pending rows every few seconds.

For each pending row, the worker:

1. marks the row as `processing`;
2. sends the event to an external HTTP endpoint;
3. marks the row as `sent` if delivery succeeds;
4. increments `retry_count` and marks it `failed` after repeated failures.

The system does not currently define:

- idempotency keys;
- consumer deduplication;
- a locking strategy for multiple workers;
- a lease or reclaim mechanism for stuck `processing` rows;
- cleanup or retention policy;
- observability beyond basic logs;
- whether per-aggregate ordering is required.

The team wants to know whether this architecture is safe enough to implement, what invariants must be preserved, what risks exist, and what should be verified before production.
