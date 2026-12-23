# Prompt for Claude — write the ABCDE Expert SRS from the attached evidence dataset

Copy everything below into Claude, with the redacted handoff zip attached.

---

You are writing the product SRS for a clean-room MQL5 clone of the **ABCDE Expert** automated manual-trading assistant (MetaTrader 5). The attached package is the redacted evidence dataset captured from the licensed reference expert (`ICT_30Entry_ABCDE_EA_v4_DemoOnly_AccountLocked_X64.ex5`, metadata v4.00, SHA-256 `d2a5613782927a46d956e67c745860de69d0c1a3fe67842e2c5c515a258decda`). Write the SRS **only from this evidence**. No decompiled/recovered source exists or may be implied.

## What is in the package

- `README.md` — structure, capture method, redaction, environment.
- `INDEX.md` / `index.csv` — all 197 captures `C001`–`C197` (action, input changes, context, outcome).
- `COVERAGE.md` — observed facts by feature area; `OPEN_GAPS.md` — what the evidence does not determine.
- `MODELS.md` — observed `InpEntryMode` 0–29 to `ENTRY_xx_*` mode tag mapping.
- `MESSAGES.md` — exact observed filter/cancel/MM/safety messages and counts.
- `dataset/inputs_contract.tsv` — 192 inputs in saved order: section comments, name, default, optimization columns.
- `dataset/CAP-20261223-001/C###/` — per capture `tester.log` (UTF-8; includes full effective input list after `started with inputs:`), `report_MM_Report_*.csv` where produced, and `summary.json` (settings, input changes, parsed outcome, message counts, hashes).
- The dataset has no raw screenshots, login data or account identifiers (redacted/excluded).

## Hard rules (non-negotiable)

1. Every requirement cites capture IDs (`CAP-20261223-001-C###` or short `C###` with the session prefix defined once). No citation, no requirement.
2. Never invent thresholds, formulas, model algorithms, enum meanings or grades that the evidence does not determine. If evidence leaves a rule undetermined, write it as `OPEN-nnn` with the exact evidence needed to close it. Presenting a textbook ICT/SMC definition as observed behavior is fabrication and fails this task.
3. Log strings in `tester.log` / `MESSAGES.md` (English and Persian) are behavioral contracts: quote them verbatim. Failure modes, invalid inputs (`C193`–`C197`), filter rejections and lockouts are first-class spec material.
4. Observed facts must stay separate from interpretation. Input names/descriptions are not proof of internal formulas; logs/trades/CSV reports are the evidence.
5. Owner decisions known from the project brief: this is a clone of an **automated** expert (not a panel assistant); account lock/DemoOnly behavior was not tested on real accounts (mark OPEN); source/EX5 decompilation is not available. Do not spec the evidence formats (CSV dumps/logs) as product features. Do not write code or Spec Kit artifacts yet.
6. The reference tests ran in MetaQuotes-Demo Strategy Tester on XAUUSD, 1-minute OHLC, USD 10,000 virtual deposit, 1:100, zero latency, build 6416, majority window 2026.11.25–2026.12.05. Do not generalise beyond tested contexts without marking OPEN.

## Output — a complete modular SRS in Markdown, chapter by chapter

1. Purpose, scope, non-goals, product vision (automated strategy expert; manual vs automated boundary; what is in/out).
2. Reference environment and the full 192-input contract (grouped by the section headings in `inputs_contract.tsv`; state observed defaults and optimization columns; note the saved `.set`/tester evidence).
3. Signal engine and entry framework: ZigZag/base signals (model 00) and the 30 `InpEntryMode` models 00–29 with their observed mode names, groups, activation/invalidation/trigger logs, market execution, expiry/replacement/opposite cancellation, HA pattern filter, pattern quality filter, direction gating; include observed context variations.
4. General filters and quality score: HTF bias/strict, liquidity sweep, premium/discount, NDS@E, volatility regime, block window, max chase, spread/spread-to-risk, quality score/session threshold, observed messages and effects.
5. Initial stop-loss, targets and exits: `sl_type`, `sl_base`, ATR length/coefficient, model stop buffers, hybrid SL params, TP count/R ladder/allocations, structural TP mode & Fibs, time stop, opposite candle, trading hours/session-end, SL action codes after each target; include exact log templates observed (e.g. `MM TIME-STOP ...`) and what remains OPEN.
6. Money management and risk protection: `InpMMModel` 0–6 names/behaviors, base risk/capital/roulette steps/start/win/loss thresholds/scale-by-DD/DD full cut/min risk factor, volume scaling & skip logs, lot cap/margin, max concurrent setups, consecutive-loss and max-drawdown lockouts, daily/weekly/setup-risk caps, lockout expiry messages, invalid/edge values; include observed report metrics.
7. Analytical CSV report and diagnostics: `InpWriteCSV`, file location/name pattern `<symbol>_<magic>`, exact columns/`Meta` format, observed samples and when no file is emitted; message/log templates; diagnostic observability.
8. Interactive/visual features and pattern drawing (`show_pattern`, `pattern_col`, any remaining chart UI behavior): state only what is observed; if absent from dataset, record as OPEN rather than inventing.
9. Non-functional requirements: only values with evidence (determinism baseline repeat, build/environment, safe failure on invalid inputs, etc.); otherwise OPEN. Note NFRs inferred by engineering convention must be labelled ASSUMED/OPEN.
10. Acceptance and verification strategy: fixture-diff against this golden dataset (same tester settings/inputs/bars → same log/trade/report output under stated tolerances), baseline repeatability evidence (C002/C003), invalid-input cases.
11. Consolidated OPEN list (`OPEN-001…`) and proposed small Spec Kit feature split for the implementation phase (not actual Spec Kit files).

For every requirement: an ID (`FR-001`…, `FR-ENV-…`, `NFR-…`, etc.), statement, **Source** (capture IDs), **Acceptance** (observable test/scenario), **Status** (`proven` / `OPEN-nnn` / `ASSUMED`). End with (a) a feature × evidence coverage table, (b) consolidated OPEN list, (c) proposed small feature split.

If the SRS is too long for one reply, write chapter by chapter and wait for `continue` between chapters. Language: English. First confirm in 5 lines what you received and which chapters are fully proven vs partly OPEN, then write Chapter 1.
