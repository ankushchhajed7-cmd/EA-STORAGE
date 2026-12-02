# BTCGOLD EA

| | |
|---|---|
| Latest version | **v1.02** |
| Symbol | XAUUSD |
| Status | ⚪ |
| Code files | 3 (folder `code/`) |

## Strategy (short me)
BTC EA ka gold version (alag file, gold settings).

## Sab versions

| File | Date | Kahan se mila |
|---|---|---|
| `BTCGOLD EA v1.02.mq5` | 2026-10-28 | Samusignal · main |
| `BTCGOLD EA v1.01.mq5` | 2026-10-13 | Samusignal · main |
| `BTCGOLD EA v1.00.mq5` | 2026-10-13 | Samusignal · sirf branch / purani history |

## Code header — `BTCGOLD EA v1.02.mq5`

```
//+------------------------------------------------------------------+
//|                                          BTCGOLD EA v1.02.mq5    |
//|                     Ankush New Vision - Gold Smart Algo EA       |
//+------------------------------------------------------------------+
//| CHANGELOG                                                        |
//| v1.02 (28-Oct-2026) - BTC EA v1.18 ki FINAL Buster trailing,     |
//|   GOLD ke hisaab se (M30 ATR: BTC ~230, Gold ~7.5 => /30)        |
//|  - SL MAX $5 (Buster BTC 150 price => gold ~5)                   |
//|  - Trailing ON default; shuru $1.80, doori $1.60                 |
//|    (Buster BTC 55 / 50 price => gold 1.80 / 1.60)                |
//|  - Breakeven $1.80 par, SL = entry + $0.20                       |
//|  - Profit Lock default OFF (Buster me nahi hai)                  |
//|  - TP MAX $20, DAY LOSS $10, same-disha doori 3.0,               |
//|    ATR threshold 0.0008 (Buster jaisa 'dead market' filter)      |
//|  - Sab $ values 0.01 lot ke hisaab se: lot badhao to inhe bhi     |
//|    utne guna karo (0.10 lot = x10)                               |
//|  - Strategy code same (ZigZag swing scan, 72 ghante, stop orders) |
//| v1.01 (13-Oct-2026) - pending gayab hone ki jaanch / fix         |
//|  - Expiry 72 ghante hi hai; ab broker ki expiry date pehle padhi  |
//|    jaati hai, comment se aayi galat / kati date ignore            |
//|  - Restart pe sirf v1.11/v1.12 wale (bina '|') pending hat-te hain |
//|  - Har hataye gaye pending ka KAARAN Experts log me likha jaata   |
//|    hai (expiry / news park / day loss / mode OFF / restart)       |
//| v1.00 (13-Oct-2026) - GOLD (XAUUSD) ke liye, BTC EA v1.16 se bana |
//|  - Wahi swing scan strategy + neon dashboard                      |
//|  - Gold defaults (0.01 lot): SL $7, TP MIN $3, TP MAX $25,        |
//|    LOCK STEP $2, DAY LOSS $15, Breakeven $2.50 (+$0.30),          |
//|    Trailing doori $4                                              |
//|  - Entry buffer ab $ me (0.50) - XM / Exness dono pe same         |
//|  - Min same-disha doori 2, ATR threshold 0.0005, Magic 111334     |
//|  - Alag settings file, alag panel objects (BTC EA ke saath chale) |
//| Purani history: BTC EA v1.11 - v1.16                             |
//+------------------------------------------------------------------+
```
