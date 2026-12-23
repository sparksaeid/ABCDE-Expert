# Capture Log — ABCDE Expert

Capture sessions are append-only. Raw evidence stays in the private vault outside Git; only
sanitized summaries, coverage and hashes appear here. Formal captures use
`CAP-YYYYMMDD-NNN` sessions and `C###` capture IDs per `docs/capture-protocol.md`.

## Pre-capture feasibility (2026-12-23)

Exploratory only — not formal capture IDs; see
[`verification/2026-12-23-feasibility-probe.md`](verification/2026-12-23-feasibility-probe.md).
Established target hash, EX5 opacity, Strategy Tester compatibility, and the 192-input surface.

## CAP-20261223-001 — complete redacted dataset (2026-12-23)

- **197 records:** `C001` input contract + `C002`–`C197` Strategy Tester captures.
- **Environment:** isolated Linux/Wine, MT5 build 6416, MetaQuotes-Demo demo account, portable
  MT5, Strategy Tester single tests on XAUUSD 1-minute OHLC (10,000 USD virtual deposit, 1:100,
  zero latency, optimization disabled, visual off) unless the capture says otherwise.
- **Result:** every tester capture `C002`–`C197` has `Test passed in` and `final balance` in its
  log; baseline `C002` and repeat `C003` both ended at `11,115.65 USD`.
- **Phases / ranges:**
  - `C001` — baseline 192-input contract saved from Strategy Tester Inputs tab.
  - `C002`–`C003` — baseline default (model 0) and repeatability.
  - `C004`–`C032` — entry model isolation `InpEntryMode=1..29` on baseline window; `C127`–`C130`
    extended 2026.09.01–2026.12.05 for models 16–19 (no fills on baseline window).
  - `C033`–`C049`, `C174`–`C179` — general filters, chase/spread/HA/pattern-quality gating.
  - `C050`–`C061` — initial SL / hybrid SL inputs (baseline window).
  - `C062`–`C073` — model-1 (RTP) entry stop/buffer/pending/window parameters.
  - `C074`–`C095` — TP ladder/count/allocations, structural TP, time stop, opposite candle,
    trading hours/session-end, SL action codes 0–8.
  - `C096`–`C121`, `C180`–`C188` — MM models 0–6, roulette/risk caps, lot/margin scaling,
    consecutive-loss and max-DD lockouts, out-of-range/clamped risk values.
  - `C122`–`C125` — report on/off (`C122`: `InpWriteCSV=false` produced no report), pattern flag
    (`C123`/`C124`), report filename magic (`C125`).
  - `C126`–`C134`, `C189`–`C192` — context windows/timeframes (M5/M15/H1, Sep window, 3-month
    window) and NDS model parameter variations.
  - `C136`–`C144` — ZigZag/signal-engine inputs and direction gating.
  - `C145`–`C169`, `C170`–`C173` — per-model parameter variations and auxiliary input probes.
  - `C193`–`C197` — out-of-range input probes (invalid model, MM model, SL type, TP count, TP mode).
- **Artifacts per capture (private vault):** decoded tester log, raw log chunk, generated
  `MM_Report_<symbol>_<magic>.csv` when produced, input `.set`, screenshots for visual attempts,
  manifest with SHA-256. Redacted handoff copy regenerated outside Git; raw screenshots and
  private identifiers excluded.
- **Open gaps recorded:** pattern-drawing chart objects (`show_pattern`), real-account lock
  behavior, deep internal model formulas, and other residuals listed in the redacted dataset's
  `OPEN_GAPS.md` (not in Git). The SRS must mark these `OPEN`, not guess.

### Redacted handoff package

Built 2026-12-23 outside Git: 197 captures (logs + reports + per-capture summaries), `INDEX.md`,
`inputs_contract.tsv`, `MODELS.md`, `MESSAGES.md`, `COVERAGE.md`, `OPEN_GAPS.md`, `PROMPT.md`,
and SHA-256 `manifest.json`. The exact Claude prompt is mirrored at
[`claude-srs-prompt.md`](claude-srs-prompt.md). SRS drafting/audit comes next; no product code or
Spec Kit artifacts exist yet.
