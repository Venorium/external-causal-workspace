# Changelog

## 0.2.1 - 2026-05-15

### Added

- Added the `Final Workspace Integrity Gate` to prevent incomplete closure of `.agent/current/` runs.
- Added explicit finalization semantics requiring `owner.md` to end as `completed`, `partial`, `blocked`, or `abandoned`, never `active`.
- Added clearer release positioning around inspectability, falsification, evidence anchoring, and decision-grade traceability.

### Changed

- Updated `SKILL.md` metadata version to `0.2.1`.
- Clarified the default execution loop: draft `decision.md`, act only within validated scope, finalize `decision.md`, then close `owner.md` before the final response.
- Refocused `README.md` on the skill itself: task-local causal workspace, structured claims, verification evidence, and stabilized decisions.
- Updated README package structure to include `MANIFEST.json`.

### Fixed

- Fixed the observed failure mode where `owner.md` could remain with `status: active` after the agent produced a final answer.
- Removed out-of-scope references from public-facing README content so the package remains focused on External Causal Workspace only.

## 0.2.0 - 2026-05-14

### Added

- Public packaging files: `README.md`, `LICENSE`, `SECURITY.md`, `CHANGELOG.md`, `metadata.json`, `.gitignore`.
- Example prompts and expected outputs.
- Evaluation dataset scaffold under `evals/evals.json`.
- Extended skill metadata in `SKILL.md`.

### Changed

- Renamed protocol folder from `agent/` to `references/` for clearer Agent Skills-style packaging.
- Updated `SKILL.md` references to point to `references/`.
- Reworded the skill description to start with `Use when` for better implicit activation.

### Preserved

- Existing protocol file contents were preserved unchanged during the `agent/` to `references/` rename.

## 0.1.0

### Added

- Initial External Causal Workspace skill.
- Disk-backed `.agent/current/` workspace.
- Required files: `owner.md`, `task.md`, `world.md`, `hypotheses.md`, `claims.md`, `verification.md`, `decision.md`.
- Protocols for world modeling, structural reasoning, tool verification, state and memory, claims ledger, and final response contract.
