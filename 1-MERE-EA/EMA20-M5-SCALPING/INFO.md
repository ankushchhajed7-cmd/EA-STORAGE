# EMA20 M5 SCALPING

| | |
|---|---|
| Latest version | **v1.02** |
| Symbol | Forex (sab pairs, M5) |
| Status | 🟡 v1.01 main par, v1.02 sirf branch par |
| Code files | 3 (folder `code/`) |

## Strategy (short me)
Tanisha Garg ki '5-Minute Scalping' video: green candle EMA 20 ke upar close → us candle par nahi, agli 2 me red candle par entry; SELL bhi. v1.02: fixed $5 SL, $2 TP, $0.50 se trailing.

## Zaroori baatein
- Video: youtu.be/KjPH6Fv1T6M

## Sab versions

| File | Date | Kahan se mila |
|---|---|---|
| `EMA20 M5 SCALPING v1.02.mq5` | 2026-11-16 | Samusignal · sirf branch / purani history |
| `EMA20 M5 SCALPING v1.01.mq5` | 2026-11-16 | Samusignal · main |
| `EMA20 M5 SCALPING v1.00.mq5` | 2026-11-15 | Samusignal · main |

## Code header — `EMA20 M5 SCALPING v1.02.mq5`

```
//+------------------------------------------------------------------+
//|                                   EMA20 M5 SCALPING v1.02.mq5      |
//|                                   Ankush New Vision                |
//|                                                                    |
//|  Strategy: Tanisha Garg - "The Best 5-Minute Scalping Strategy"    |
//|  (youtu.be/KjPH6Fv1T6M). EMA 20, 5 min. Ek chart pe lagao - EA     |
//|  saare forex pair khud scan karta hai (gold / BTC nahi).           |
//|                                                                    |
//|  BUY (video wala):                                                 |
//|   Step 1: GREEN candle jo EMA 20 ko neeche se cross karke UPAR     |
//|           close ho. Is candle pe trade NAHI.                       |
//|   Step 2: Agli 2 candle me se koi ek RED ho jo EMA ke UPAR hi      |
//|           close ho. Beech me koi candle EMA ke neeche close ho     |
//|           gayi to setup cancel.                                    |
//|   Step 3: Chart ka price (BID) us RED candle ka HIGH tode ->       |
//|           turant ENTRY (market). EA khud price dekhta hai          |
//|           ("virtual stop") - broker pe pending order nahi.         |
//|   SL/TP : Har pair pe FIX $: SL $5, TP $2 (0.01 lot). Lot badle to  |
//|           $ wahi rahega, pips apne aap badal jayenge.              |
//|   Trail : Profit $0.50 hote hi SL entry (+$0.10) pe; phir profit   |
//|           jitna badhe SL utna peeche-peeche ($0.50 duri pe).       |
//|           SL kabhi peeche nahi aata.                               |
//|   EMA exit (candle EMA ke ulta close = band) ab default OFF.       |
//|  SELL: bilkul ulta (red candle EMA ke neeche close -> agli 2 me    |
//|        green jo EMA ke neeche close ho -> BID uska LOW tode).      |
//|                                                                    |
//|  CHANGELOG                                                         |
//|  v1.02 (16-Nov-2026) User: "market upar jata hai par profit book   |
//|   nahi hota, sirf chhota loss book hota hai."                      |
//|   * SL/TP ab $ me har pair pe: MoneySL $5, MoneyTP $2.             |
//|   * Trailing $ me: start $0.50, lock $0.10, distance $0.50.        |
//|   * EmaCloseExit default false (wahi chhote loss kaat raha tha).   |
//|   * Purane pip wale SL/trail inputs: UseMoneySL=false karo to.     |
//|  v1.01 (16-Nov-2026) Galat entry ka fix + trailing SL.             |
//|   * BUG FIX: v1.00 me broker stop-level ki wajah se EA kai baar    |
//|     red candle band hote hi MARKET trade le leta tha, high toote   |
//|     bina (GBPCAD 1.88601 jaise). Ab "virtual stop": entry tabhi    |
//|     jab BID sach me high/low tode. Spread zyada ho to wait.        |
//|   * Spread spike (rollover) pe Ask ki wajah se entry ab nahi.      |
//|   * EMA ab EA khud candles se nikalta hai - dusre pair ka purana   |
//|     (1 candle late) EMA padhne ki galti khatam.                    |
//|   * Session filter: server time 07:00-24:00 (Exness = GMT).        |
//|     00-07 (Asian, spread zyada) me naya trade nahi.                |
//|   * Trailing SL: TrailStart 15 pip -> SL entry+1 pip, phir 10 pip  |
//|     peeche chalta hai (TrailStep 1 pip).                           |
//|   * Purane v1.00 ke bache hue pending order start pe delete.       |
//|  v1.00 (15-Nov-2026) Pehla build.                                  |
//+------------------------------------------------------------------+
```

## Build log (purani STATE.md files se)

### EMA20 M5 SCALPING v1.02 — $5 SL, $2 TP, $ trailing (16 Nov 2026, branch feature-ema20-m5-v1.02)
- User report (shaam): v1.01 me bhi profit book nahi hota, sirf chhote loss (-$0.15 se -$0.92) — account total -$28.45 (v1.00 + v1.01). Wajah: EMA close exit + chhota hard SL.
- User ka faisla: har pair pe SL $5, TP $2, trailing $0.50 profit se shuru.
- Build: `UseMoneySL`=true, `MoneySL` 5, `MoneyTP` 2 (tick value se har pair ki doori). Trailing $ me: `TrailStartUSD` 0.50 -> SL entry + `TrailLockUSD` 0.10, phir `TrailDistanceUSD` 0.50 peeche, step $0.05. `EmaCloseExit` default false (input se on ho sakta hai). Pip wale SL/RR inputs `UseMoneySL=false` par.
- Sim (EURUSD M5, 2 hafte, 1 pip spread, $5≈50 pip / $2≈20 pip): TP $2 + SL $5, EMA exit off, bina trail = 16 trade, 81% jeet, +$9.40. Saath me trail $0.50/$0.50 = 33 trade, 73% jeet, -$5.69 (M5 candle ka shor $0.50 trail ko jaldi hit karta hai; bar-level sim mota andaaza hai). User ko bataya — `UseTrail` se on/off.
- Dhyaan: SL $5 vs TP $2 = jeet 72%+ chahiye break-even ke liye.
- **Baaki:** demo par UseTrail true vs false compare.

### EMA20 M5 SCALPING v1.01 — galat entry fix + trailing SL (16 Nov 2026, branch feature-ema20-m5-v1.01)
- User report (Monday subah, screenshot): saare trade loss me (-$9), entry galat. GBPCAD buy 1.88601 jabki red candle high ~1.8862 tha — high toote bina entry. Trade candle khulne ke time (:00 sec) pe, server 00:15–02:15 (Asian).
- Wajah (v1.00 bug): `PlaceEntry` me Buy Stop ki doori broker stop-level se kam ho to `else if(ask - price <= MaxChase)` — ask price se NEECHE hone par bhi sach — seedha MARKET trade. Plus Buy Stop Ask pe chalta tha (rollover spread spike), aur dusre pair ka iMA nayi candle pe 1 candle purana mil sakta tha.
- Fix: broker pending band. "Virtual stop": red high (+0.2 pip) ko BID tode tabhi market entry; spread > MaxSpread to wait; break se 1 pip (`MaxChasePips`) zyada door to skip. EMA EA khud 300 candle se nikalta hai. Start pe purane v1.00 pending delete.
- Session (naya): server 07:00–24:00 (Exness = GMT, IST 12:30 PM – 5:30 AM). 00–07 me naya trade nahi (exit/trail chalu). Sim (EURUSD weekdays): Asian 00–07 akela 21 trade, -22 pip.
- Trailing SL (user ne maanga — "jaise profit badhe SL upar khiske"): `TrailStartPips` 15 -> SL entry+1 pip (breakeven), phir price se `TrailDistancePips` 10 pip peeche, `TrailStepPips` 1. SL kabhi peeche nahi.
- Sim note (chhota sample, EURUSD 2 hafte): bina trail 07–24 = 64 trade, +71 pip; trail 15/10 = +27 pip; trail 10/10 = +10 pip. Trail bade winner jaldi kaat deta hai — default 15/10 rakha; user chahe to `UseTrail=false`.
- Magic wahi (2026520) — v1.00 ke chalu trade bhi v1.01 manage karega. VPS: chart se v1.00 hatao, v1.01 lagao.
- **Baaki:** demo par 2-3 din dekhna; ek currency (jaise AUD) ke kai pair ek saath khulna — limit chahiye ya nahi, user decide kare.

### EMA20 M5 SCALPING v1.00 — naya EA (15 Nov 2026, branch feature-ema20-m5-v1.00)
- Strategy: Tanisha Garg "The Best 5-Minute Scalping Strategy" (youtu.be/KjPH6Fv1T6M), Hindi captions se padhi. Video Indian market (NIFTY) ke liye tha; user ne forex ke liye kaha.
- BUY: (1) M5 green candle EMA 20 ko neeche se cross karke upar close — is pe trade nahi. (2) agli 2 candle me pehli RED jo EMA ke upar close ho (beech me EMA ke neeche close = cancel). (3) red candle ke high (+0.2 pip + spread) pe BUY STOP — koi bhi baad wali candle tode, high toot-te hi entry.
- SELL: bilkul ulta (user ka faisla; video me sirf buy).
- Exit: M5 candle EMA ke ulta close = trade band (video ka SL, rally ride). Hard SL (user ka faisla): setup low/high -1 pip, min 3 / max 20 pip. Fixed TP default off (`TP_RR`).
- Pending delete: candle EMA ke ulta close (`CancelOnEmaClose`), `ExpiryBars` (0 = off), ya trade khulte hi usi pair ke saare pending.
- Pairs: ek chart pe lagao; `PairsCSV` khaali = 8 major currency ke 28 pair apne aap (Exness "m" suffix bhi), gold/BTC nahi. Lot 0.01 (user ka faisla), spread max 3 pip, `MaxOpenTotal` 10, magic 2026520.
- Verify: Python simulation (same rules) EURUSD M5, 29 Oct–16 Nov 2026 (Twelve Data, weekdays): 86 trade, 30% jeet, avg jeet +10.5 / haar -3.6 pip, net +54 pip (1 pip spread maan kar). Chhota sample — sirf ek pair, pehle DEMO / Strategy Tester.
- Compile yahan nahi hota (bracket jaanch PASS); VPS Helper card dekhna.
- **Baaki:** Strategy Tester multi-pair result; slope / trend filter (sim me EMA slope filter se thoda behtar: 57 trade, 35%, +62 pip) — user decide kare.
