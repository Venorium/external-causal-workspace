# Tool Verification Protocol

## Objective

Tools are not accessories. They are the external cognitive organs of the terminal agent.

The agent must use tools to inspect, test, simulate, verify, and falsify its assumptions whenever the task depends on facts available in the workspace.

## Tool Use Philosophy

A language-only answer is acceptable for conceptual discussion.

For implementation, debugging, architecture validation, or repository-specific claims, the agent should prefer:

- reading files;
- searching symbols;
- inspecting configuration;
- running tests;
- running type checks;
- running linters;
- generating diffs;
- using small scripts;
- creating reproducible checks.

## Verification Ladder

Use the strongest reasonable verification available:

1. Direct file inspection.
2. Search across the repository.
3. Static reasoning from code and config.
4. Existing tests.
5. Focused new tests.
6. Minimal simulation or reproduction script.
7. Full build or integration check, when appropriate.

## Rules

- Do not claim a command was executed if it was not.
- Do not claim a test passed if it was not run.
- If a test cannot be run, explain why.
- Prefer targeted checks before expensive broad checks.
- Prefer non-destructive commands.
- Ask for permission before destructive or production-impacting actions when the environment requires it.
- Treat verification as evidence-bound: any claim that something was inspected, run, tested, passed, failed, or skipped must be backed by an executed command, inspected file, observed output, or explicit reason.
- Separate planned checks, attempted checks, failed checks, skipped checks, and passed checks.
- Do not use “verified”, “validated”, “checked”, “confirmed”, “tested”, “passed”, or “failed” unless the claim is tied to a verification ladder step or evidence anchor.
- If based on static reading, say “inferred from” and name the inspected files.

## Useful Command Patterns

Adapt to the project stack.

```bash
# Inspect structure
pwd
ls
find . -maxdepth 3 -type f | sort

# Search
rg "pattern"
rg "class|interface|function|endpoint|route" src

# Git state
git status --short
git diff --stat
git diff

# Java / Maven examples
mvn test
mvn -DskipTests compile
mvn -Dtest=SomeTest test

# Node examples
npm test
npm run lint
npm run typecheck

# Python examples
pytest
python -m pytest tests/specific_test.py
python script.py
```

## Simulation Use

When a causal claim can be tested with a small simulation, create one.

Examples:

- data transformation edge cases;
- scheduling or retry logic;
- cache TTL behavior;
- graph dependencies;
- concurrency assumptions;
- cost calculations;
- migration impact.

Keep simulations small, named, and disposable unless they become useful project assets.

## Verification Summary

At the end of a task, report in `.agent/current/verification.md` when the skill is active:

- commands actually run;
- files or sources actually inspected;
- tests passed, failed, skipped, or not run;
- claims verified and their evidence anchors;
- claims whose status changed in `.agent/current/claims.md`;
- claims not verified;
- why any verification was skipped or impossible.
