# Prompt

Decide whether the following backend should keep synchronous route generation or introduce an asynchronous job workflow now.

Use `external-causal-workspace` because this is a strategic architecture decision with scope, reliability, cost, and future technical debt implications.

Do not ask for clarification unless the scenario is impossible to analyze. If no project files are available, analyze only the scenario below and clearly state that verification is prompt-based.

## Product context

A mobile app lets users generate driving routes with constraints such as stops, roundabouts, pedestrian crossings, traffic lights, highways, residential zones, and forbidden turns.

The mobile client sends:

- origin latitude/longitude;
- destination latitude/longitude;
- selected constraints;
- desired count per constraint;
- total desired constraints;
- guest or authenticated user context.

The backend currently exposes:

```text
POST /routes/generate
```

The current synchronous flow is:

1. validate the request;
2. call an external routing/planning workflow;
3. query or enrich map features;
4. ask an AI component to select or adjust route candidates;
5. return the final route to the mobile app.

## Current symptoms

- Typical route generation takes 6 to 12 seconds.
- Some requests take 25 to 45 seconds.
- The reverse proxy has a 30-second timeout.
- The mobile app retries when the request appears frozen.
- Retried requests may trigger duplicate route computations.
- Guest users can call the endpoint with limited quota.
- The team wants a beta release in 6 weeks.
- Traffic is expected to be low at first.

## Proposed async workflow

Replace the synchronous endpoint with:

```text
POST /routes/jobs
GET /routes/jobs/{job_id}
```

`POST /routes/jobs` would:

1. validate the request;
2. compute an idempotency key from user or guest identity + normalized route request;
3. return an existing active job if the same request is already in progress;
4. enqueue a background job;
5. return `202 Accepted` with `job_id`.

The worker would:

1. process the route generation;
2. store status: `queued`, `running`, `succeeded`, `failed`;
3. store the final route result for a limited TTL;
4. expose progress through `GET /routes/jobs/{job_id}`.

The mobile app would poll every few seconds until completion.

## Known trade-offs

Keeping synchronous flow:

- is simpler to implement;
- is easier to debug during early development;
- risks proxy timeouts and duplicate computations;
- gives poor user feedback for slow requests.

Introducing async jobs:

- adds worker, status storage, idempotency, cleanup, and polling;
- reduces timeout risk;
- makes retries safer;
- gives the mobile app a clearer loading state;
- may be more architecture than the beta needs.

Decide which direction is better now, what minimum version should be implemented, what should be postponed, and what invariants must be preserved.
