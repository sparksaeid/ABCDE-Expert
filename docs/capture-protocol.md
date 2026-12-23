# Capture Protocol — ABCDE Expert reference dataset

Status: active (PRE-SRS evidence collection)
Owner authorization: 2026-12-23; repository public, capture host isolated, evidence only.

This protocol adapts the ABF Expert capture protocol and the owner's
`professional-engineering` evidence-first-parity rules to an **automated** MT5 expert
(no visible control panel). Raw evidence stays in a private vault outside Git. Nothing in
this file grants permission to trade on a real account or to touch other projects.

## 1. Objective

Produce a complete, reproducible behavioral dataset of the licensed reference expert so that
the SRS can be written from evidence only, then converted to Spec Kit and implemented with
machine-checkable fixture parity.

Reference artifact (staged privately, never committed):

- `ICT_30Entry_ABCDE_EA_v4_DemoOnly_AccountLocked_X64.ex5`
- 185,752 bytes; SHA-256
  `d2a5613782927a46d956e67c745860de69d0c1a3fe67842e2c5c515a258decda`
- readable metadata: `Abolfazl - Unified ZigZag + MM Engine`, version `4.00`
- declared description (FA, paraphrased): version 4 — 30 entry methods + general filters +
  revised money-capital management engine; analytical report.
- Format: compiled MetaTrader 5 EX5 container; opaque body. No source/decompilation exists.
  `REA` cannot parse this reference; runtime observation and Strategy Tester are the evidence routes.
- The target is the `_X64` file above (owner confirmed 2026-12-22); a second build with different
  hash in the same delivery folder is **not** the target.

## 2. Environment freeze (record in every manifest; abort on drift)

Capture host: isolated Linux/Wine workspace, dedicated OS user, dedicated Wine prefix, dedicated
portable MT5 install, dedicated Xvfb display (`:97`), new MetaQuotes-Demo demo account. No shared
terminal state with any other project or agent. Other workspaces, users, processes and displays
on the shared host are off-limits — never inspect, modify, stop or connect to them beyond
read-only inventory if absolutely required for isolation checks.

For every capture manifest record at least:

- reference artifact SHA-256 and MT5/terminal build (isolated host observed build 6380 at
  provisioning; re-verify per capture), Wine version, symbol(s) and period(s), date range, tester
  model, deposit/leverage/currency, latency/delay model, deterministic options, used inputs
  (hashed preset), and any generated CSV/log artifacts with SHA-256.
- Keep clock/timezone/server mode: MetaQuotes-Demo demo; no real accounts.
- Do not store the demo login, password, account number, balance or tickets in tracked files or
  redacted shared datasets. Sanitize virtual tester amounts where they could identify an account.

## 3. Isolation and safety gates (GO / NO-GO)

1. **Scope check:** only the isolated capture user/prefix/display/MT5 instance. Never touch
   sibling agents/projects, their files, their Wine processes, their accounts or displays.
2. **Account check:** MetaQuotes-Demo demo account only (`trade_mode = 0`); no real account;
   never enter real credentials. On any sign of external account activity, stop automation.
3. **Window check:** before each synthetic action batch verify the target process/window on the
   dedicated display; after every action verify its effect from an independent observation
   (screenshot, exported log/trade/object diff) before continuing. Retry with longer waits, never
   assume a click/keystroke worked.
4. **Trade safety:** Strategy Tester is the primary oracle (isolated virtual account). If live
   demo tests are needed, use only tiny demo test sizes allowed by the owner, own magic/comment
   scope, verify before/after positions/orders/files, clean up everything opened, and record
   counts. Never touch foreign/magic-0 objects.
5. **Non-destructive capture:** snapshot inputs, logs, trades and outputs before/after a run;
   never modify the reference binary or other projects' files. Preserve failures as evidence.
6. **Privacy gate:** no secrets, account numbers, passwords, private host details or network
   tokens in notes, commit messages, chat reports or redacted datasets.

## 4. Evidence artifacts and naming

Private vault (outside Git) structure:

```
CAP-YYYYMMDD-NNN/                 # capture session
  manifest.json                   # environment, actions, per-file SHA-256
  C###_<label>/...                # one capture ID per isolated experiment
```

Append-only capture IDs (`C001`, `C002`, …). Each capture records one controlled change (or
baseline) and includes, where applicable:

- **Inputs contract:** preset saved from the EA Properties → Inputs dialog, kept private;
  tracked/reportable artifacts are input count, order, name/default diff, and SHA-256. Do not
  commit `.set` files or account-bound values.
- **Tester run:** exact Settings/Inputs used, tester log (UTF-16 decoded, sanitized), Experts
  journal excerpt, Terminal log excerpt, orders/deals history export/report (sanitized), tester
  report metrics snapshot, generated CSV/report files if any.
- **Chart/visual evidence (when enabled):** MQL5 object dump CSV (name/type/anchors/prices/
  times/colors/text) and screenshot for pattern drawing (`show_pattern=true`), plus baseline with
  `show_pattern=false`. Screenshots stay in private vault; shared copies exclude private text.
- **`InpWriteCSV=true` outputs:** capture every generated file with column schema, row counts,
  SHA-256; store raw privately, redact any account/ticket fields before sharing.
- **Failure modes:** invalid/blocked orders, broker rejections, risk locks, missing data, closed
  market, account/time restrictions, unsupported input combinations — first-class captures.
- **Restore:** return each changed input to baseline and verify by saved preset hash / baseline
  behaviour before the next capture.

Redaction for any external handoff: strip account/login/ticket/balance identifiers, private host
and path details, license-adjacent text, raw screenshots; grep-verify the shared copy; store the
redacted dataset outside Git as a versioned package with a manifest.

## 5. Capture phases and coverage plan

All phases are **OPEN** until recorded in `docs/capture-log.md` with manifest hashes.

| Phase | Scope | Required evidence |
|---|---|---|
| **P0 Environment & baseline** | artifact verification, build/prefix/display freeze, clean demo, input contract, baseline runs | hash+manifest; default preset summary (expected 192 inputs incl. section comments excluded/included rule); repeatability check; baseline default run |
| **P1 Input surface** | full input contract and groups | baseline preset save/hash, each discontinuously changed input group, invalid/commented rows treated correctly; raw `.set` private |
| **P2 Entry-model matrix** | 30 entry modes (`InpEntryMode` 00–29 groups: 00 base; 01–02 RTP/gereh; 03–05 RTM/QM/FTR/FTB; 06–10 ICT; 11–15 SMC; 16–20 NDS/VSA; 21–29 breakout/retest/OTE/MSS/FVG) | per-model isolated runs across representative trend/range/volatile windows; entry timestamps/prices, order type, SL/TP, comments/magic, skip/filter reasons; pattern overlay when available; input variations separating each model's parameters |
| **P3 Filters & quality score** | general filters for all models incl. 00: HTF bias/strict, sweep, premium/discount, NDS@E, volume regime (lookback/max/min/min ATR-spread), block window, max chase, quality scoring/session/avg-leg, ATR source | toggle each filter; verify accepted vs rejected signal via logs/trades; capture log texts and priority order; failure/blocked paths |
| **P4 Exits & targets** | SL type/base, ATR length/coef, entry stop buffer/model stop, hybrid min/max SL/spread multipliers; TP mode/Rs/pattern targets/Fib; 1–5 targets with allocations; SL action ladder and params; time stop/min R; opposite-candle close and trading-hours/session-end behavior | per-feature before/after with one variable; trade modifications, partial closes, stops, exits and exact log lines; structural target mapping across capture scenarios |
| **P5 Money management & risk** | `InpMMModel`, risk capital/base risk %, roulette steps/start/win/loss/scale-by-DD/lockout/cap-by-remaining/min factor/DDFullCut, max concurrent setups, daily/weekly/max DD loss limits, max setup risk, max total lots, margin use, magic, CSV logging | observed lot calculation and state transitions across wins/losses/DD; blocked-entry/lock/reset failure modes; daily boundary; log/report templates; risk-limit enforcement evidence |
| **P6 Visual/report outputs** | `show_pattern`, `pattern_col`, CSV/report file(s) for `InpWriteCSV=true` | exact object names/types/geometry/colors/text/visibility; CSV schema/columns/rows and where saved; reproduce with focused captures |
| **P7 Context variation** | symbols/timeframes/regime windows; repeated runs; demo vs tester boundaries | XAUUSD M1/M5/H1 and additional date windows (trend/range/high/low volatility); document which inputs/symbol/timeframe matter; record unsupported contexts |
| **P8 Handoff** | redact, index, manifest, handoff prompt | full + slim packages, SHA-256 index, coverage table, OPEN list; then Claude SRS |

## 6. Evaluation protocol (to be finalized after P0)

- Primary oracle: **Strategy Tester** on the isolated reference EA. Exploratory run proved the
  reference accepts Strategy Tester and trades normally under defaults; every formal claim must be
  re-captured under this protocol with a manifest (do not rely on exploratory screenshots).
- Strategy: baseline run per model/window → one-variable variation → independent read-back of
  logs/trades/report/CSV/objects. For 30 models, use a matrix and prioritize parameter axes from
  the input contract; record untested cells rather than extrapolating.
- Fixture format: normalized machine-readable tables/JSON keyed by capture ID; numeric
  tolerances decided per feature and recorded before implementation.
- Any rule not determined by evidence becomes `OPEN-xxx` with the exact additional capture needed.
- Stop rule: if the isolated environment or tester becomes unavailable, or a capture would risk
  another project/agent or require a real account, stop and report; do not substitute guesses.

## 7. Definition of dataset complete

- [ ] P0–P7 planned cells executed, each capture manifest hashed, no gaps; every skipped cell
      listed with reason.
- [ ] Input contract verified (all inputs, defaults, order) and saved privately with hash.
- [ ] Public redacted dataset generated, grep-verified clean, index + coverage table built.
- [ ] OPEN evidence gaps listed for the SRS; no fabricated behavior.
- [ ] Handoff package + exact prompt stored; SRS auditing follows the ABF lessons.

## 8. Lessons carried from the previous project

- Dataset-complete-first; a partial/guessed clone self-certified as 1.0.0 is the failure mode this
  process prevents.
- Never leave credentials or account/ticket data in drafts, shared copies or chat output.
- Status must stay consistent across repo docs, state, board, README, CHANGELOG and tags.
- Synthetic UI automation needs foreground/process checks, independent verification and
  clipboard-paste where layouts can corrupt typing; read values back.
- Strategy Tester or fixture diffs are the oracle; self-written tests alone prove nothing external.
- Release/tag is a separate gate after qualification, not a consequence of a merged PR.
