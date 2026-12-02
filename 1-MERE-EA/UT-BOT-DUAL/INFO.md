# UT Bot Dual

| | |
|---|---|
| Latest version | **v1.00** |
| Symbol | Multi-pair |
| Status | 🟡 Sirf branch par (feature-utbot-dual-v1.00) |
| Code files | 1 (folder `code/`) |

## Strategy (short me)
Trade4Wealth 'UT Bot' video: 2 UT Bot copy — BUY (Key 4, ATR 300), SELL (Key 6, ATR 1); fixed SL/TP, optional EMA/ADX/session filter.

## Sab versions

| File | Date | Kahan se mila |
|---|---|---|
| `UT Bot Dual v1.00.mq5` | 2026-10-30 | Samusignal · sirf branch / purani history |

## Code header — `UT Bot Dual v1.00.mq5`

```
//+------------------------------------------------------------------+
//|                                        UT Bot Dual v1.00.mq5     |
//|                                        Ankush New Vision         |
//+------------------------------------------------------------------+
//  CHANGELOG
//  v1.00 (2026-10-30)
//   - First build. Idea from Trade4Wealth video "UT Bot Indicator"
//   - UT Bot Alerts (QuantNomad) logic, 2 copies:
//       BUY  copy : Key Value 4 , ATR Period 300  -> only BUY signals
//       SELL copy : Key Value 6 , ATR Period 1    -> only SELL signals
//   - Multi-pair: one chart runs all pairs in the list (auto suffix)
//   - Exit = fixed SL/TP only (Money $ mode or Pips mode)
//   - Optional filters (default OFF): EMA trend, ADX, session time
//   - Safety: max total trades, max spread, daily max loss
//   - Signals only on CLOSED candle (no repaint)
//+------------------------------------------------------------------+
```

## Build log (purani STATE.md files se)

### UT Bot Dual v1.00 — naya EA (30 Oct 2026)

- **Idea:** Trade4Wealth (Amar Mandekar) video — TradingView "UT Bot Alerts" (QuantNomad) chart par 2 baar: **BUY copy Key 4 / ATR 300** (sirf Buy), **SELL copy Key 6 / ATR 1** (sirf Sell). Video me Nifty/Bank Nifty options; exit rule video me nahi tha.
- **Ankush ke faisle:** exit = **fixed SL/TP (A)**; **saare pair** ek chart se.
- **Logic:** UT Bot ATR trailing stop (ATR = RMA, Pine jaisa). BUY = close trailing stop ke upar cross; SELL = neeche cross. Sirf **band candle** par (repaint nahi). EA start par purana signal trade nahi karta. Dono copy ek hi candle par fire → CONFLICT, skip.
- **Verify:** Python me Pine-style reference se match — 2000 bar, 3 setting, **0 mismatch**.
- **Default settings:** TF M5 · pairs `EURUSD,GBPUSD,USDJPY,AUDUSD,USDCAD,USDCHF,NZDUSD,EURJPY,GBPJPY,XAUUSD` · suffix `auto` (chart symbol se, Exness "m") · lot 0.01 · SL/TP mode **Money: SL $2 / TP $3** (Pips mode: 20/30, gold 1 pip = 0.10) · 1 trade per pair · max 10 total · magic 2610301.
- **Filters (default OFF):** EMA 200 trend, ADX 14 ≥ 20, session hour (server time). **Daily max loss $** (0 = off) — sirf nayi trade rokta hai.
- **Baaki / dhyaan:** SELL copy (ATR 1) bahut tez hai — whipsaw zyada; BUY copy (ATR 300) dheemi. Demo / Strategy Tester me har pair ka result dekh kar filter ON/OFF tay karna hai.
