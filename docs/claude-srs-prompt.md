# Prompt for Claude — write the ABCDE Expert SRS from the attached evidence dataset (Phase 2 complete)

Copy everything below into Claude, with the redacted handoff zip attached.

---

You are writing the product SRS for a clean-room MQL5 clone of the **ABCDE Expert** automated manual-trading assistant (MetaTrader 5). The attached package is the redacted evidence dataset captured from the licensed reference expert (`ICT_30Entry_ABCDE_EA_v4_DemoOnly_AccountLocked_X64.ex5`, metadata v4.00, SHA-256 `d2a5613782927a46d956e67c745860de69d0c1a3fe67842e2c5c515a258decda`). Write the SRS **only from this evidence**. No decompiled/recovered source exists or may be implied.

## What is in the package

- `README.md` — structure, capture method, redaction, context, coverage cornerstones.
- `INDEX.md` / `index.csv` — all **388 captures** `C001`–`C388` (action, input changes, context, outcome). Phase 1 = `C001`–`C197`; Phase 2 = `C198`–`C388`.
- `COVERAGE.md` — observed facts by feature area (including Phase 2 risk, SLAction, TP, filter and context findings).
- `OPEN_GAPS.md` — what the evidence does not determine; mark these `OPEN`, do not guess.
- `MODELS.md` — observed `InpEntryMode` 0–29 to `ENTRY_xx_*` mode tag mapping.
- `MESSAGES.md` — exact observed `ENTRY FILTER`, `ENTRY CANCEL`, `ENTRY SKIP`, MM/safety/diagnostic messages with counts and examples.
- `VISUAL.md` — `show_pattern` Trendline-object contract (names `pattern_0..3_<id>`, anchors A–E, DodgerBlue default, `pattern_col=255` Red, cleanup at end, show_pattern=false control).
- `UI_NOTES.md` — localized `InpSLAction` option labels, invalid-value behaviors, UI screenshot index.
- `screenshots/visual/` — evidence for `C386`–`C388`; `screenshots/ui/` — sanitized Inputs-tab screenshots of all 192 rows plus key sections/dropdowns.
- `dataset/inputs_contract.tsv` — all 192 inputs in saved order: section comments, name, default, optimization columns.
- `dataset/CAP-20261223-001/C###/` — per capture `tester.log` (UTF-8, echoes full effective input values), `report_MM_Report_*.csv` when produced, and `summary.json` (settings, input deltas, outcome, messages, hashes). `C387`/`C388` visual logs are partial (paused for inspection).
- No raw screenshots with account identifiers, login numbers, credentials or host details are included.

## Hard rules (non-negotiable)

1. Every requirement cites capture IDs (`CAP-20261223-001-C###` or short `C###` with the session prefix defined once). No citation, no requirement.
2. Never invent thresholds, internal formulas, model algorithms, enum meanings or grades the evidence does not determine. If evidence leaves a rule undetermined, write it as `OPEN-nnn` with the exact evidence needed to close it. Presenting a textbook ICT/SMC definition as observed behavior is fabrication and fails.
3. Log strings in `tester.log` / `MESSAGES.md` (English and Persian) are behavioral contracts: quote them verbatim (including parameterized `#` templates). Failure modes, invalid inputs (`C193`–`C197`, `C249`–`C251`, `C264`, `C266`–`C267`), filter rejections, skips and lockouts are first-class spec material.
4. Observed facts must stay separate from interpretation. Input names/descriptions and screenshots are not proof of internal formulas; logs/trades/CSV/chart-object evidence is.
5. Known scope: this is a clone of an **automated** expert; real-account lock/DemoOnly behavior is untested (must be OPEN); source/EX5 decompilation is unavailable; dataset formats (CSV/log dumps) are evidence, not product features.
6. Reference tests ran on MetaQuotes-Demo Strategy Tester build 6416: XAUUSD M1, 1-minute OHLC, 10,000 USD virtual deposit, 1:100, zero latency, optimization disabled. Exceptions: M5/M15/H1, windows 2026.09.01–09.15 and 2026.09.01–12.05 (`C126`–`C134`, `C189`–`C192`, `C372`–`C379`), visual mode (`C386`–`C388`). Do not generalize beyond tested contexts without marking OPEN.
7. Important Phase 2 findings to build into the spec (with citations in `COVERAGE.md`): all 192 inputs varied at least once; SLAction enum semantics 0–8 and invalid 9 (SLAction1/2=9 silently zero trades); daily/weekly loss caps vs `InpCapRiskByRemaining`; setup-risk hard cap; lockouts; MaxSLATR ENTRY SKIP template; show_pattern objects; `InpMMModel` invalid logging `EMMModel::*`; no-effect-in-window parameters must not be called inert.

## Output — a complete modular SRS in Markdown, chapter by chapter

1. Purpose, scope, non-goals, product vision (automated expert; what is in/out; demo/tested boundary; real-account lock OPEN).
2. Reference environment and full 192-input contract (grouped by `inputs_contract.tsv` sections; defaults + optimization columns; UI labels reference screenshots).
3. Signal engine and entry framework: ZigZag/base signals (model 00), 30 `InpEntryMode` models 00–29 with observed `ENTRY_*` names, activation/invalidation/trigger logs, market execution, expiry/replacement/opposite cancellation, HA pattern filter, pattern quality filter, direction gating; isolated model-specific parameters and NDS models; invalid enum/boundary behavior.
4. General filters and quality score: HTF bias/strict, liquidity sweep, premium/discount, NDS@E, volatility regime (lookback, max/min ratio, ATR/spread), block window, max chase, spread/spread-to-risk, quality score/session/min threshold, pattern-quality component checks (`MinBars*`, leg size, height, max age); exact observed messages and behaviors.
5. Initial SL, stops and exits: `sl_type`, `sl_base`, ATR len/coef, hybrid SL params, model stop buffers (including spread multiplier), TP count/R ladder/allocations, structural TP mode & Fib/fallback, time stop, opposite candle, trading hours/session end, `InpSLAction1..5` codes 0–8 + `InpSLParam1..5`, fallback/equivalence/OPEN code 6.
6. Money management and risk protection: `InpMMModel` 0–5 + invalid -1/6, base risk/capital/roulette steps/start/win/loss thresholds/scale-by-DD/DD full-cut/min risk factor, volume scaling & skip logs, lot/margin caps, concurrent setups, daily/weekly remaining risk budget and `InpCapRiskByRemaining`, setup-risk hard cap, consecutive-loss/max-drawdown lockouts and expiry, zero/invalid boundaries.
7. Analytical CSV report and diagnostics: `InpWriteCSV`, `<symbol>_<magic>` filename, exact columns/Meta format, observed samples, when no report emitted; log message templates and observability (include newly discovered Phase 2 messages).
8. Interactive/visual features and pattern drawing: `show_pattern`, `pattern_col`, Trendline objects `pattern_0..3_<id>`, ABCDE anchor mapping, style/color, mid-run visibility and end-of-test removal, show_pattern=false control; live-chart persistence OPEN.
9. Non-functional requirements: only evidenced values (determinism baseline repeat C002/C003, build 6416/context, safe failure/fallback on invalid inputs, bounded resources not measured); label anything inferred as ASSUMED/OPEN.
10. Acceptance and verification strategy: fixture-diff against this golden dataset (same tester settings/inputs → same trade/log/CSV outcomes within stated tolerances), visual object assertions for C386–C388, invalid-input expectations, parameter-isolation regression fixtures.
11. Consolidated OPEN list (`OPEN-001…`) and proposed small Spec Kit feature split for the implementation phase (not actual Spec Kit files).

For every requirement: ID (`FR-001`…, `FR-ENV-…`, `NFR-…`), statement, **Source** (capture IDs), **Acceptance**, **Status** (`proven` / `OPEN-nnn` / `ASSUMED`). End with (a) feature × evidence coverage table, (b) consolidated OPEN list, (c) proposed small feature split.

If the SRS is too long for one reply, write chapter by chapter and wait for `continue` between chapters. Language: English. First confirm in 5 lines what you received and which chapters are fully proven vs partly OPEN, then write Chapter 1.
