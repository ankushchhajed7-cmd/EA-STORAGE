# MEXA SCALP Trade EA

| | |
|---|---|
| Latest version | **v1.02** |
| Symbol | Forex |
| Status | ⚪ v1.02 (20 Oct) |
| Code files | 3 (folder `code/`) |

## Strategy (short me)
MEXA SCALP app (Pocket Option jaisa) ke signal par MT5 auto trade.

## Zaroori baatein
- App repo: ankushchhajed7-cmd/MEXA-SCALP.

## Sab versions

| File | Date | Kahan se mila |
|---|---|---|
| `MEXA SCALP Trade EA v1.02.mq5` | 2026-10-20 | Samusignal · main |
| `MEXA SCALP Trade EA v1.01.mq5` | 2026-10-18 | Samusignal · main |
| `MEXA SCALP Trade EA v1.00.mq5` | 2026-10-18 | Samusignal · main |

## Code header — `MEXA SCALP Trade EA v1.02.mq5`

```
//+------------------------------------------------------------------+
//|                                  MEXA SCALP Trade EA v1.02.mq5   |
//|                                  Ankush New Vision               |
//+------------------------------------------------------------------+
//  CHANGELOG
//  v1.02 (2026-10-20)  — 20-Oct demo result (57% win, avg win $16.7 vs loss $40.4) ke baad
//   - LOSS COOLDOWN: SL (loss) lagne ke baad 15 min koi nayi trade nahi
//     (08:18-08:42 me 5 loss lagataar, 01:36/01:38 ulti trade — ye rokne ke liye)
//   - TREND FILTER: M15 EMA 50 — price upar ho tabhi BUY, niche ho tabhi SELL (sideways whipsaw kam)
//   - BOOK RULE: candle-end book sirf tab jab price >= $1.5 favour me chala ho;
//     usse kam ho to trade chalne do (lock + TP + SL kaam karenge) — winners jaldi nahi katenge
//   - Teeno input se ON/OFF — Strategy Tester me har ek ka asar alag dekh sakte ho
//   - Dashboard: cooldown baaki time + trend direction
//  v1.01 (2026-10-18)
//   - PROFIT LOCK: price $1 favour me -> SL = entry + $0.50 (lock), phir har $0.10 aage
//     badhne par lock bhi $0.10 aage (1.10->0.60, 1.20->0.70 ...). Lock kabhi peeche nahi jaata.
//   - TP $5 / SL $2.5 (app ke saath same) — lot ab bhi 1% risk se (SL $2.5 ke hisaab se)
//   - Push: pehli baar lock lagne par + "LOCK HIT" close
//  v1.00 (2026-10-18)
//   - MEXA SCALP signal par AUTO TRADE (XAUUSD M1 ke liye banaya)
//   - Signal: EMA 9/21 crossover + RSI 14 filter
//       BUY  = EMA 9 upar cross + RSI 50..70
//       SELL = EMA 9 niche cross + RSI 30..50
//   - Entry Mode: CLOSE (candle close par pakka signal, default) / LIVE (cross hote hi)
//   - Lot = balance ka 1% risk (SL $2 ke hisaab se apne aap)
//   - TP $3 / SL $2 (price move) — order ke saath hi lag jaate hain
//   - EXIT RULE: har candle close hone se 5 sec pehle — profit me ho to BOOK,
//     loss me ho to rukna, TP ya SL tak wait (agli candle par phir check)
//   - Max spread $0.30, rollover time (23:55-00:10 server) me nayi trade nahi
//   - Ek waqt me sirf 1 trade (sirf apna magic number dekhta hai)
//   - Daily stop: aaj ka MEXA loss balance ka 3% → aaj nayi trade band
//   - Phone push: trade open, BOOK / TP / SL close, daily stop
//+------------------------------------------------------------------+
```
