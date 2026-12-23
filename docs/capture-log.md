# Capture Log — ABCDE Expert

Capture sessions are append-only. Raw evidence stays in the private vault outside Git; only
sanitized summaries, coverage and hashes appear here. Formal captures use
`CAP-YYYYMMDD-NNN` sessions and `C###` capture IDs per `docs/capture-protocol.md`.

## Pre-capture feasibility (2026-12-23)

Exploratory only — not formal capture IDs; see
[`verification/2026-12-23-feasibility-probe.md`](verification/2026-12-23-feasibility-probe.md).
Established target hash, EX5 opacity, Strategy Tester compatibility, and the 192-input surface.

## CAP-20261223-001 — complete redacted dataset, final 388 captures (2026-12-23)

- **Environment:** isolated Linux/Wine, MT5 build 6416, MetaQuotes-Demo virtual account, portable
  MT5, Strategy Tester single tests on XAUUSD M1 1-minute OHLC (10,000 USD virtual deposit, 1:100,
  zero latency, optimization disabled, visual off unless stated). Alternate windows/timeframes:
  2026.09.01–09.15 (`C126`), 2026.09.01–12.05 (`C131`, `C127`–`C130`, `C189`–`C192`,
  `C372`–`C379`), M5/M15/H1 (`C132`–`C134`), visual mode (`C386`–`C388`).
- **Baseline:** `C002` and repeat `C003` both final `11,115.65 USD`, 168 deals (deterministic).

### Phase 1 — `C001`–`C197`

- `C001` input contract; `C002`–`C003` baseline/repeat; `C004`–`C032` entry modes 1–29;
  `C033`–`C049`/`C174`–`C179` filters and quality; `C050`–`C073` initial/hybrid SL and model-1
  params; `C074`–`C095` TPs/exits/SLAction1 codes 0–8; `C096`–`C121`/`C180`–`C188` money
  management, risk caps and lockouts; `C122`–`C125` CSV/visual flag; `C126`–`C134` contexts;
  `C136`–`C169` ZigZag/model-specific/aux params; `C170`–`C173` ATR/price-level aux;
  `C189`–`C192` NDS model variations; `C193`–`C197` invalid-input probes.
- Raw vault: decoded UTF-8 `tester.log`, UTF-16LE chunk, reports where produced, input `.set`,
  screenshots for visual attempts, manifest SHA-256. Redacted copy excludes raw identifiers.

### Phase 2 — `C198`–`C388` (closed dataset gaps)

- `C198` `zigzag_type=0`; `C199`–`C206` HA filter directions 0/2/3/4 and MinCandlesAB/BC/CD/DE=10;
  `C207`–`C211` TP1R/TP2R/TP3R/TP4R/TP5R; `C212` 5-target context (closer TP4/5) used for slot
  3–5 SLAction tests; `C213` Score_MinAvgLegATR=2; `C214`–`C215` MaxSLATR 1/3 producing new
  `ENTRY SKIP | mode 00 | SL distance above the maximum (ATR multiple)`; `C216` ModelStopBufferSpreadMult;
  `C217`–`C218` ICT_SweepMinATR; `C219`–`C226` SLAction1 codes 4–7 with SLParam1 (1.0/2.0).
- `C227`–`C233` daily/weekly caps with `InpCapRiskByRemaining` false/true; `C234`–`C248` roulette
  steps/thresholds, consecutive-loss and drawdown lockouts, setup-risk cap, base-risk scenarios,
  concurrency/lot boundaries; `C249`–`C268` invalid/edge probes (HA direction 5, SLAction 9,
  custom-price 6, fixed/trailing R variants, spread/quality/chase, TPCount 4/5, MM model -1,
  ZigZag/candle invalid, MTF timeframe M15); `C269`–`C273` Judas parameter isolations.
- `C274`–`C286` SLAction2 codes 0–8 and SLParam2 variants; `C287`–`C310` SLAction3/4/5 full
  codes 0–8 on the 5-TP context (`C212`).
- `C311`–`C314` SLAction code 6 near-market/points probes; `C315`–`C339` model-specific
  parameter isolations part 1; `C340`–`C357` model-specific isolations part 2; `C358`–`C361`
  volatility filter isolations; `C362`–`C365` structural TP parameter isolations; `C366`–`C371`
  HA/DE, MaxSLATR boundary, MaxTotalLots boundary, TimeStopMinR, score MinAvgLegATR 5.0/0.1.
- `C372`–`C379` NDS parameter isolations on extended 2026.09.01–12.05 for models 16–19.
- `C380`–`C385` pattern-quality MinBarsAB/BC/CD/DE isolations and score session start/end probes.
- `C386`–`C388` Strategy Tester visual-mode `show_pattern` captures (default color, `pattern_col=255`,
  `show_pattern=false`): 4 trendline objects per pattern `pattern_0..3_<id>`, anchors A–E,
  DodgerBlue default/Red with 255, removal at end of test; screenshots + agent-log blocks stored.

### Coverage/result and handoff package

- All **192 inputs** varied from default at least once; isolation captures added for model-specific,
  NDS, quality, volatility, structural-TP and SL-action parameters. New messages discovered in
  Phase 2: `ENTRY SKIP | mode 00 | SL distance above the maximum (ATR multiple)` (`C214`/`C215`) and
  `ENTRY CANCEL | زون اردربلاک قدیمی است` (`C332`).
- **Redacted handoff package** built 2026-12-23 outside Git: 388 captures (logs/reports/summary
  JSON), `INDEX.md`, `index.csv`, `inputs_contract.tsv`, `MODELS.md`, `MESSAGES.md`, `COVERAGE.md`,
  `OPEN_GAPS.md`, `VISUAL.md`, `UI_NOTES.md`, `README.md`, `PROMPT.md`, `manifest.json` (SHA-256),
  and sanitized `screenshots/visual` (15 images) + `screenshots/ui` (44 images, top title bar
  cropped to remove account identifier). The exact Claude prompt is mirrored at
  [`claude-srs-prompt.md`](claude-srs-prompt.md).
- **Recorded OPEN boundaries:** real-account lock/DemoOnly semantics (not tested by safety);
  exact internal formulas/source (EX5 opaque); SLAction code 6 and 4-vs-5 distinction; live-chart
  (non-tester) persistence; other symbols/brokers/ticks; persistent state/restart; full UI label
  transcription (screenshots preserved); tester summary metrics; inputs that showed no effect in
  tested windows. See redacted `OPEN_GAPS.md`; SRS drafting/audit comes next; no product code or
  Spec Kit artifacts exist yet.
