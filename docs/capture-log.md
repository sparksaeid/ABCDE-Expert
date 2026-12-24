# Capture Log — ABCDE Expert

Capture sessions are append-only. Raw evidence stays in the private vault outside Git; only
sanitized summaries, coverage and hashes appear here. Formal captures use
`CAP-YYYYMMDD-NNN` sessions and `C###` capture IDs per `docs/capture-protocol.md`.

## Pre-capture feasibility (2026-12-23)

Exploratory only — not formal capture IDs; see
[`verification/2026-12-23-feasibility-probe.md`](verification/2026-12-23-feasibility-probe.md).
Established target hash, EX5 opacity, Strategy Tester compatibility, and the 192-input surface.

## CAP-20261223-001 — Phase 1–3 complete redacted dataset, 548 captures (through 2026-12-24)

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

### Phase 3 — `C389`–`C548` (2026-12-24 closure batch)

- `C389`–`C406` SLAction closure: code 6 no SL modification for params 0.01/0.1/10/100/1000/3540/3550/3600/3700 in slots 1–2; code 4/5 paired fixed-R equivalence incl. -1/5/10/0.5/100/3540.
- `C407`–`C414`, `C510`–`C511` roulette thresholds across models 0/1/5 and extended window: `RouletteWinMinR=100` changed model 5 (222 deals/10028.85 vs 168/11115.65) though unchanged on models 0/1; `RouletteLossMaxR` unchanged tested models; `C415`–`C434` volatility/HA/quality-score boundaries; `C435`–`C442` structural fallback inert & pattern-quality components.
- `C443`–`C452` MaxSLATR skip thresholds (4→29 skips, 5→6, 6→3, 7→2, 8/9/10→0) and MaxSpreadPoints 20–40 unchanged; `C453`–`C485` model-sensitive probes (model1 stops/RTP, hybrid SL, min structure, FTB, AMD, PD, inducement, stopping volume); `C486`–`C489` lockout hours 0 equals 1 for consecutive-loss and max-DD lockouts; `C490`–`C501` filter combinations with exact message counts.
- `C502`–`C514` extended-window NDS/model/TP/roulette/concurrency probes; `C515`–`C517` MaxSpread 12/15/18 boundary; `C518`–`C544` model stop/RTP/PD/StopVol/InvalidateMinATR/cancel/pending/spread follow-ups; `C545` baseline repeat; `C546`–`C548` default-input baselines on EURUSD/GBPUSD/USDJPY M1.
- Supplemental 2026-12-24 live observation outside capture IDs: live XAUUSD M1 chart with expert saved config (`InpEntryMode=1`, `show_pattern=true`, full-day block, `MaxTotalLots=0.001`, `WriteCSV=false`, AlgoTrading off) watched ~6 min with positions/orders 0 and no `pattern_*` objects; chart profile saved expert config and reloaded successfully on restart (`screenshots/live/` cropped). Tester Backtest tab metrics sample saved at `screenshots/ui/backtest_summary_baseline.png`.

### Coverage/result and handoff package

- All **192 inputs** varied from default at least once; isolation captures added for model-specific,
  NDS, quality, volatility, structural-TP, SL-action, boundaries, filter combos and model contexts. New messages discovered in
  Phase 2: `ENTRY SKIP | mode 00 | SL distance above the maximum (ATR multiple)` (`C214`/`C215`) and
  `ENTRY CANCEL | زون اردربلاک قدیمی است` (`C332`).
- Owner decisions (2026-12-24): clone must **not** implement real-account/DemoOnly lock (unlimited
  behavior; reference lock semantics untested non-goal); exact internal source formulas are the only
  owner-accepted OPEN exception. All other former gaps are resolved/bounded in `OPEN_GAPS.md`.
- **Redacted handoff package** rebuilt outside Git: 548 captures (logs/reports/summary JSON),
  `INDEX.md`, `index.csv`, `inputs_contract.tsv`, `MODELS.md`, `MESSAGES.md`, `COVERAGE.md`,
  `OPEN_GAPS.md`, `VISUAL.md`, `UI_NOTES.md`, `UI_LABELS.md`, `inputs_ui_labels.tsv`, `README.md`,
  `PROMPT.md`, `manifest.json` (SHA-256), and sanitized `screenshots/visual` (15), `screenshots/ui`
  (45 incl. backtest summary), `screenshots/live` (2). Exact Claude prompt mirrored at
  [`claude-srs-prompt.md`](claude-srs-prompt.md). Desktop handoff zip
  `abcde-srs-handoff-FULL.zip` SHA-256 `c10470622662e2e630d3d82d1b6efc0a07366bf9333e2c2608b7f333e2b9047a`.
- SRS drafting/audit comes next; no product code or Spec Kit artifacts exist yet.
