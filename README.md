# ABCDE Expert — clean-room clone (evidence-first)

**Status:** EVIDENCE DATASET COMPLETE — Phase 3 (CAP-20261223-001, 548 captures `C001`–`C548`, 2026-12-24) — SRS drafting/audit next. No product code, Spec Kit artifacts or release exist yet.
Reference: licensed MetaTrader 5 expert `ICT_30Entry_ABCDE_EA_v4_DemoOnly_AccountLocked_X64.ex5`
(metadata version `4.00`, SHA-256
`d2a5613782927a46d956e67c745860de69d0c1a3fe67842e2c5c515a258decda`).
Behavior only: no decompiled or recovered source exists or is claimed.
Owner decision (2026-12-24): the clone must not implement a real-account/DemoOnly lock; behavior is unlimited across accounts. Reference real-account lock behavior is an untested non-goal. Only exact internal source formulas remain an owner-accepted OPEN exception.

## Goal

A clean-room MQL5 reimplementation matching the observed behavior of the licensed reference
expert, including order entry models, filters, exits, money management, risk limits, diagnostics
and analytical outputs. The work is **Tier 3** under the owner's professional-engineering
workflow.

## Pipeline (owner-directed)

1. **Evidence first** — freeze an isolated environment and capture a complete behavioral dataset
   using the rules in [`docs/capture-protocol.md`](docs/capture-protocol.md). Raw evidence stays in
   a private vault outside Git; only a redacted copy leaves the machine.
2. **SRS** — hand the redacted dataset + handoff prompt to Claude to write the modular SRS, with
   capture citations on every requirement and explicit `OPEN` items for whatever is not evidenced.
3. **Audit** — verify the SRS against dataset coverage; close or record remaining `OPEN` items.
4. **Spec Kit** — an implementing agent converts the SRS into the Phase 0 Spec Kit workspace,
   small feature specs/plans/tasks and mechanical traceability, then implements task by task.
5. **Parity & release** — golden-fixture diffs against captures, independent verification,
   compile/CI gates, and release qualification for `1.0.0`.

## Repository policy

- **Public** by owner authorization recorded 2026-12-23.
- Never commit licensed binaries, account/login data, tickets, balances, license text, credentials,
  private host details, raw capture artifacts or `.set` presets. See `.gitignore` and
  `docs/capture-protocol.md`.
- Canonical agent instructions: [`AGENTS.md`](AGENTS.md).
- Evidence log: [`docs/capture-log.md`](docs/capture-log.md).
- Exploratory (non-capture) feasibility notes:
  [`docs/verification/2026-12-23-feasibility-probe.md`](docs/verification/2026-12-23-feasibility-probe.md).
