# Capture Log — ABCDE Expert

Capture sessions are append-only. Raw evidence stays in the private vault outside Git; only
sanitized summaries and hashes appear here. Formal captures will use `CAP-YYYYMMDD-NNN` sessions
and `C###` capture IDs per `docs/capture-protocol.md`.

## Pre-capture feasibility (2026-12-23)

Exploratory only — **not formal capture IDs**; see
[`verification/2026-12-23-feasibility-probe.md`](verification/2026-12-23-feasibility-probe.md).

- Target artifact identified and SHA-256 recorded; `EX5` metadata readable, body opaque; no source.
- Exploratory local Strategy Tester run completed on the reference (demo virtual account):
  accepted, initialized, traded under defaults; details and metrics in the probe note.
- Isolated capture environment provisioned on the capture host: dedicated OS user, Wine prefix,
  portable MT5, isolated Xvfb display, new MetaQuotes-Demo demo account, Python MetaTrader5 API
  smoke-tested; reference staged in `MQL5\Experts` with matching SHA-256. No other project/agent
  workspace or process was modified.
- Input surface preview observed from EA Properties → Inputs (saved preset kept private outside
  Git): 192 input parameters plus section comments; full contract capture at P0/P1.

## Formal sessions

_None yet._ P0 will start the formal session log.
