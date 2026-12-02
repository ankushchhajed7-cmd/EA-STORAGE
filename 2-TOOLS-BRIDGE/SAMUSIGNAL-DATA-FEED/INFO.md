# SamuSignal Data Feed

| | |
|---|---|
| Latest version | **v1.01** |
| Symbol | — |
| Status | 🟢 |
| Code files | 2 (folder `code/`) |

## Strategy (short me)
VPS se candle data app ko bhejta hai (TwelveData ki jagah).

## Sab versions

| File | Date | Kahan se mila |
|---|---|---|
| `SamuSignal Data Feed v1.01.mq5` | 2026-11-14 | Samusignal · main |
| `SamuSignal Data Feed v1.0.mq5` | 2026-10-27 | Samusignal · main |

## Code header — `SamuSignal Data Feed v1.01.mq5`

```
//+------------------------------------------------------------------+
//|                              SamuSignal Data Feed v1.01.mq5        |
//|  v1.01: nayi candle KISI BHI pair pe band ho to turant bhejta hai |
//|         (pehle sirf EURUSD dekhta tha - weekend pe BTC 5 min late).|
//|  MT5 (broker) ka bhaav -> Firebase /feed  ->  SamuSignal app +     |
//|  Auto Alert robot. TwelveData ki jagah broker ka EXACT data,       |
//|  koi credit nahi.                                                  |
//|                                                                    |
//|  Kya likhta hai (Firebase, FirebaseURL wahi jo PERSONAL FX me):    |
//|   /feed/meta              {at, off, acct, ver, n}  (har LiveSec)   |
//|   /feed/live/<SYM>        {b, a, sp, t, f:{1min,5min,15min,1h,1day}}|
//|                           f = abhi bann rahi candle [t,o,h,l,c]    |
//|   /feed/bars/<tf>/<SYM>   "t,o,h,l,c;t,o,h,l,c;..." band candles   |
//|                           (aakhri Bars_N, purani pehle). tf =       |
//|                           1min / 5min / 15min / 1h. Nayi candle     |
//|                           band hote hi + har ResendMin min.         |
//|   t = UTC seconds. SYM = broker suffix ke bina (EURUSDm -> EURUSD). |
//|                                                                    |
//|  Lagana: VPS pe kisi bhi EK chart pe (demo account theek hai).     |
//|  MT5 > Tools > Options > Expert Advisors > Allow WebRequest me      |
//|  Firebase URL (PERSONAL FX wala hi) pehle se hona chahiye.         |
//|  Trade KUCH NAHI karta.                                            |
//+------------------------------------------------------------------+
```

## Build log (purani STATE.md files se)

### SamuSignal Data Feed v1.01 — nayi candle kisi bhi pair pe (14 Nov 2026)
- Bug (user: Candle page 4 min se same, BTCUSD Shanivar): v1.0 nayi band candle sirf pehle symbol (EURUSD) ke `iTime(...,1)` se pehchanta tha. Weekend pe EURUSD band -> 1min bars sirf `ResendMin` (5 min) me ek baar.
- Fix: har TF ke liye saare symbols ki aakhri band candle ka sabse naya time — koi bhi pair (jaise BTC) nayi candle band kare to turant (1.5 sec ruk kar) bhejo. Baaki sab v1.0 jaisa; meta ver "1.01".
- VPS: chart par v1.0 hata kar v1.01 lagana (inputs wahi). Compile yahan nahi hota — VPS Helper card dekhna.
