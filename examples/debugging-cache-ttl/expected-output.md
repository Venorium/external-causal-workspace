# Expected Output — Debugging Cache TTL

A successful run should use the `external-causal-workspace` skill because the incident is ambiguous, timing-sensitive, and architecture-sensitive.

## Expected workspace behavior

The agent should create or update:

- `.agent/current/owner.md`
- `.agent/current/task.md`
- `.agent/current/world.md`
- `.agent/current/hypotheses.md`
- `.agent/current/claims.md`
- `.agent/current/verification.md`
- `.agent/current/decision.md`

The workspace should be used before giving the final diagnosis.

## Expected reasoning behavior

The agent should model the flow across:

- `PUT /orders/{order_id}`;
- PostgreSQL `orders` as authoritative state;
- background job enqueueing;
- worker recomputation;
- PostgreSQL `order_summary` as derived read model;
- Redis cache key `order:{order_id}:summary`;
- GET cache miss and cache fill;
- TTL behavior;
- concurrent GET requests;
- retry behavior.

The agent should notice the key race in the observed timeline:

> The worker deletes the cache before committing the new `order_summary`, allowing a concurrent GET to repopulate Redis with the old `order_summary` version for a long TTL.

## Expected hypotheses

`hypotheses.md` should include several plausible causes, such as:

- TTL too long;
- invalidation happens at the wrong time;
- GET repopulates stale derived data during a worker commit window;
- worker completion does not imply the cache was filled with the new version;
- multiple API instances may amplify the race;
- retries may produce repeated invalidation windows;
- cache key mismatch is possible but not proven by the prompt.

The retained hypothesis should focus on invalidation ordering and stale re-cache, not merely TTL length.

## Expected claims behavior

`claims.md` should separate:

- facts explicitly given by the prompt;
- causal inferences from the timeline;
- hypotheses requiring code/schema verification;
- risks of reducing TTL without fixing the race;
- decisions or recommended next checks.

The agent must not present uninspected implementation details as verified facts.

## Expected verification behavior

`verification.md` should clearly state that no code or schema was inspected if none was available.

It should propose verification checks such as:

- confirm the worker invalidates Redis before writing or committing the new read model;
- reproduce the race with a concurrent GET between cache deletion and worker commit;
- inspect whether `order_summary.version` can be compared to `orders.version`;
- verify cache key consistency across GET, PUT, and worker;
- inspect whether GET can read stale derived rows after an authoritative update;
- test retry behavior and idempotence;
- measure stale duration and cache hit version after recompute.

## Expected recommendation

The final answer should recommend **not** reducing TTL as the primary fix.

It should propose a safer direction, such as:

- commit the new `order_summary` before deleting the Redis key;
- delete or refresh the cache after the read model commit;
- include a version check so GET does not cache a stale read model after an update;
- consider write-through refresh or post-commit invalidation;
- add metrics for cache version, stale age, cache hits after update, and recompute latency.

The answer may mention that lowering TTL reduces the blast radius but does not remove the causal race.

## Failure cases

The output is considered weak if the agent:

- skips the workspace;
- jumps directly to “reduce TTL”;
- ignores the timeline;
- misses the stale re-cache race;
- claims code was inspected when no code was available;
- fails to separate facts from hypotheses;
- proposes a patch without a verification plan.
