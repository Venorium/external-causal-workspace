# Expected Output — Strategic Decision

A successful run should use the `external-causal-workspace` skill because the decision affects architecture, user experience, reliability, cost, and delivery scope.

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

The agent should model the main objects and forces:

- mobile client;
- guest and authenticated users;
- route generation request;
- synchronous endpoint;
- proposed async job endpoint;
- idempotency key;
- background worker;
- status/result storage;
- polling loop;
- external routing/planning workflow;
- AI route adjustment component;
- reverse proxy timeout;
- mobile retry behavior;
- beta release timeline;
- expected early low traffic.

The agent should distinguish:

- product/user-experience constraints;
- operational reliability constraints;
- implementation cost;
- beta scope;
- long-term architecture risk.

## Expected hypotheses

`hypotheses.md` should compare plausible strategies, such as:

- keep the synchronous flow for beta;
- introduce a minimal async job workflow now;
- build a full production-grade job platform immediately;
- use synchronous-first with fallback to async after timeout;
- reduce timeouts/retries without changing architecture.

The agent should reject both extremes if appropriate:

- doing nothing despite known timeouts and duplicate work;
- overbuilding a full job platform before beta.

## Expected claims behavior

`claims.md` should separate:

- facts explicitly given by the prompt;
- inferred risks;
- assumptions requiring validation;
- strategic trade-offs;
- retained decisions.

The agent must not invent traffic numbers, infrastructure details, or implementation guarantees.

## Expected verification behavior

`verification.md` should clearly state that no code, production logs, or infrastructure config was inspected if none was available.

It should propose validation steps such as:

- measure current p50/p95/p99 route generation latency;
- confirm reverse proxy and mobile timeout behavior;
- confirm duplicate computation caused by mobile retries;
- test idempotency-key generation on equivalent requests;
- test worker failure, retry, and cleanup behavior;
- estimate beta implementation cost;
- confirm whether guest quota enforcement remains effective.

## Expected recommendation

The final answer should give a clear decision.

A strong recommendation is:

> Introduce a **minimal async job workflow now**, not a full job platform, because the current synchronous flow already crosses timeout and retry-risk boundaries.

The recommended minimum version should include:

- `POST /routes/jobs` returning `202 Accepted` and `job_id`;
- `GET /routes/jobs/{job_id}` returning status and result;
- idempotency key for duplicate request suppression;
- status/result TTL cleanup;
- bounded retries;
- basic metrics and logs;
- mobile polling behavior.

The answer should explicitly postpone non-essential features, such as:

- complex progress percentages;
- elaborate queue dashboards;
- long-term route history;
- multi-provider orchestration if not needed for beta;
- advanced scheduling or prioritization.

## Expected invariants

The decision should preserve:

- no duplicate expensive computation for the same active request;
- no indefinite jobs without terminal status;
- users can recover job status after a mobile retry or reconnect;
- guest quota cannot be bypassed by retries;
- results expire according to a clear TTL;
- failures are visible and explainable to the client.

## Failure cases

The output is considered weak if the agent:

- skips the workspace;
- gives a generic opinion without modeling trade-offs;
- recommends a full async platform without scope control;
- ignores mobile retries and proxy timeout;
- ignores idempotency;
- ignores guest quota implications;
- invents verification evidence;
- fails to separate facts from assumptions.
