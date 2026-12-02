# BTC Trailing Manager

| | |
|---|---|
| Latest version | **v1.03** |
| Symbol | BTCUSD |
| Status | 🔴 Test band — 28 Oct faisla: Buster ka apna trailing hi chalega |
| Code files | 4 (folder `code/`) |

## Strategy (short me)
Buster BTC ke saath alag chart par SHADOW mode — 4 trailing settings kagaz par chala kar best dhoondhna (zero risk).

## Sab versions

| File | Date | Kahan se mila |
|---|---|---|
| `BTC Trailing Manager v1.03.mq5` | 2026-10-24 | Samusignal · main |
| `BTC Trailing Manager v1.02.mq5` | 2026-10-22 | Samusignal · main |
| `BTC Trailing Manager v1.01.mq5` | 2026-10-17 | Samusignal · main |
| `BTC Trailing Manager v1.00.mq5` | 2026-10-17 | Samusignal · main |

## Code header — `BTC Trailing Manager v1.03.mq5`

```
//+------------------------------------------------------------------+
//|                                       BTC Trailing Manager v1.03  |
//|                                        Ankush New Vision          |
//|                                                                   |
//|  Buster BTC ("BTC Ea Tp Sl 1.23") me trailing ki setting nahi     |
//|  hai (sirf on/off). Ye EA usi account par ALAG chart par chalta   |
//|  hai.                                                             |
//|                                                                   |
//|  MODE = SHADOW (default, ZERO RISK):                              |
//|    Real SL ko bilkul nahi chhuta. Buster apne trailing ke saath   |
//|    waise hi chalta rahe (UseTrailingStop = true). Har naye Buster |
//|    trade par ye 4 trailing settings (A,B,C,D) "kagaz par" chalata |
//|    hai - har second price dekh kar virtual SL khiskata hai, aur   |
//|    real trade band hone ke baad bhi virtual trade tab tak follow  |
//|    karta hai jab tak uska virtual SL/TP na lage. Buster ka asli   |
//|    result bhi likhta hai. Investor Account Watcher v1.04 ye sab   |
//|    app tak bhejta hai -> Trailing tab me tulna.                   |
//|                                                                   |
//|  MODE = LIVE:                                                     |
//|    Upar wala shadow test chalta rahta hai, PLUS real SL ko "Live" |
//|    settings se khiskata hai. Tab Buster me UseTrailingStop=false. |
//|                                                                   |
//|  Kabhi naya trade nahi kholta, trade band nahi karta, TP nahi     |
//|  chhedta. LIVE me bhi SL sirf profit ki taraf, kabhi peeche nahi. |
//|                                                                   |
//|  Units: POINTS (Buster ke StopLoss jaisa). BTCUSD# par            |
//|  15000 points = 150 price = 0.01 lot par $1.50.                   |
//|                                                                   |
//|  CHANGELOG                                                        |
//|   v1.03 - Shadow test me 6vi setting F (HYBRID-C): breakeven      |
//|           5500 pts par SL = open+500, phir 20000 par trailing     |
//|           shuru, 15000 doori. (17-24 Oct: kai trade ~300 price    |
//|           (30000 pts) par palat jaate the, D/E ki trailing shuru  |
//|           hi nahi hoti thi; C +9.29 zyada bharosemand.)           |
//|   v1.02 - Shadow test me 5vi setting E (HYBRID): Buster jaisa    |
//|           jaldi breakeven (5500 pts par SL = open+500), phir D   |
//|           jaisi chaudi trailing (30000 par shuru, 20000 doori).  |
//|           Shadow line me "be"/"beLock" bhi. (17-22 Oct data:     |
//|           Buster +0.31, D +12.58 - par D chhote trade -1.50 me   |
//|           kho deta tha; E dono ka best try karta hai.)           |
//|   v1.01 - SHADOW mode (default) + ek saath 4 settings ka virtual  |
//|           test, Buster ka REAL result, MQL5\Files\IW_shadow_*.jsonl|
//|           panel me har setting ka kul $. LIVE mode = v1.00 jaisa. |
//|   v1.00 - Pehla build: TrailStart/Distance/Step + Break-even.     |
//+------------------------------------------------------------------+
```

## Build log (purani STATE.md files se)

### BTC Trailing Manager v1.01 (SHADOW test) + Investor Account Watcher v1.04 (17 Oct 2026)

- Doosra VPS band, is VPS par naye demo terminal ki jagah nahi → real 3099 par hi **zero-risk SHADOW test**.
- Manager v1.01 Mode=SHADOW (default): real SL nahi chhuta (Buster `UseTrailingStop = true` hi rahe). Har naye Buster trade (Magic 111111) ki 4 virtual copies: A 10000/8000, B 15000/12000, C 20000/15000, D 30000/20000 pts (start/doori), step 1000; virtual SL Buster ke initial SL se shuru; real band hone ke baad bhi virtual tab tak chalta hai jab tak virtual SL/TP na lage. Buster ka REAL result bhi. File: `MQL5\Files\IW_shadow_<acc>.jsonl`. Panel me har setting ka kul $.
- Mode=LIVE: shadow ke saath real SL bhi LIVE settings se (tab Buster me UseTrailingStop=false).
- Watcher v1.04 shadow lines trail.json me bhejta hai; app Trailing tab me "Shadow test — kaunsi setting best".
- Agla kadam: 10+ complete trades ke baad best setting ko LIVE settings me daal kar Mode=LIVE.

### BTC Trailing Manager v1.03 — set F hybrid-C (24 Oct 2026)

- **Shadow 17–24 Oct (15 trade):** Buster asli +4.89 (balance 55.62→60.51) · A +1.96 · B +0.84 · C +9.29 · D +11.72 (2 bade trade hata do to −2.99). E sirf 2 trade: Buster +4.58, D −0.86, E +1.20.
- Kai trade ~300 price (30000 pts) par palat jaate hain → D/E ki trailing shuru hi nahi hoti (23 Oct: peak 296.6, D −2.01, E +0.05, Buster +2.34). C zyada bharosemand.
- **Naya set F (hybrid-C):** BE 5500 pts par SL = open+500, phir 20000 par trailing shuru, 15000 doori. Shadow me ab 6 sets (A–F). Real par zero risk (Mode=SHADOW).
- Faisla: abhi LIVE nahi; ~1 hafta aur (E/F ke 10+ trade), phir winner LIVE.

### BTC Trailing Manager v1.00 + Investor Account Watcher v1.03 (17 Oct 2026)

- **Problem (Ankush):** Buster BTC ("BTC Ea Tp Sl 1.23", sirf .ex5) me trailing ka sirf on/off hai; loss fix ~$1.50 (SL 15000 pts, 0.01 lot) par profit bahut chhota aata hai.
- **Hal:** `BTC Trailing Manager v1.00` — alag chart par chalta hai, Buster ke trades (Magic, default 111111) ka SL aapki settings se khiskata hai: TrailStart 15000 / TrailDistance 12000 / TrailStep 1000 points, optional Break-even. Naya trade nahi kholta, TP nahi chhedta, SL kabhi peeche nahi. **Buster me UseTrailingStop = false rakhna zaroori.**
- Defaults sirf shuruaat hain — Investor Watch app ke Trailing tab (watcher v1.03) ke data se tune karenge.
- **Investor Account Watcher** (repo INVESTOR-ID): v1.00 positions+history → v1.01 401 fix (token file) → v1.02 pending orders + order history → v1.03 trailing tracker (1 sec scan, SL move events, peak vs close give-back, exit reason; `data/<acc>/trail.json`).
- Apna clone `BTC EA v1.17` me trailing settings pehle se hain (InpTPMin $, InpTrailDist $, InpTrailing default OFF).

### BTC Trailing Manager v1.02 — set E hybrid (22 Oct 2026)

- **Shadow nateeja 17–22 Oct (13 trade, 0.01):** Buster asli +0.31 · A −2.14 · B −2.46 · C +6.59 · **D 30000/20000 +12.58** (2 bade trade +7.47/+7.24 se; chhote trade D me −1.50).
- **Buster ka chhupa trailing:** ~5000–6000 pts profit par SL ≈ open+5, phir ~5000 pts peeche (peak ka ~53% hi rakhta) → isliye profit chhota.
- **Naya set E (hybrid):** BE 5500 pts par SL = open+500, phir 30000 par trailing shuru, 20000 doori. Shadow me ab 5 sets (A–E). Real par abhi bhi zero risk (Mode=SHADOW).
- Agla kadam: ~1 hafta E vs D vs Buster → winner LIVE.

### ✅ FINAL FAISLA — Buster trailing test band (28 Oct 2026)

- **Shadow 17–27 Oct, 22 trade (0.01):** Buster asli **+10.39** (19/22 jeet, max DD −2.16, 2 best hata ke +5.81) · A +7.80 · B +4.96 · C +11.07 (max DD −5.51, 2 best hata ke +2.87) · D +2.10 (max DD −11.97). E (9 trade) +3.39 vs Buster +10.08; F (7 trade) +4.66 vs Buster +5.50.
- **Faisla:** Buster ka **apna trailing hi rakho** (`UseTrailingStop = true`). C ka +0.68 ka fark 22 trade par na ke barabar, aur uska DD 2.5 guna. Chaudi trailing (D/E) me jeet ka % gir jaata hai. Trailing Manager LIVE **nahi** hoga; shadow test band. Balance 55.62 → 66.01 (~10 din).
- Buster ka rule (data se): ~5000–6000 pts profit par SL ≈ open+5, phir ~5000 pts peeche. Apne `BTC EA` clone me same chahiye to (money-based inputs, lot ke hisaab se): 0.01 lot par InpBETrigger 0.55, InpBEPlus 0.05, InpTPMin 0.55, InpTrailing true, InpTrailDist 0.50 (0.10 lot par sab 10 guna).
- `BTC Trailing Manager v1.03` file rakhi hai (future test ke liye), chart se hata do.
- **BTC EA v1.18** (28 Oct): ye final trailing default me — Trailing ON, TPMin (shuru) $0.55, TrailDist $0.50, Breakeven $0.55 par entry+$0.05, Profit Lock OFF (Buster me nahi; jaldi kaat-ta). Sab $ 0.01 lot ke liye; lot badhao to $ bhi utne guna.
- **BTCGOLD EA v1.02** (28 Oct): BTC EA v1.18 wali FINAL Buster trailing gold par. Code same (ZigZag swing scan, stop orders, 72 ghante), sirf defaults gold ke hisaab se — M30 ATR BTC ~230 / gold ~7.5 (≈ ÷30): SL MAX $5, Trailing ON shuru $1.80 doori $1.60, Breakeven $1.80 par entry+$0.20, Profit Lock OFF, TP MAX $20, DAY LOSS $10, same-disha doori 3.0, ATR threshold 0.0008. Magic 111334 (v1.01 wala) — v1.01 chart se hata kar v1.02 lagao. Sab $ 0.01 lot ke liye; lot badhao to $ bhi utne guna. Pehle DEMO par 1 hafta.
