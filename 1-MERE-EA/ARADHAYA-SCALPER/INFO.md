# ARADHAYA SCALPER

| | |
|---|---|
| Latest version | **v2.05** |
| Symbol | XAUUSD (cent account) |
| Status | 🟡 VPS par (v2.04 main par; v2.05 sirf branch par) |
| Code files | 7 (folder `code/`) |

## Strategy (short me)
FXMIND SCALPANDO (MT4 martingale) ke ideas se safe-mode gold scalper. v2.x = multi-engine (Trend/Range/Chop) + shared exit; asal me sirf Range engine (E2) faydemand nikla.

## Zaroori baatein
- Settings: cent 20000/30000, M5, lot 0.01 per 2000 balance, Group SL 20% (v2.05 preset SL20), daily target ~0.80–1%.
- Backtest simulator me ek galti mili thi (fill candle ke extreme par) — sahi test me sirf E2 engine plus me.

## Claude chats
- https://claude.ai/chat/dfe6fba1-690c-4c8e-8840-35a37cc1f68f

## Sab versions

| File | Date | Kahan se mila |
|---|---|---|
| `ARADHAYA SCALPER v2.05.mq5` | 2026-10-24 | Samusignal · sirf branch / purani history |
| `ARADHAYA SCALPER v2.04.mq5` | 2026-10-24 | Samusignal · main |
| `ARADHAYA SCALPER v2.03.mq5` | 2026-10-24 | Samusignal · main |
| `ARADHAYA SCALPER v2.02.mq5` | 2026-10-24 | Samusignal · main |
| `ARADHAYA SCALPER v2.01.mq5` | 2026-10-24 | Samusignal · main |
| `ARADHAYA SCALPER v2.00.mq5` | 2026-10-24 | Samusignal · main |
| `ARADHAYA SCALPER v1.00.mq5` | 2026-10-24 | Samusignal · main |

## Code header — `ARADHAYA SCALPER v2.05.mq5`

```
//+------------------------------------------------------------------+
//|                                   ARADHAYA SCALPER v2.05.mq5     |
//|          Ankush New Vision - Multi-Engine Safe Gold Scalper      |
//+------------------------------------------------------------------+
//| CHANGELOG                                                        |
//| v2.05 (24-Oct-2026) - NAYA DEFAULT PRESET "SL20" (Ankush ka      |
//|  faisla): sirf E2, 2 level, TP 4.5, EMA veto ON, 2000 par 0.01   |
//|  (30000 = 0.15), Group SL 20%, din ka loss 20%, emergency SL 25%. |
//|  M1 test @30000: +45.8% / DD 15.8% / SL 0 baar (spread 0.35:     |
//|  +44.7% / 16.0%). Dhyaan: SL laga to ek jhatke me ~20%.           |
//|  DD10 / DD15 / DD20 / CUSTOM preset pehle jaise maujood.          |
//| v2.04 (24-Oct-2026) - E2 EMA SLOPE VETO (Replit ka idea, M1 test |
//|  me pass): M15 EMA50 pichle 1 ghante me ATR(M5) x 0.5 se zyada   |
//|  khiska (market ek taraf bhaag raha) to E2 range entry nahi.     |
//|  DD10 @30000: +27.9% / DD 8.6% -> +29.0% / DD 7.9% (spread 0.35  |
//|  par bhi +28.5% / 7.9%). Input se ON/OFF, default ON.             |
//|  Baaki sab v2.03 jaisa                                            |
//| v2.03 (24-Oct-2026) - PRESET input (M1 data par 6 mahine ka      |
//|  sahi backtest, 30000 balance). Sirf E2 Range engine lagataar     |
//|  profit me raha; E1 / E4 / 4-level grid loss me. Isliye:          |
//|   DD10 (DEFAULT): sirf E2, 2 level, TP 4.5, 4000 par 0.01,        |
//|         Group SL 8%   -> +27.9%, DD 8.6%, SL 0 baar               |
//|   DD15: sirf E2, 1 trade (grid nahi), TP 4.5, 1000 par 0.01,      |
//|         Group SL 16%, emergency 20% -> +58.6%, DD 15.6% (khatra)  |
//|   DD20: sirf E2, 2 level, TP 3.0, 2000 par 0.01, Group SL 16%,    |
//|         emergency 20% -> +39.9%, DD 18.7%                         |
//|   CUSTOM: neeche ke sab input khud (v2.02 jaisa)                  |
//|  Preset chuna to engine / TP / level / lot / SL wale input        |
//|  ignore hote hain. Panel par preset ka naam dikhta hai.           |
//|  Trading niyam (regime, grid, group exit, filter) v2.02 jaise     |
//| v2.02 (24-Oct-2026) - AUTO lot: har 4000 balance par 0.01        |
//|  (30000 = 0.07, 50000 = 0.12). 6 mahine ke re-test me 30000 par  |
//|  3000 wale se DD 19-21% -> 12-14%, Group SL 8 -> 5 baar, profit   |
//|  barabar ya zyada. Lot limit / group target pehle lot ke saath    |
//|  apne aap. Baaki sab v2.01 jaisa                                  |
//| v2.01 (24-Oct-2026) - Ankush ki setting + 6 mahine ka re-test:   |
//|  - AUTO lot: har 3000 balance par 0.01 (20000 = 0.06,            |
//|    50000 = 0.16)                                                  |
//|  - Din ka target 1% -> 0.80%                                      |
//|  - Group SL 10% -> 8%, din ka loss limit 10% -> 8% (re-test me    |
//|    DD 15% -> 11-12%, profit lagbhag same)                         |
//|  - Group target ab pehle lot ke hisaab se: pehla lot x $4.0 move  |
//|    (20000 / 0.06 lot = 24 USC). Pehle balance ka 0.2% tha - chhote|
//|    lot par der lagti thi                                          |
//|  - Lot limit ab apne aap: kul = pehla lot x 15, net = pehla lot   |
//|    x 6 (20000 = 0.90 / 0.36, 50000 = 2.40 / 0.96). Balance badle  |
//|    to hath se kuch nahi badalna                                   |
//|  Trading niyam (engine, regime, grid, TP) v2.00 jaise hi          |
//| v2.00 (24-Oct-2026) - MULTI ENGINE + MANAGER (6 mahine ke M5     |
//|  backtest me sabse achha setup "L2" - usi ke niyam).             |
//|  ENGINES (har engine ka alag magic, alag basket):                 |
//|   E1 Trend   : sirf TREND regime. M15 EMA50/200 + M5 candle +     |
//|                RSI. MARKET order. Max 4 level, TP avg + 1.50      |
//|   E2 Range   : sirf RANGE regime. Bollinger(20,2) neeche BUY      |
//|                LIMIT, upar SELL LIMIT (OCO, 2 candle). Max 4,     |
//|                TP avg + 1.50                                      |
//|   E3 Breakout: (DEFAULT OFF - backtest me kamzor) 1 ghante ka     |
//|                High/Low + 0.2 ATR par BUY/SELL STOP (OCO)         |
//|   E4 Chop    : RANGE/MIXED regime. 1 ghante ka box (1-4 ATR):     |
//|                neeche BUY LIMIT, upar SELL LIMIT (OCO, 2 candle). |
//|                Max 3 level, TP avg + 0.75                         |
//|  GRID (sab engine): gap = ATR x1.5 (min $3, max $10), har level  |
//|   x1.2. Lot L1-L2 same, phir x1.3. Ek candle me ek hi add.        |
//|   Level 4+ = TP avg + 0.30 (jaldi bahar).                         |
//|  MANAGER:                                                         |
//|   Regime  : M15 ADX(14) >= 25 aur CHOP(14) < 50 = TREND,          |
//|             ADX < 20 aur CHOP > 55 = RANGE, baaki MIXED.          |
//|             Regime badla -> galat engine ke pending cancel.       |
//|   Group exit: is cycle ka BANK (band hue trades) + sab engine ki  |
//|             floating >= balance ka 0.2% -> SAB band (pending bhi).|
//|   Exposure: kul lot (khule + pending) max 1.50, BUY-SELL farq     |
//|             max 0.60.                                             |
//|   Group SL: sab ki floating = -10% balance -> sab band, aaj band. |
//|   Din     : 1% target -> sab band, kal tak band. Loss limit 10%.  |
//|   Server  : har trade / pending me EMERGENCY SL (basket ka 15%)   |
//|             - VPS band ho tab bhi bachav. Asli 10% EA dekhta hai. |
//|  FILTERS: spread 0.50, ATR 8 (E1/E2), MT5 news USD high +-30 min, |
//|   IST 02:30-05:30, Shukra 23:00 -> Somvar 06:00 IST entry nahi,   |
//|   Shanivar 02:00 IST sab band. News / time / pause par pending    |
//|   orders turant cancel.                                           |
// … (aage file me)
```

## Build log (purani STATE.md files se)

### ARADHAYA SCALPER v2.05 — default preset SL20 (24 Oct 2026)

- **Test (M1, 30000, v2.04 niyam + EMA veto):** 2000 par 0.01 + SL 8% → +7.9% / DD 25.7% / 5 SL (July −18.5%). Wahi 2000 + **Group SL 20%** → **+45.8% / DD 15.8% / SL 0** (spread 0.35: +44.7% / 16.0%). 4000 + SL 20% = DD10 jaisa (+29.0% / 7.9%).
- **Faisla (Ankush):** 2000 par 0.01 + SL 20%, baaki sab same. Naya preset **SL20 = default**: E2 only, 2 level, TP 4.5, EMA veto, AutoPer 2000, Group SL 20%, din loss 20%, emergency 25%.
- Dhyaan: in 6 mahine me floating max ~16% gaya; SL laga to ek jhatke me ~20% (30000 par ~6000). Demo 2–4 hafta pehle.

### ARADHAYA SCALPER v2.04 — E2 EMA slope veto (24 Oct 2026)

- **Replit agent se idea liya** ("Forex Scalping Signals" app — usme live signal asal me nahi bante, demo values hain). 4 idea M1 data par DD10 ke saath test (30000):
  - ATR min 2.5: +26.8% / DD 8.7% ❌ · trend me averaging band: koi farq nahi · band ke andar close par market entry: +2.1% / DD 13.8% ❌
  - **EMA slope veto** (M15 EMA50 ka 1 ghante ka move > ATR(M5) × 0.5 → E2 entry nahi): **+29.0% / DD 7.9%** (spread 0.35: +28.5% / 7.9%) ✅
- **Faisla (Ankush):** veto jodo. Input `InpE2SlopeVeto` (default ON), `InpE2SlopeMax` 0.5. Baaki sab v2.03 jaisa.

### ARADHAYA SCALPER v2.03 — PRESET DD10 / DD15 / DD20 (24 Oct 2026)

- **⚠️ Simulator ki galti mili:** pehle wale backtest me TP candle ke high/low par band ho raha tha aur grid add candle ke sabse achhe price par → v2.00–v2.02 ke saare % (+181%, +90% ...) **galat / bahut zyada** the. Theek karke M5 aur M1 dono par: v1.00, v2.00 (3 engine), v2.02 default **sab loss me**.
- **Naya sahi test:** Twelve Data XAUUSD **M1** (21 Apr – 23 Oct 2026, 2.68 lakh candle), har M5 candle ke andar M1 ki chaal, TP / add asli price par, 30000 balance, spread 0.25 aur 0.35. 60+ setup.
- **Nateeja:** sirf **E2 Range** lagataar profit me (2 level par TP 1.5 / 3 / 4.5 teeno plus, SL 0). E1 2-level thoda plus, E4 aur 3 engine saath loss, 4-level grid lagbhag har jagah loss.
- **Preset (30000, spread 0.25):**
  - **DD10 (default):** sirf E2, 2 level, TP 4.5, 4000 par 0.01, Group SL 8% → +27.9%, DD 8.6%, SL 0, 498 trade, 95% din plus, bura din −980.
  - **DD15:** sirf E2, 1 trade, TP 4.5, 1000 par 0.01, Group SL 16%, emergency 20% → +58.6%, DD 15.6% (1333 par DD 19% bhi aaya — khatra).
  - **DD20:** sirf E2, 2 level, TP 3.0, 2000 par 0.01, Group SL 16%, emergency 20% → +39.9%, DD 18.7%.
- Asli raftaar ~0.3–0.6% roz (0.8% target kam din pura). Sample chhota (1 engine, 6 mahine).
- **Baaki:** MT5 Strategy Tester (real ticks) me DD10 chala kar milaan · demo 2 hafta.

### ARADHAYA SCALPER v2.02 — 4000 par 0.01 lot (24 Oct 2026)

- **30000 balance par 6 mahine (v2.01, 3000 par 0.01):** +79% / +90% (spread 0.25 / 0.35), DD 19–21%, Group SL 8 baar, 92% din profit, sabse bura din −2,919 (~9%), August −7.1%.
- **Wahi test 4000 par 0.01:** +92% / +105%, **DD 12–14%, SL 5 baar**. 20000 par bhi DD 13.5% (3000 wale me 21%). Isliye v2.02 default 4000.
- Lot: 30000 = 0.07, 50000 = 0.12. Baaki sab v2.01 jaisa (din 0.8%, Group SL 8%, group target pehla lot × $4, lot limit × 15 / × 6).
- Dhyaan: bar-level simulation, settings ke chhote badlav par nateeja kaafi badalta hai. Tester (real ticks) + demo pehle.

### ARADHAYA SCALPER v2.01 — 3000 par 0.01 lot, din 0.80% (24 Oct 2026)

- **Ankush ki setting:** AUTO lot har 3000 balance par 0.01 (20000 = 0.06, 50000 = 0.16) · din ka target 0.80%.
- **Re-test (wahi 6 mahine, 0.06 lot):** purane 0.2% group target / 10% SL ke saath DD 14.6–15.4%, chhote lot par group target der se aata tha. Group target = pehla lot × $4 move (0.12% @20000) + Group SL 8% → **+86–89%, DD 11–12%, 6 SL** (spread 0.25/0.35). Isliye v2.01 me yahi default.
- **Badlav:** AutoPerBalance 3000 · DailyTarget 0.8% · GroupSL 8% · DailyLoss 8% · GroupTargetMove 4.0 (pehla lot × $4) · lot limit apne aap: kul = pehla lot × 15, net = × 6. Engine / regime / grid / TP v2.00 jaise.
- Dhyaan: simulation approximate; Strategy Tester (real ticks) + demo pehle.

### ARADHAYA SCALPER v2.00 — multi engine + manager (24 Oct 2026)

- **Ankush ka idea:** ek account par alag-alag strategy, exit ek saath (averaging / group net). Chop ka khatra bhi cover ho.
- **6 mahine ka M5 backtest** (Twelve Data XAUUSD, 20 Apr – 23 Oct 2026, 38,256 candle, apna bar-level simulator, cent 20000, lot 0.10, spread 0.25/0.35):
  - v1.00 (sirf trend, 6 level): **+3.6%, DD 39%, 13 basket SL** → v1.00 LIVE par nahi.
  - Sirf trend + regime: +81% / DD 16% / 4 SL. Sirf chop (regime ke saath): +120% / 4 SL; bina regime +7% / 11 SL.
  - Trend + Range + Chop bina group exit: +39% / DD 43%. **Group exit ke saath ("L2"): +181% / DD 11% / 4 SL** (0.35 spread: +153% / DD 12.5%).
  - Breakout (E3) jodne se nateeja bigda → v2.00 me default OFF.
  - Dhyaan: approximate simulation + ~20 setup me se best chuna (overfit ho sakta hai). Asli faisla MT5 Strategy Tester (real ticks) + demo.
- **v2.00 = L2 ke niyam:** E1 Trend (sirf TREND, market, 4 lvl, TP 1.5) · E2 Range (sirf RANGE, Bollinger limit OCO, 4 lvl, TP 1.5) · E4 Chop (RANGE/MIXED, 1 ghante ka box limit OCO, 3 lvl, TP 0.75) · E3 Breakout OFF.
- **Manager:** regime M15 ADX(14)/CHOP(14) (25/50 trend, 20/55 range) · group exit bank + floating ≥ 0.2% balance → sab band · kul lot 1.50 / net 0.60 (pending bhi gine) · group SL 10% → sab band + aaj band · din 1% target / 10% loss · server emergency SL 15% har basket.
- **Order type:** E1 market, E2/E4 limit, E3 stop, grid add market, exit market. News / time / pause / regime badle → pending cancel.
- **Magic:** 24102611 (E1), 24102612 (E2), 24102613 (E3), 24102614 (E4).
- **Baaki:** VPS compile check · Strategy Tester real ticks 3–6 mahine · demo 2 hafta · phir Smart Recovery (v2.0x) aur E3 dobara test.

### ARADHAYA SCALPER v1.00 — naya safe mode scalper (24 Oct 2026)

- **Kahan se idea:** FXMIND SCALPANDO (MT4, 3 engine martingale, x1.55, $2 gap, koi SL nahi, news filter naqli). Usme se sirf "chhota TP + basket average par sab band" liya; baaki khatarnak hissa hata diya.
- **Ankush ke saath tay (Discuss):** Cent account 20000 · XAUUSD **M5** · Basket SL **10%** · Din ka target **1% default ON** · naam ARADHAYA SCALPER.
- **Entry:** M15 EMA50/EMA200 + close EMA50 ke paar = trend; M5 pichli candle trend ki taraf; RSI(14) BUY 50–70 / SELL 30–50. Ek samay ek hi basket, sirf nayi M5 candle par.
- **Filter:** spread > 0.50 nahi · M5 ATR > 8 nahi · MT5 calendar USD high impact ±30 min · IST 02:30–05:30 nahi · Shukra 23:00 → Somvar 06:00 IST nahi · Shanivar 02:00 IST basket band.
- **Grid:** max 6 level · gap = ATR×1.5 (min $3, max $10), har level ×1.2 · lot L1–L2 same, phir ×1.3 · max lot 0.50 · AUTO lot har 2000 balance = 0.01 (20000 → 0.10) · ek M5 candle me ek hi add.
- **Exit:** L1–3 TP = avg ± 1.50 · L4+ = avg ± 0.30 · lock: avg se 1.00 aage → SL avg ± 0.30.
- **Safety:** basket SL (balance ka 10%) **server par har trade ki SL me** (VPS band ho tab bhi) + EA backup check · basket loss me band → aaj band · din loss limit 10% · din target 1% → sab band, kal tak band (restart ke baad bhi yaad, GlobalVariable).
- **Panel:** status, trend, basket, avg/TP/SL, aaj P/L vs target, spread/ATR/gap, agli news, CLOSE ALL + PAUSE/RESUME button. Push alert.
- **Magic:** 24102601.
- **Dhyaan:** 1% roz vs 10% SL → ek SL = ~10 din ka profit. Pehle Strategy Tester + demo/cent par 1–2 hafta.
- **Baaki:** Strategy Tester nateeja · VPS par compile check (VPS Helper card) · zarurat ho to TP / gap tune.
