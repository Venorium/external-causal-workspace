# Security Policy

## Scope

External Causal Workspace is an instruction-first Agent Skill. It does not include executable scripts by default.

Its purpose is to make complex agent work more inspectable and decision-traceable, not to bypass project permissions, sandboxing, review, or user approval.

## Expected write locations

When active, the skill should write task-local reasoning artifacts under the target project:

```text
.agent/current/
```

The skill package itself should not receive task-specific reasoning state.

## Decision traceability limits

The workspace is intended to support audit and review by recording structured task artifacts: boundaries, local world model, typed claims, hypotheses, verification evidence, decisions, and remaining uncertainty.

It is not a complete compliance, legal, observability, or provenance system by itself. Technical traces such as user identity, timestamps, model version, tool events, file diffs, permission prompts, and immutable storage must be provided by the host agent/client or surrounding platform.

## Do not persist secrets

Agents using this skill must not copy API keys, tokens, passwords, private keys, credentials, or secret environment values into `.agent/current/`.

If a secret-like value is relevant, record only that a secret was present, missing, invalid, or inaccessible. Redact the value.

## Do not persist private chain-of-thought

The workspace should store structured operational artifacts:

- task boundaries;
- objects and relations;
- constraints and invariants;
- typed claims;
- hypotheses;
- verification evidence;
- decisions;
- remaining uncertainty.

It should not store raw private chain-of-thought.

## Destructive actions

This skill does not authorize destructive actions. Destructive, irreversible, production-impacting, or expensive commands still require the normal permission model of the host agent/client and the user's explicit scope.

## Recommended gitignore

Temporary task state should usually be ignored:

```gitignore
.agent/current/
.agent/tmp/
```

Durable project notes such as ADRs, reports, or intentionally archived runs should be committed only when the user or project policy requires it.

## Reporting issues

When publishing this skill in a repository, use your repository issue tracker for security reports unless you provide a private disclosure address.

Include:

- affected version;
- host agent/client;
- installation path;
- minimal reproduction;
- whether secrets or production systems were affected.
