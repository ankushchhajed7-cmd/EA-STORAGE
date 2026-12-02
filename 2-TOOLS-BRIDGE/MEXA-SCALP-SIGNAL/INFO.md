# MEXA SCALP Signal EA

| | |
|---|---|
| Latest version | **v1.00** |
| Symbol | Forex |
| Status | ⚪ |
| Code files | 2 (folder `code/`) |

## Strategy (short me)
MEXA SCALP app ke liye signal data bhejne wala EA.

## Sab versions

| File | Date | Kahan se mila |
|---|---|---|
| `MEXA SCALP Signal v1.00.mq5` | 2026-10-18 | MEXA-SCALP · main |
| `MEXA SCALP Signal EA v1.00.mq5` | 2026-10-18 | MEXA-SCALP · main |

## Code header — `MEXA SCALP Signal v1.00.mq5`

```
//+------------------------------------------------------------------+
//|                                   MEXA SCALP Signal v1.00.mq5    |
//|                                   Ankush New Vision              |
//+------------------------------------------------------------------+
//  CHANGELOG
//  v1.00 (2026-10-18)
//   - MEXA SCALP app wala same signal: EMA 9/21 crossover + RSI 14 filter
//     BUY  = EMA fast upar cross + RSI 50..70
//     SELL = EMA fast niche cross + RSI 30..50
//   - Sirf CLOSED candle par signal (repaint nahi)
//   - Phone par PUSH notification (MT5 app) — phone lock ho tab bhi
//   - Popup Alert + sound, chart par BUY/SELL arrows + dono EMA lines
//   - Message me TP/SL price (app jaisa: Gold TP $3, SL $2)
//   - Lagate hi 1 test push (timeframe badalne par dobara nahi)
//   - Koi trade NAHI karta — sirf signal
//+------------------------------------------------------------------+
```
