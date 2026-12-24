# Prompt for Claude — write the ABCDE Expert SRS from the attached evidence dataset (Phase 3 complete)

Copy everything below into Claude, with the redacted handoff zip attached.

---

You are writing the product SRS for a clean-room MQL5 clone of the **ABCDE Expert** automated manual-trading assistant (MetaTrader 5). The attached package is the redacted evidence dataset captured from the licensed reference expert (`ICT_30Entry_ABCDE_EA_v4_DemoOnly_AccountLocked_X64.ex5`, metadata v4.00, SHA-256 `d2a5613782927a46d956e67c745860de69d0c1a3fe67842e2c5c515a258decda`). Write the SRS **only from this evidence**. No decompiled/recovered source exists or may be implied.

## Owner decisions already made

- **No real-account lock:** the clone must **not** implement real-account/DemoOnly/account-lock behavior; product behavior is unlimited across accounts. Reference lock behavior was not tested and is a non-goal, not an OPEN requirement. Never propose or run a real-account test.
- **Accepted OPEN exception:** exact internal source formulas/algorithms are not recoverable (EX5 opaque); record them as the only retained `OPEN` exception where the evidence does not determine them. Everything else in `OPEN_GAPS.md` is resolved, bounded by test context, or an explicit environment boundary.

## What is in the package

- `README.md` — structure, capture method, redaction, owner decisions, coverage cornerstones.
- `INDEX.md` / `index.csv` — all **548 captures** `C001`–`C548` (action, input changes, context, outcome). Phase 1 = `C001`–`C197`; Phase 2 = `C198`–`C388`; Phase 3 = `C389`–`C548`.
- `COVERAGE.md` — observed facts by feature area, including Phase 3 boundaries, model-sensitive inputs, filter-combination counts, symbol contexts, tester metrics sample and live observation.
- `OPEN_GAPS.md` — the accepted formula exception plus resolved/bounded former gaps and environment boundaries.
- `MODELS.md` — observed `InpEntryMode` 0–29 to `ENTRY_xx_*` mode tag mapping.
- `MESSAGES.md` — exact observed `ENTRY FILTER`, `ENTRY CANCEL`, `ENTRY SKIP`, MM/safety/diagnostic messages with counts and examples.
- `VISUAL.md` — `show_pattern` Trendline-object contract (names `pattern_0..3_<id>`, anchors A–E, DodgerBlue default, `pattern_col=255` Red, cleanup at end, show_pattern=false control).
- `UI_NOTES.md`, `UI_LABELS.md`, `inputs_ui_labels.tsv` — localized `InpSLAction` labels, invalid-value behaviors, UI screenshot index, full 192-row label transcription.
- `screenshots/visual/` — evidence for `C386`–`C388`; `screenshots/ui/` — sanitized Inputs-tab screenshots of all 192 rows plus key sections/dropdowns and `backtest_summary_baseline.png`; `screenshots/live/` — supplemental live attach/restart screenshots (2026-12-24, outside captures).
- `dataset/inputs_contract.tsv` — all 192 inputs in saved order: section comments, name, default, optimization columns.
- `dataset/CAP-20261223-001/C###/` — per capture `tester.log` (UTF-8, echoes effective input values), `report_MM_Report_*.csv` when produced, and `summary.json` (settings, input deltas, outcome, messages, hashes). `C387`/`C388` visual logs are partial (paused for inspection).
- No raw screenshots with account identifiers, login numbers, credentials or host details are included.

## Hard rules (non-negotiable)

1. Every requirement cites capture IDs (`CAP-20261223-001-C###` or short `C###` with the session prefix defined once). No citation, no requirement. Supplemental live observation is cited separately as 2026-12-24 live observation (not a capture ID).
2. Never invent thresholds, internal formulas, model algorithms, enum meanings or grades the evidence does not determine. If evidence leaves a rule undetermined, write it as `OPEN-nnn` with the exact evidence needed to close it. Presenting a textbook ICT/SMC definition as observed behavior is fabrication and fails. Exact internal formulas are the owner-accepted exception; phrase observable requirements/fixtures and mark formula-level questions OPEN.
3. Log strings in `tester.log` / `MESSAGES.md` (English and Persian) are behavioral contracts: quote them verbatim (including parameterized `#` templates). Failure modes, invalid inputs (`C193`–`C197`, `C249`–`C251`, `C264`, `C266`–`C267`), filter rejections, skips and lockouts are first-class spec material.
4. Observed facts must stay separate from interpretation. Input names/descriptions and screenshots are not proof of internal formulas; logs/trades/CSV/chart-object evidence is.
5. Known scope: automated expert; real-account lock behavior intentionally excluded (clone unlimited); source/EX5 decompilation unavailable; dataset formats (CSV/log dumps) are evidence, not product features. Broker/real-execution behavior beyond the isolated MetaQuotes-Demo tester is an explicit environment boundary, not a tested claim.
6. Reference tests ran on MetaQuotes-Demo Strategy Tester build 6416: XAUUSD M1, 1-minute OHLC, 10,000 USD virtual deposit, 1:100, zero latency, optimization disabled. Exceptions: M5/M15/H1 and alternate windows (`C126`–`C134`, `C189`–`C192`, `C372`–`C379`, `C502`–`C514`), default-input baselines on EURUSD/GBPUSD/USDJPY M1 (`C546`–`C548`), visual mode (`C386`–`C388`). Do not generalize beyond tested contexts without stating the boundary.
7. Phase 3 findings to build into the spec (citations in `COVERAGE.md`): SLAction code 6 is no-op and codes 4/5 behaved identically in tested pairs; `MaxSLATR` skip thresholds; `MaxSpreadPoints` boundary 10–20; lockout hours 0 behaves like 1; `RouletteWinMinR` changed model 5 although unchanged on models 0/1; `Pat_FallbackStepR` unchanged in tested structural-TP contexts; model-sensitive inputs (`ModelStopBufferPoints`, `EntryBreakBufferPoints`, `RTP_BounceResetATR`, `FilterModesUseBaseSL`, `CommonMaxPendingBars`) must not be declared globally inert; filter-combination message counts `C490`–`C501`; Strategy Tester metrics sample; UI labels transcribed; live profile reload on restart with no live `pattern_*` objects observed during bounded watch.

## Output — a complete modular SRS in Markdown, chapter by chapter

1. Purpose, scope, non-goals, product vision (automated expert; what is in/out; tested demo/tester boundary; explicitly unlimited with no real-account lock).
2. Reference environment and full 192-input contract (grouped by `inputs_contract.tsv` sections; defaults + optimization columns; UI labels reference `UI_LABELS.md`/`inputs_ui_labels.tsv`/screenshots).
3. Signal engine and entry framework: ZigZag/base signals (model 00), 30 `InpEntryMode` models 00–29 with observed `ENTRY_*` names, activation/invalidation/trigger logs, market execution, expiry/replacement/opposite cancellation, HA pattern filter, pattern quality filter, direction gating; isolated model-specific parameters and NDS models; invalid enum/boundary behavior.
4. General filters and quality score: HTF bias/strict, liquidity sweep, premium/discount, NDS@E, volatility regime (lookback, max/min ratio, ATR/spread), block window, max chase, spread/spread-to-risk, quality score/session/min threshold, pattern-quality component checks (`MinBars*`, leg size, height, max age); exact observed messages, combination counts and behaviors.
5. Initial SL, stops and exits: `sl_type`, `sl_base`, ATR len/coef, hybrid SL params, model stop buffers (including spread multiplier), TP count/R ladder/allocations, structural TP mode & Fib/fallback, time stop, opposite candle, trading hours/session end, `InpSLAction1..5` codes 0–8 + `InpSLParam1..5` (including code 6 no-op and 4/5 observed equivalence), model-context sensitivities.
6. Money management and risk protection: `InpMMModel` 0–5 + invalid -1/6, base risk/capital/roulette steps/start/win/loss thresholds/scale-by-DD/DD full-cut/min risk factor, volume scaling & skip logs, lot/margin caps, concurrent setups, daily/weekly remaining risk budget and `InpCapRiskByRemaining`, setup-risk hard cap, consecutive-loss/max-drawdown lockouts and expiry (`LockoutHours=0` behaves like 1), zero/invalid boundaries.
7. Analytical CSV report and diagnostics: `InpWriteCSV`, `<symbol>_<magic>` filename, exact columns/Meta format, observed samples, when no report emitted; log message templates and observability.
8. Interactive/visual features and pattern drawing: `show_pattern`, `pattern_col`, Trendline objects `pattern_0..3_<id>`, ABCDE anchor mapping, style/color, mid-run visibility and end-of-test removal, show_pattern=false control; supplemental live profile/re-attach observation and the bounded scope of live drawing evidence.
9. Non-functional requirements: only evidenced values (determinism baseline repeats C002/C003/C545, build 6416/context, safe failure/fallback on invalid inputs, bounded resources not measured); label anything inferred as ASSUMED/OPEN; tester summary metrics sample in `backtest_summary_baseline.png`.
10. Acceptance and verification strategy: fixture-diff against this golden dataset (same tester settings/inputs → same trade/log/CSV outcomes within stated tolerances), visual object assertions for C386–C388, invalid-input expectations, parameter-isolation and boundary/filter-combination regression fixtures; environment boundaries not asserted as real-broker guarantees.
11. Consolidated OPEN list (`OPEN-001…`; expected to be the accepted formula exception items) and proposed small Spec Kit feature split for the implementation phase (not actual Spec Kit files).

For every requirement: ID (`FR-001`…, `FR-ENV-…`, `NFR-…`), statement, **Source** (capture IDs), **Acceptance**, **Status** (`proven` / `OPEN-nnn` / `ASSUMED`). End with (a) feature × evidence coverage table, (b) consolidated OPEN list, (c) proposed small feature split.

If the SRS is too long for one reply, write chapter by chapter and wait for `continue` between chapters. Language: English. First confirm in 5 lines what you received and which chapters are fully proven vs partly OPEN, then write Chapter 1.
