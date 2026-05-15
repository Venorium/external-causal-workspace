# Prompt

Analyze the following stale-response incident in a FastAPI + Redis cache + background worker flow. Do not patch yet.

Use `external-causal-workspace` because the task is ambiguous, architecture-sensitive, and depends on causal verification.

Do not ask for clarification unless the incident is impossible to analyze. If no project files are available, analyze only the scenario below and clearly state that verification is prompt-based.

## System context

The service exposes these endpoints:

- `GET /orders/{order_id}/summary`
- `PUT /orders/{order_id}`

The authoritative order state is stored in PostgreSQL table `orders`.

A derived read model is stored in PostgreSQL table `order_summary`.

The GET endpoint does this:

1. read Redis key `order:{order_id}:summary`;
2. if present, return the cached JSON;
3. if absent, read `order_summary` from PostgreSQL;
4. cache the JSON in Redis with TTL `3600s`;
5. return the JSON.

The PUT endpoint does this:

1. update `orders` inside a PostgreSQL transaction;
2. commit;
3. enqueue a background job `recompute_order_summary(order_id)`.

The background worker does this:

1. load the latest `orders` row;
2. recompute the derived `order_summary`;
3. delete Redis key `order:{order_id}:summary`;
4. write the new `order_summary` row;
5. commit the transaction.

## Incident

After some updates, users see stale order summaries for 20 to 60 minutes, even though logs show that the background job completed successfully.

The team suspects a TTL issue and wants to reduce the Redis TTL from `3600s` to `60s`.

## Observed timeline from logs

```text
12:00:00.000 PUT /orders/42 starts
12:00:00.110 orders row updated: version 17 -> 18
12:00:00.130 PUT transaction committed
12:00:00.145 job recompute_order_summary(42) enqueued
12:00:00.300 worker starts recompute_order_summary(42)
12:00:00.360 worker reads orders version 18
12:00:00.410 worker deletes Redis key order:42:summary
12:00:00.420 GET /orders/42/summary cache MISS
12:00:00.425 GET reads order_summary version 17
12:00:00.430 GET writes Redis key order:42:summary with TTL 3600s and version 17
12:00:00.520 worker writes order_summary version 18
12:00:00.540 worker commits successfully
12:05:00.000 GET /orders/42/summary cache HIT version 17 TTL remaining 3300s
```

## Known constraints

- The product cannot tolerate stale summaries for more than 30 seconds after an update.
- The team prefers not to remove caching entirely.
- The worker may retry jobs after failure.
- Multiple API instances may serve GET requests concurrently.
- No code or schema is attached to this prompt.

Analyze likely root causes, competing hypotheses, risks of the proposed TTL reduction, and the safest verification plan before patching.
