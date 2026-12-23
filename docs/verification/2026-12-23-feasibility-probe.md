# Feasibility probe — 2026-12-23 (exploratory, not a capture)

This note records what was observed before the formal capture protocol went into force. It is
context for planning only; every statement must be re-verified in a formal capture before it is
cited by the SRS. No account numbers, login data, credentials or private host details are stored
here.

## Reference artifact

- File: `ICT_30Entry_ABCDE_EA_v4_DemoOnly_AccountLocked_X64.ex5` (owner-confirmed target).
- Size: 185,752 bytes. SHA-256:
  `d2a5613782927a46d956e67c745860de69d0c1a3fe67842e2c5c515a258decda`.
- Readable metadata: `Abolfazl - Unified ZigZag + MM Engine`, version `4.00`.
- Declared EA description (FA, paraphrased): version 4 — 30 entry methods + general filters +
  revised money-capital management engine; analytical report.
- Container is a compiled MT5 EX5 (`EX5` v2) with high-entropy/opaque body; only header metadata
  was readable statically. No input names, messages, URLs or code are exposed statically.
  `REA` is not a supported decoder for this reference; no decompiled/recovered source exists.

## Strategy Tester compatibility (exploratory run)

Reference EA was accepted by Strategy Tester on the exploratory local setup (not the isolated
capture host):

- Symbol `XAUUSD`, period `M1`, custom range `2026.11.25 00:00` → `2026.12.05 00:00`.
- Modelling `1 minute OHLC`; deposit `10,000 USD`; leverage `1:100`; delay zero/latency ideal;
  optimization disabled; visual mode off; default inputs.
- Result: test passed (~1.23 s runtime); 41,580 ticks / 10,395 bars; initial deposit 10,000 →
  final balance **11,115.65 USD** (net profit 1,115.65 = +11.16%).
- Report snapshot: 84 trades; 28 profit / 56 loss (win rate 33.33%); Profit Factor 1.61;
  Gross Profit 2,958.07; Gross Loss -1,842.42; Expected Payoff 13.28; Balance DD maximal
  1,466.00 (11.90%); Equity DD maximal 1,810.42 (14.33%).
- Logs showed market entries in legs (e.g., 0.01/0.02/0.03/0.04 XAUUSD), TP/SL fills, position
  modifications, `MM OPEN | BUY | model=MM_ROULETTE_TP1 | step=1/2 | risk=... | legs=3 | id=...`,
  `MM CLOSE | ... | net=... | netR=... | MFE=... | MAE=... | TP hits=.../3 | nextStep=...`, and
  `ENTRY FILTER | volatility regime rejected the signal.` / `ENTRY FILTER | higher-timeframe
  bias is against the trade.` messages. No tester license/block failure was shown.
- This was a single period/window with defaults; it is not proof of live profitability and not a
  formal parity fixture.

## Input surface preview (exploratory; save from EA Properties → Inputs)

- **192 input parameters** (plus section comments) across: ZigZag signal engine (`zigzag_type`,
  `candle_type`, `depth`, `max_dist`, `doji_ratio`, `use_repeated`, `history_bars`,
  `buy_signals`, `sell_signals`); entry model selector (`InpEntryMode`) plus pattern-quality
  filters; Heiken Ashi pattern filter; RTP/gereh; QM/FTR/FTB; ICT (sweep/displacement/retest,
  Judas range/trade windows, AMD, Breaker, BPR); SMC (equal levels, order block, premium/discount,
  inducement, MTF EMA); NDS/VSA; breakout/retest/confirmation/FVG/OTE/MSS; initial/hybrid SL;
  time/opposite-candle exits and trading hours; money management/risk; up to 5 profit targets
  and volume allocations; SL actions per target; safety limits; general filters; quality score;
  pattern drawing; CSV reporting; ATR source and fixed auxiliary parameters.
- The input notes describe **30 entry models** grouped as model 00 baseline plus:
  01–02 RTP/gereh; 03–05 RTM/QM/FTR/FTB; 06–10 ICT; 11–15 SMC/market structure; 16–20 NDS/VSA;
  21–29 breakout/retest/OTE/FVG. Defaults observed include `InpEntryMode=0`,
  `magic_int=40305`, `InpWriteCSV=true`, `show_pattern=false`.
- Formal captures must confirm the full contract (names, defaults, order) and the exact behavior
  of every model/filter/exit/risk path; anything not evidenced is `OPEN`.

## Isolated capture environment (operator-managed; not in repo)

- Dedicated OS user/home, dedicated Wine prefix and portable MT5 install, isolated virtual
  display, new MetaQuotes-Demo demo account (virtual funds), Python 3.11 + `MetaTrader5` API
  smoke-tested (`initialize True`, demo `trade_mode=0`, flat).
- Target file staged in the isolated prefix's `MQL5\Experts` with matching SHA-256.
- Capture host terminal build observed 6380 during provisioning; record per-capture build.
- Sibling projects/agents on the shared host were left untouched (read-only process inventory
  only; no shared files or displays modified).
