# AGENTS.md — canonical instructions for every agent/harness

> Read this first on every task or resume. Harness-specific adapters must only point here.
> Keep this file short; detail lives in the referenced documents.

## Project

- **ABCDE Expert** — clean-room MQL5 clone of a licensed MT5 automated expert (ICT 30Entry
  ABCDE, reference metadata v4.00, DemoOnly/AccountLocked X64 build). Tier **T3**.
- **Current stage:** EVIDENCE DATASET COMPLETE (Phase 1–3, 548 captures `C001`–`C548`). Do **not**
  write product code or Spec Kit artifacts until the SRS is written and audited.
- Owner decisions (2026-12-24): clone must **not** implement a real-account/DemoOnly lock
  (unlimited behavior; reference lock semantics are an untested non-goal); exact internal source
  formulas are the only owner-accepted OPEN exception. Everything else in the redacted
  `OPEN_GAPS.md` is resolved/bounded.
- Source artifact and exploratory facts: `docs/verification/2026-12-23-feasibility-probe.md`.
- Capture rules and phase coverage: `docs/capture-protocol.md`; progress: `docs/capture-log.md`.
- Release target: `1.0.0` (unreleased).
- Repository is **public** by explicit owner authorization (recorded 2026-12-23).

## Process requirements (owner toolchain)

- **professional-engineering** (v2.x): tier every change T0–T3 in one line; Phase 0 comes after
  the SRS; durable state, traceability, independent verification, separate commit/merge/release
  gates. Never self-certify parity or release.
- **Codebase Memory** is mandatory graph-first discovery for structural code work: confirm the
  project for this repository with `list_projects` (current index name
  `D-SF-Projects-ABCDE-Expert`), verify freshness and `check_index_coverage` for cited paths
  before structural edits.
  If the mandatory index/toolchain is unavailable or unverifiable, **STOP development and report
  the blocker**; rebuilding the index is allowed. MQL5 parser limitation is recorded honestly:
  use source reads as documented fallback for `.mq5/.mqh` where the graph cannot expose them.
- **REA**: use where it can answer artifact/runtime/behavioral questions; record target support
  and limitations. Compiled `.ex5` binaries are opaque bytecode here; no decompiled source exists
  or may be claimed.
- **Ponytail `full`**: smallest complete change, reuse existing mechanisms, no speculative
  abstraction, no new dependency without owner-approved ADR. Minimalism never justifies guessing
  evidence.
- **Spec Kit**: after the SRS, one small feature folder per capability
  (`specs/NNN-name/{spec,plan,tasks}.md`), mechanical traceability, lifecycle
  `specify → clarify → plan → tasks → analyze → implement`, with `constitution`/state first.
- **Multi-harness**: one canonical checkout at this project root for every harness/model. No
  per-harness clones or persistent worktrees. Install skills outside the repo; keep this file
  canonical.

## Evidence and anti-fabrication rules

- Every behavioral claim must cite a capture ID or be marked `OPEN` with the evidence needed.
  A textbook ICT/SMC rule presented as observed behavior is fabrication and fails the task.
- Dataset-complete-first: no SRS finalization handoff until the planned evidence coverage is
  complete or explicitly bounded with owner sign-off.
- **Live/financial safety:** tests run only on the isolated demo/Strategy Tester environment,
  never on a real account. Verify foreground window/process and action effect before continuing;
  no interference with other work on shared infrastructure (other agents/projects, displays,
  users, processes, ports, files). Smallest test sizes, clean up after every test, verify
  before/after position/order/file counts. External account activity stops automation.
- **Capture discipline:** freeze the environment; one variable at a time; before/after plus
  failure-mode captures; manifests with SHA-256 for every artifact; append-only capture IDs.
  Raw evidence stays in the private vault outside Git. Only redacted copies may be shared.
- **Privacy/redaction:** no account numbers, balances (except virtual tester amounts if needed),
  tickets, license data, credentials, private host details or local paths in tracked files,
  shared datasets or reports. Redact raw captures (account/ticket identifiers, comments,
  autotrade/license-adjacent rows) and grep-verify the shared copy before it leaves the isolated
  environment. Never commit `.ex5`/`.ex4` binaries or `.set` presets.
- **Git/GitHub:** `main` is integration; short-lived task branches `T-<feature>-<nn>-<slug>`,
  Conventional Commits with requirement IDs during implementation, private PRs by default,
  green CI, update `specs/state.json` at each merge. No force-push; no direct feature commits to
  `main`. Public visibility is already owner-authorized; do not change it without new authority.
- During implementation: keep source files <300 lines, specs <150 lines, pure money/signal math
  separated from drawing/UI, tests first for engine/risk/money paths, CI runs the same commands
  locally and remotely.

## Stop and report when

- Mandatory Codebase Memory toolchain is unavailable/unverifiable.
- Evidence is insufficient for a claimed behavior (record `OPEN`, do not guess).
- A capture would disturb another project/agent or needs a real account.
- A secret/personal-data exposure risk exists or an irreversible action is unauthorized.
- A gate fails three times without clear cause or an ADR/constitution conflict appears.
