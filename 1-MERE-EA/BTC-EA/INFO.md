# BTC EA (Buster BTC clone)

| | |
|---|---|
| Latest version | **v1.18** |
| Symbol | BTCUSD (M30) |
| Status | ⚪ v1.18 final trailing ke saath (28 Oct) |
| Code files | 8 (folder `code/`) |

## Strategy (short me)
Khareede hue 'Buster BTC v1.23' ka apna clone — ZigZag high/low par stop pendings, trailing; Chento-style neon dashboard. Pending fill hone par baaki pending rehte hain (Buster jaisa).

## Sab versions

| File | Date | Kahan se mila |
|---|---|---|
| `BTC EA v1.18.mq5` | 2026-10-28 | Samusignal · main |
| `BTC EA v1.17.mq5` | 2026-10-13 | Samusignal · main |
| `BTC EA v1.16.mq5` | 2026-10-13 | Samusignal · sirf branch / purani history |
| `BTC EA v1.15.mq5` | 2026-10-12 | Samusignal · sirf branch / purani history |
| `BTC EA v1.14.mq5` | 2026-10-12 | Samusignal · sirf branch / purani history |
| `BTC EA v1.13.mq5` | 2026-10-12 | Samusignal · sirf branch / purani history |
| `BTC EA v1.12.mq5` | 2026-10-12 | Samusignal · sirf branch / purani history |
| `BTC EA v1.11.mq5` | 2026-10-12 | Samusignal · sirf branch / purani history |

## Code header — `BTC EA v1.18.mq5`

```
//+------------------------------------------------------------------+
//|                                               BTC EA v1.18.mq5   |
//|                          Ankush New Vision - BTC Smart Algo EA   |
//+------------------------------------------------------------------+
//| CHANGELOG                                                        |
//| v1.18 (28-Oct-2026) - FINAL trailing = Buster jaisa (22 trade    |
//|   shadow test, real 3099: Buster ka apna trailing +10.39,        |
//|   19/22 jeet, sabse kam DD - chaudi trailing C/D/E/F peeche)     |
//|  - Trailing ON default; shuru $0.55, doori $0.50 (0.01 lot par   |
//|    = 55 / 50 price, Buster ~5500 / 5000 points)                  |
//|  - Breakeven $0.55 par, SL = entry + $0.05 (Buster ~open+5)      |
//|  - Profit Lock (keep %) default OFF - Buster me nahi hai, aur ye  |
//|    trailing se pehle trade kaat deta                             |
//|  - Sab $ values 0.01 lot ke hisaab se: lot badhao to inhe bhi     |
//|    utne guna karo (0.10 lot = x10)                               |
//| v1.17 (13-Oct-2026) - pending gayab hone ki jaanch / fix         |
//|  - Expiry 72 ghante hi hai; ab broker ki expiry date pehle padhi  |
//|    jaati hai, comment se aayi galat / kati date ignore            |
//|  - Restart pe sirf v1.11/v1.12 wale (bina '|') pending hat-te hain |
//|  - Har hataye gaye pending ka KAARAN Experts log me likha jaata   |
//|    hai (expiry / news park / day loss / mode OFF / restart)       |
//| v1.16 (13-Oct-2026) - FIX: v1.13-v1.15 trade nahi le rahe the     |
//|  - Swing ko sirf 1 candle ka mauka milta tha; us waqt ADX / EMA /  |
//|    news ruka to swing hamesha ke liye chhoot jaata tha            |
//|  - Ab Buster jaisa SCAN: har candle pe pichhle 72 ghante ke        |
//|    un-toote swings dekhta hai; jis swing pe order nahi laga uspe  |
//|    1 pending (ek candle me max 1)                                 |
//|  - EMA disha filter default OFF (Buster me nahi hai)              |
//|  - Panel footer + Experts log me har candle ka scan result        |
//|  - Expiry date broker na le to GTC se dobara try                  |
//|  - Purane version ke pending start pe hat-te hain (scan dobara    |
//|    sahi swing pe lagata hai)                                      |
//| v1.15 (12-Oct-2026) - chhote account ($50-100) ke liye defaults   |
//|  - DAY LOSS $3, Max trades 4, Max pending har side 2, Panel 1.4   |
//| v1.14 (12-Oct-2026)                                              |
//|  - Buster jaisa: ek pending bharne par baaki pending wahi rehte   |
//|    hain (delete / park nahi hote)                                 |
//|  - Max khule trades default 0 (off); ON karne par sirf NAYE       |
//|    pending rukte hain, purane nahi hat-te                         |
//| v1.13 (12-Oct-2026) - Buster ke real account jaisa timing        |
//|  - Har NAYE swing pe sirf 1 pending (candle khulte hi), ek saath  |
//|    3 nahi. Purane pending 72 ghante tak rehte hain (Buster jaisa) |
//|  - Max khule trades poore hone par baaki pending 'park' hote hain |
//|    aur trade band hone par wapas lag jaate hain                   |
//|  - ADX / EMA badalne par purane pending nahi hat-te              |
//|  - Gap default 0 (off) - naye swing khud ghanton ka gap dete hain |
//|  - LOT / SL / TP badalne par pending nayi value se dobara lagte   |
//| v1.12 (12-Oct-2026)                                              |
//|  - Ek saath sirf 1 khula trade (Max khule trades input)          |
//|  - Trade khulte hi baaki pending turant hat jaate hain           |
//|  - Pichhle trade ke baad 120 min gap, phir hi naya trade         |
//|  - Panel footer me 'agla trade kab' dikhta hai                   |
//|  - Settings file ka naam version se alag (aage upgrade pe yaad)  |
//| v1.11 (12-Oct-2026) - pehla build                                |
//|  - Buster BTC jaisi ZigZag swing strategy, apna source code      |
//|  - Loss fix: SL max $ | Profit control: Breakeven, Profit Lock   |
//|    (step $ / keep %), Trailing $, TP max $                       |
//|  - TREND mode (Stop / Market breakout), RANGE mode (Limit /      |
//|    Market fade) - ADX se tay hota hai abhi kaunsa market hai     |
//|  - News filter (MT5 calendar, high impact), Day loss $ seema     |
//|  - Dark neon dashboard (Comment ki jagah): IST ghadi, SET,       |
//|    minimize patti, settings edit + ENTER, ON/OFF toggles,        |
//|    summary, tiles; settings file me save = restart ke baad yaad  |
//|  - REAL account pe har badlav se pehle Confirm popup             |
//+------------------------------------------------------------------+
```

## Build log (purani STATE.md files se)

### ✅ FINAL FAISLA — Buster trailing test band (28 Oct 2026)

- **Shadow 17–27 Oct, 22 trade (0.01):** Buster asli **+10.39** (19/22 jeet, max DD −2.16, 2 best hata ke +5.81) · A +7.80 · B +4.96 · C +11.07 (max DD −5.51, 2 best hata ke +2.87) · D +2.10 (max DD −11.97). E (9 trade) +3.39 vs Buster +10.08; F (7 trade) +4.66 vs Buster +5.50.
- **Faisla:** Buster ka **apna trailing hi rakho** (`UseTrailingStop = true`). C ka +0.68 ka fark 22 trade par na ke barabar, aur uska DD 2.5 guna. Chaudi trailing (D/E) me jeet ka % gir jaata hai. Trailing Manager LIVE **nahi** hoga; shadow test band. Balance 55.62 → 66.01 (~10 din).
- Buster ka rule (data se): ~5000–6000 pts profit par SL ≈ open+5, phir ~5000 pts peeche. Apne `BTC EA` clone me same chahiye to (money-based inputs, lot ke hisaab se): 0.01 lot par InpBETrigger 0.55, InpBEPlus 0.05, InpTPMin 0.55, InpTrailing true, InpTrailDist 0.50 (0.10 lot par sab 10 guna).
- `BTC Trailing Manager v1.03` file rakhi hai (future test ke liye), chart se hata do.
- **BTC EA v1.18** (28 Oct): ye final trailing default me — Trailing ON, TPMin (shuru) $0.55, TrailDist $0.50, Breakeven $0.55 par entry+$0.05, Profit Lock OFF (Buster me nahi; jaldi kaat-ta). Sab $ 0.01 lot ke liye; lot badhao to $ bhi utne guna.
- **BTCGOLD EA v1.02** (28 Oct): BTC EA v1.18 wali FINAL Buster trailing gold par. Code same (ZigZag swing scan, stop orders, 72 ghante), sirf defaults gold ke hisaab se — M30 ATR BTC ~230 / gold ~7.5 (≈ ÷30): SL MAX $5, Trailing ON shuru $1.80 doori $1.60, Breakeven $1.80 par entry+$0.20, Profit Lock OFF, TP MAX $20, DAY LOSS $10, same-disha doori 3.0, ATR threshold 0.0008. Magic 111334 (v1.01 wala) — v1.01 chart se hata kar v1.02 lagao. Sab $ 0.01 lot ke liye; lot badhao to $ bhi utne guna. Pehle DEMO par 1 hafta.
