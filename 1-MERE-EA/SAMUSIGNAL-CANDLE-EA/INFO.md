# SAMUSIGNAL CANDLE EA

| | |
|---|---|
| Latest version | **v1.12** |
| Symbol | Forex pairs (1 min) |
| Status | 🟡 VPS par test |
| Code files | 13 (folder `code/`) |

## Strategy (short me)
SAMUSIGNAL AI ke Candle page wali 'next candle' scalping strategy ka auto EA — strong candle + EMA 9/21 + RSI, chhota TP, target lock.

## Sab versions

| File | Date | Kahan se mila |
|---|---|---|
| `SAMUSIGNAL CANDLE EA v1.12.mq5` | 2026-11-20 | Samusignal · main |
| `SAMUSIGNAL CANDLE EA v1.11.mq5` | 2026-11-19 | Samusignal · main |
| `SAMUSIGNAL CANDLE EA v1.10.mq5` | 2026-11-17 | Samusignal · main |
| `SAMUSIGNAL CANDLE EA v1.09.mq5` | 2026-11-17 | Samusignal · main |
| `SAMUSIGNAL CANDLE EA v1.08.mq5` | 2026-11-16 | Samusignal · main |
| `SAMUSIGNAL CANDLE EA v1.07.mq5` | 2026-11-16 | Samusignal · main |
| `SAMUSIGNAL CANDLE EA v1.06.mq5` | 2026-11-16 | Samusignal · main |
| `SAMUSIGNAL CANDLE EA v1.05.mq5` | 2026-11-16 | Samusignal · main |
| `SAMUSIGNAL CANDLE EA v1.04.mq5` | 2026-11-16 | Samusignal · main |
| `SAMUSIGNAL CANDLE EA v1.03.mq5` | 2026-11-16 | Samusignal · main |
| `SAMUSIGNAL CANDLE EA v1.02.mq5` | 2026-11-16 | Samusignal · main |
| `SAMUSIGNAL CANDLE EA v1.01.mq5` | 2026-11-16 | Samusignal · main |
| `SAMUSIGNAL CANDLE EA v1.00.mq5` | 2026-11-16 | Samusignal · main |

## Code header — `SAMUSIGNAL CANDLE EA v1.12.mq5`

```
//+------------------------------------------------------------------+
//|                                  SAMUSIGNAL CANDLE EA v1.12.mq5  |
//|                                           Ankush New Vision      |
//+------------------------------------------------------------------+
//|  v1.12 (user Final, 20 Nov): TARGET LOCK me $0 ka bachaav -    |
//|   target pura ho chuka, chalu trade minus me: kul (band + chalu) |
//|   $0 (TgtFloorUsd) tak aate hi sab band - fayde ka din ghate me  |
//|   na palte (20 Nov: +$3.20 -> -$2.68). Din band wala niyam wahi. |
//|   FIX: EA ka trade haath se band ho to bhi Firebase record +     |
//|   push (pehle "chalu" hi dikhta rehta tha).                      |
//|  v1.11 (user Final, 19 Nov) - 9 din 1m BACKTEST (300+ niyam) se:|
//|   LOCK band (TrailOn false) + WAPSI band (RecoverDipUsd 0) -    |
//|   dono jeetne wale trade TP se pehle kaat rahe the. TP $0.20   |
//|   (0.02 = $0.40), SL $4 ($8) - poora SL ~1% trade me hi laga,  |
//|   TIME 300 -> 450. USDCHF + EURAUD hataye (har niyam me ghata). |
//|   Din ka loss $12 -> $16 (2 SL). 15m + 1h trend jaanch wahi.   |
//|  v1.10 (user Final, 17 Nov raat) "6 PERFECT TRADES":            |
//|   - Sirf 17 achhe forex pair (XAU / BTC nahi; kam chalne wale  |
//|     / bade spread wale NZD-CHF-GBP cross hataye).               |
//|   - Lot 0.02, TP fix $0.50 (0.01 par $0.25), SL $6 ($3).        |
//|   - Pakki jaanch: 15m + 1h trend dono saath, spread <= TP 50%, |
//|     news, score >= 70, har minute 1 naya trade.                 |
//|   - ORDER haalat dekh kar: MARKET (bhaav EMA ke paas) / LIMIT  |
//|     (bhaav khincha ya badi candle: body 40% peechhe) / STOP     |
//|     (pichhle 20 candle ka high/low thik saamne: 1 kadam paar). |
//|     LIMIT / STOP 5 min me na bhare = cancel.                    |
//|   - Ek saath 6 tak (seedhi hataayi); $3 net tak trade, phir din |
//|     band + TARGET LOCK; din ka loss $12 = din band.             |
//|   - HAATH KA TRADE: wahi SL / TP ($6 / $0.50 @0.02), LOCK, WAPSI;|
//|     uska fayda / ghata din ke $3 target / $12 loss me (ManualInDay).|
//|   - +$0.30 par LOCK (SL +$0.10), trail nahi; chhota BOOK band; |
//|     trade -$2 tak gaya to wapas $0 par band; TIME 300 wahi.     |
//|  v1.09 (user Final, 17 Nov):                                     |
//|   (1) AUTO PICK - app ke pair ki jagah EA khud PickList ke ~15   |
//|       pair har minute jaanchta hai: candle band hote hi sab par  |
//|       signal, phir score (candle ki taakat + TP/spread + 5m/15m  |
//|       trend) se sabse achhe pair par trade. TP < 2x spread =     |
//|       bahar. Ek currency ek disha me ek hi baar. AutoPick=false  |
//|       = purana tarika (app ke ON pair).                          |
//|   (2) SEEDHI SLOT - din ka band profit $0-1: 8 trade, $1-2: 6,  |
//|       $2-3: 4 (SlotSteps "8,6,4", StepUsd 1). Slot ghatne par    |
//|       chalu trade band NAHI, sirf naye ruk-te hain.              |
//|   (3) Din ka target $2 -> $3 + TARGET LOCK: target pura = din    |
//|       band; chalu trade: net + P/L >= target ho to turant band,  |
//|       kam ho to kul wapas target par aate hi band.               |
//|   (4) Kam se kam profit $0.05 -> $0.10: dusri candle se +$0.10   |
//|       BOOK, candle band par bhi fayda >= $0.10 ho tabhi BOOK.    |
//|   (5) TIME 200 -> 300 candle.                                    |
//|   (6) FloatStopUsd (0 = band): kul floating itna minus = naye    |
//|       trade ruk-te hain (sujhaav, user ne abhi chalu nahi kaha). |
//|  (17 Nov: VPS disk bhari thi - dobara bheja; "Label" fix)       |
//|  v1.08 (user Final): LOCK + TRAIL - fayda +$0.15 (LockAtUsd)     |
//|         hote hi SL +$0.10 (LockToUsd) par pakka, phir SL bhaav ke |
//|         peechhe $0.05 (TrailGapUsd) chalta hai. Fixed TP ki jagah  |
//|         door ka TP = body ka 100% ($0.15-$1.00). Lock ke baad      |
//|         +$0.05 / candle-close BOOK band; 200 candle TIME wahi.     |
//|         Lock se pehle sab pehle jaisa. Haath ke trade par bhi.     |
//|         TRADE SAMAY hataya (TradeWindows khaali = 24 ghante);    |
//|         sirf High news +-30 min ki rok rehti hai.                 |
//|  v1.07 (user): TP kam se kam $0.10 -> $0.15 (TpMin_Usd, 0.01 lot |
//|         par; EA + haath ka trade). Baaki sab v1.06 jaisa.         |
//|  v1.06 (user): 200 candle TIME WAPAS (HoldMax1 200, pehle jaisa). |
//|         TP thoda bada: candle body ka 50% -> 60% (TpBodyPct,      |
//|         ManualTpBodyPct). $0.10 kam se kam / $1.00 zyada wahi.    |
//|  v1.05 (user): 200 CANDLE wala TIME band HATAYA - trade sirf TP,  |
//|         BOOK (+$0.05 / candle close fayde me) ya SL $10 par band.  |
//|         HoldMax1 = 0 (0 = kabhi TIME nahi). Din ka target $2 wahi. |
//|         FIX: badle ka pair sirf tab jab band pair app me ON tha   |
//|         (16 Nov: OFF GBPUSD ke badle NZDCHF ON ho gaya tha).       |
//|  v1.04 (user Final): HAATH SE LIYA TRADE bhi isi niyam se -      |
//|         is account par magic 0 wala trade EA apna leta hai: SL $10,|
//|         TP = pichhli band candle ki body ka 50% ($0.10-$1.00),     |
//|         candle band par fayde me / dusri candle se +$0.05 = BOOK, |
//|         200 candle = TIME. EA ke 3 slot me NAHI gina; manual ka 1 |
//|         slot alag (zyada khole to push chetavni, band nahi karta).|
//|         Manual trade wale pair par EA naya trade nahi kholta.     |
//|  v1.03 (user): PAIR DIN BHAR BAND - kisi pair ka trade floating  |
//|         me -$2 (BlockPairLossUsd, 0.01 lot par) se neeche gaya to |
//|         wo trade apne niyam se chalta rahe (TP / book / TIME),    |
//|         par us din (server din, 05:30 IST tak) us pair par naya   |
// … (aage file me)
```

## Build log (purani STATE.md files se)

### v1.31.0 — Candle 1.10.0: 🤖 SAMUSIGNAL CANDLE EA (demo) ka haal + record (16 Nov)
- User: Candle strategy ka alag EA, naye $100 DEMO par, ek saath 3 trade, sirf app me ON pair par (app se manage).
- EA (Samusignal `vps-ea/SAMUSIGNAL CANDLE EA v1.00.mq5`) `/candle/cfg` (pairs + tf) padhta hai; likhta hai `/candle/ea/state` {t, v, tf, pairs, open, max, list, dayPl, dayW, dayL, bal, eq, demo, stop, last, skip} + `/candle/ea/trades/<key>` (key = VPS paper wala; open: sym, n, dir, tf, next, at, entry, tp, sl, spread, lot; band: done, res, pl, exitT, cn, exit).
- App: `refreshVps` me EA state + trades (aakhri 300); Live note me `eaLine()` (chalu / ruka, khule x/3, aaj $); Record me sabse upar "🤖 CANDLE EA (Demo) — असली order" Aaj / Kul + EA trades list (har trade ke saath usi candle ka paper nateeja); Pairs note: EA bhi inhi ON pair par. Candle 1.10.0, app 1.31.0.

### 🕯️ CANDLE BAND — VPS Scanner v1.12 (24 Nov 2026)
- User: "Candle wala option kaafi safal nahi ho raha, app se hata do, uski jagah naya strategy daalenge". 16–24 Nov CANDLE EA demo: 198 trade, net −$9.70 (TP 64 +$21.55, TIME 22 −$29.59, SL 1 −$8).
- Scanner v1.12: `CANDLE_ON = false` → `candleLoop()` turant return (na /candle/sig, na paper, na push). AI AUTO scan wahi. ENG_FILES me candlerules.js abhi bhi (helper repair use karta hai, nuksaan nahi).
- App v1.36.0 (SAMUSIGNAL-AI): Candle button + candle.html + src/candle.js hataye (candlerules.js Pages par rehta hai — scanner ke liye).
- VPS par CANDLE EA chart se user hataye (code repo me rehta hai). AI AUTO ka `CandlePushOn` ab kuch nahi bhejega (sig nahi banenge).

### SAMUSIGNAL CANDLE EA v1.12 — TARGET LOCK $0 bachaav + haath se band EA trade ka record (20 Nov 2026)
- 20 Nov: target $3.20 pura, par AUDUSD SELL (08:52) −$6.1 par khula; LOCK $3 ke intezaar me raha → trade ~−$5.88 par band → din −$2.68 (aur din band, sticky). User "Final": ① + ③, ② (a) din band wala niyam wahi.
- ① `TgtFloorUsd` 0: `DoTargetLock()` — target ke baad kul (din ka band net + chalu InDay P/L) ≤ $0 → DayStats dobara → sab (EA + haath) "TARGET LOCK $0" band + push. Kul ≥ target par band pehle jaisa.
- ③ `OnTradeTransaction`: magic ≠ EA wala OUT deal jiski position ka IN deal EA magic ka hai (haath / mobile se band) → `eaPos` → EA ke raste: Firebase record `done` + res "HAATH SE BAND" + push (pehle record "chalu" hi rehta tha).

### SAMUSIGNAL CANDLE EA v1.11 — backtest se: LOCK + WAPSI band, TP $0.40 / SL $8 (0.02), TIME 450, 15 pair, din −$16 (19 Nov 2026)
- User: "SL poora le rahe hain, TP na ke barabar — 20-25 jagah se poochh kar perfect hal do". `research/candle_backtest.py` (PR #229; GitHub Actions, Yahoo 1m 11–19 Nov, 13 pair kaam ke — EURUSD / GBPUSD / AUDUSD / NZDUSD ka data 0 signal): 12,507 signal, 300+ niyam. Nateeja (0.01 lot, 15m+1h trend saath): v1.10 (TP .25 SL 3 LOCK WAPSI T300) +$25 / AUDCAD ke bina −$28.9; LOCK + WAPSI hata kar +$45; **TP .20 SL 4 T450 +$85 (AUDCAD bina +$39), win 93.8%, PF 1.75, DD $7, dono aadhe din +$44 / +$42**; SL ≤ $2, ATR / candle-structure SL sab bhaari ghate me; poora SL sirf ~1% trade me; USDCHF + EURAUD har niyam me ghata. Web: chhota TP + bada SL theek agar jeet % zaroorat (89.6%) se upar.
- User "Ok..final" → `TrailOn` false (LOCK band), `RecoverDipUsd` 0 (WAPSI band), `TpFixedUsd` 0.20 (→ $0.40), `SL_Usd` 4 (→ $8), `HoldMax1` 450, `PickList` 15 (USDCHF, EURAUD hataye), `DayLossUsd` 16. Dashboard RULES "LOCK band". Spread jaanch (TP ka 50% = $0.10 / 0.01 lot) wahi — GBPJPY / USDCAD jaise ($0.11–0.13) aksar chhootenge.

### SAMUSIGNAL CANDLE EA v1.10 — "6 PERFECT TRADES": MARKET / LIMIT / STOP, TP $0.50 / SL $6 (0.02), din $3 / −$12 (17 Nov 2026 raat)
- User: entry Signal AI jaisi perfect; LIMIT / STOP / MARKET me se jo haalat me sahi; 28 me se sabse achhe pair; lot 0.02, TP $0.50, din $3 (kitne bhi trade, ek saath 6 tak); XAU / BTC nahi; pair chhaantne ka faisla mujh par → SL $6, "Final, loss limit $12".
- `PickList` 17 forex (EURUSD, GBPUSD, USDJPY, USDCHF, USDCAD, AUDUSD, NZDUSD, EURJPY, GBPJPY, AUDJPY, CADJPY, CHFJPY, NZDJPY, EURAUD, EURCAD, EURCHF, AUDCAD) — hataye: EURGBP (paper ghata, spread $0.17), NZDCHF ($0.17), GBPAUD ($0.14), EURNZD, GBPNZD, AUDNZD, NZDCAD, CADCHF, GBPCHF, GBPCAD, AUDCHF (kam chalne wale / bade spread).
- `Lot` 0.02, `TpFixedUsd` 0.25 (0.01 par → $0.50), `SL_Usd` 3 (→ $6), `MaxOpen` 6 (pending bhi gine), `SlotSteps` "", `DayTargetUsd` 3, `DayLossUsd` 12, `LockAtUsd` 0.15 / `LockToUsd` 0.05 (→ +$0.30 par SL +$0.10), `TrailAfterLock` false, `BookOn` false (chhota BOOK band), `RecoverDipUsd` 1 (→ −$2 gaya to wapas $0 par "WAPSI $0", GlobalVariable SSC_DIP_<ticket>), TIME 300 wahi.
- `PickScan()`: signal → rok (chalu / pending / band / news) → spread ≤ `PickSpreadPct` 50% TP → `PickNeedHtf` 15m + 1h EMA9/21 dono saath → `SigCtx()` (close, EMA21, ATR14, pichhle 20 ka high / low signal candle se pehle) → ORDER: pichhla high/low saamne ≤ `StopNearAtr` 0.3 ATR = STOP (level + max(spread, 0.1 ATR)); kheench > `LimitStretchAtr` 1 ATR ya body > `LimitBigBody` 2× = LIMIT (body `LimitPullPct` 40% peechhe); warna MARKET. Score = taakat 35 + TP/spread 25 + 5m 20 + kheench kam 20; ≥ `PickMinScore` 70; `PickPerMin` 1. LIMIT / STOP bhaav pehle hi paar = MARKET.
- Pending: `CheckPend()` har sec — `PendMin` 5 min / news / target / loss / PAUSE par hatao; Firebase record bharne par (`PdAdd` / `PdFilled` OnTradeTransaction DEAL_ENTRY_IN), record me `ord`. Exposure + HasPend me pending bhi. CLOSE ALL pending bhi hataata hai. State me `pend`. Dashboard RULES line naya.
- User (saath me): haath ka trade bhi rahe — wahi SL / TP / LOCK / WAPSI (AdoptManual), aur uska fayda / ghata din ke $3 / −$12 me: `ManualInDay` true → `InDay(mg)` (Magic ya 0) DayStats (sirf BUY / SELL deal, deposit nahi), FloatPl, TARGET LOCK (haath ka bhi band); haath ka trade band hone par DayStats + PublishState.
- Note: 17 Nov ka bada TIME loss (−$1.62) EA ka AUDJPY / NZDCHF SELL 19:17 tha (USD news nahi) — news filter theek; paper ka USDCAD 19:17 alag tha.

### SAMUSIGNAL CANDLE EA v1.09 — AUTO PICK + seedhi slot 8/6/4 + target $3 lock + BOOK $0.10 + TIME 300 (17 Nov 2026)
- User: (a) min profit badhao + TIME 300; (b) app ke fix pair ki jagah EA khud har minute sabse achha pair chune; (c) $3 target me $0-1: 8 trade, $1-2: 6, $2-3: 4, $3 = sab band → "864" (Final).
- AUTO PICK (`AutoPick` true, `PickList` 15 pair, XAU nahi): `PickScan()` har server minute ke 2-20 sec me ek baar — har pair ki taaza band M1 candle par `Signal()`; chalu / aaj band / news wale bahar; TP (body 100%, $0.15-1.00) < `PickTpSpread` 2× spread = bahar; score = taakat (body/avg10, max 4x → 40) + TP/spread (max 10x → 30) + 5m EMA9/21 saath 15 + 15m saath 15; < `PickMinScore` 40 = bahar; bada score pehle; `PickOneCurDir` (EA + haath ke chalu trade ki currency-disha, jaise EUR+ / USD−, dobara nahi). Key wahi format, Firebase trade me `why` "AUTO 72 (taakat…)". AutoReplace / AutoExpire AUTO PICK me band. App ke ON pair sirf paper.
- Seedhi slot: `SlotSteps` "8,6,4", `StepUsd` 1 → `CurMax()` (din ka band net). Slot ghate to chalu trade band nahi.
- `DayTargetUsd` 2 → 3 + `TargetLock` (AI AUTO v1.13 jaisa): `TgtHit()` din me pehli baar target → din band (sticky) + push; `DoTargetLock()` har 250 ms: net + floating ≥ target → sab band "TARGET LOCK", kam → intezaar push ek baar.
- `Book_Usd` 0.05 → 0.10; naya `BookCloseUsd` 0.10 (candle band par fayda ≥ $0.10 tabhi BOOK; pehle $0.004). `HoldMax1` 200 → 300.
- `FloatStopUsd` 0 (band) — sujhaav −$5, user ne abhi chalu nahi kaha.
- Dashboard: AUTO PICK line (aakhri jaanch, top 4 score), SLOTS "x / CurMax (seedhi 8,6,4)", 8 trade tak (log chhota). State me `auto`, `pick`, `target`, `steps`, `max` = CurMax.

### SAMUSIGNAL CANDLE EA v1.01 + Scanner v1.09 — sirf 1 MIN, Matrix Terminal dashboard (16 Nov 2026)
- User: v1.00 VPS par chal gaya (Firebase OK, app ke pair padhe) par panel ki lines ek dusre par chadh rahi thi; phir: "5 MIN hatao, sirf 1 MIN" + sample screenshot "Matrix Terminal" jaisa dashboard.
- EA v1.01: sirf M1 (cfg.tf nahi dekhta, HoldMax5 hataya). Dashboard poori chart par kaala: `root@candle-ea:~$ ./run --pairs … --tf M1` + IST ghadi, alert patti (naya trade / band 90 sec, ulta rang blink), STATUS / PAIRS / TRADE (3 tak: P&L, candle x/200, TP $) / DAILY [####....] / SLOTS / RULES, BALANCE · EQUITY · FIREBASE · APP · ALGO, LOG (aakhri 6), [ PAUSE ] (GlobalVariable `SSC_PAUSE_<login>`, naya trade nahi) aur [ CLOSE ALL ] (5 sec me 2 baar). Font Consolas, akshar ka size screen DPI se naapa (TextGetSize).
- Scanner v1.09: Candle signal / paper / push sirf 1 MIN (`tfs: [1]`).
- Fix (v1.01 hi): VPS par compile nahi hua — `TextGetSize` ko `uint` chahiye, `int` diya tha. Ab uint + cast; ek naam (k) bhi alag kiya.

### SAMUSIGNAL CANDLE EA v1.08 — LOCK + TRAIL (16 Nov 2026)
- User: "0.10 lock karo aur wahan se trail" → sujhaav ($0.15 par lock → SL +$0.10, trail $0.05, door ka TP body 100%) → "Final, TIME 200 bhi rakho".
- `TrailOn` true, `LockAtUsd` 0.15, `LockToUsd` 0.10, `TrailGapUsd` 0.05, `TrailTpBodyPct` 100 (0.01 lot par, lot ke saath). Khulte waqt TP = body 100% ($0.15–$1.00). `LockTrail()` (Manage, har 250 ms): fayda ≥ $0.15 → SL entry ± $0.10; lock ke baad SL = bid − $0.05 (BUY) / ask + $0.05 (SELL), sirf aage (kam se kam $0.01), broker stops-level ka dhyan. Lock ke baad +$0.05 / candle-close BOOK band; TIME 200 wahi. Lock pehchan SL ki jagah se (restart par bhi). Fayde me SL laga = res "LOCK/TRAIL". Haath ke trade par bhi. Dashboard RULES me lock / trail.
- User (saath me): "time limit hata do, sirf news time rakho — demo par poora check karna hai" → `TradeWindows` "" (24 ghante); news ±30 min wahi; TIME 200 candle wahi.

### SAMUSIGNAL CANDLE EA v1.07 — TP min $0.15 (16 Nov 2026)
- User: "TP min $0.15 kar do". `TpMin_Usd` 0.10 → 0.15 (0.01 lot par; EA ke apne + haath ke trade). TP = body 60%, seema $0.15–$1.00. Forex (EURGBP / EURUSD jaise chhoti candle) ab $0.15 par. Paper (VPS) abhi bhi 50% / $0.10.

### SAMUSIGNAL CANDLE EA v1.06 — 200 candle wapas + TP body 60% (16 Nov 2026)
- User: "200 candle wala hi rakhna jo pehle tha, sirf profit jo candle ka 50% hai use thoda badhana".
- `HoldMax1` 0 → 200 (wapas). `TpBodyPct` + `ManualTpBodyPct` 50 → 60. TP seema $0.10–$1.00 wahi (forex me zyadatar $0.10 ki seema hi lagti hai — % badhne ka asar BTC / bade candle par). v1.05 ka badla-pair fix rehta hai. Paper (VPS) abhi bhi 50%.

### SAMUSIGNAL CANDLE EA v1.05 — 200 candle TIME hataya + badle ke pair ka fix (16 Nov 2026)
- User (GBPUSD BUY 19:42 → 23:02 IST, ठीक 200 candle par TIME −$0.92 dekh kar): "EA me 200 candle nahi, $10 ka fix SL pair-wise; daily target $2 to hai hi".
- `HoldMax1` 200 → 0 (0 = TIME kabhi nahi): trade sirf TP / BOOK (+$0.05, candle close fayde me) / SL $10 par band. Paper (VPS) abhi bhi 200 candle — tulna me farak.
- FIX: `AutoReplacePair` sirf tab jab band hua pair app (`/candle/cfg`) me ON tha — 16 Nov ko OFF GBPUSD (purana trade −$2 gaya) ke badle NZDCHF ON ho gaya tha.

### SAMUSIGNAL CANDLE EA v1.04 — haath ka trade bhi isi niyam se (16 Nov 2026)
- User: "manually trade liya to usko bhi wahi SL / TP?" → sujhaav → "Final, slot + manual ke liye ek".
- `ManageManual` (true): is account par magic 0 wali position EA apnata hai (`AdoptManual`, ek baar): SL $10, TP = trade wali candle se pichhli band M1 candle ki body × `ManualTpBodyPct` 50% ($0.10–$1.00, lot ke saath) — user ka apna TP / SL badal deta hai; phir wahi book / TIME niyam (`Manage`). −$2 pair band manual par nahi.
- Slot: EA ke `MaxOpen` 3 me manual nahi gina; `ManualSlots` 1 — zyada haath ke trade = push chetavni (band nahi). Manual trade wale pair par EA naya trade nahi kholta (`HasOpen`). Din ka $ / target me manual nahi.
- Push / LOG: apnaya (TP / SL) aur band (TP / SL / BOOK / TIME / haath se). Dashboard: TRADE me "[HAATH]", SLOTS = "EA x / 3 + HAATH y / 1".

### SAMUSIGNAL CANDLE EA v1.03 — pair din bhar band (16 Nov 2026)
- User: "koi pair $2 se zyada floating me jaaye to us trade ka jo hoga wo hoga (TP le lega), par us pura din wo pair phir trade nahi lega".
- `BlockPairLossUsd` 2.0 (0.01 lot par; 0 = band): `Manage()` me trade P/L ≤ −$2 → `BlockPair` (GlobalVariable `SSC_BLK_<login>_<NAME>` = server din ka shuru; EA restart par bhi yaad) + LOG / alert / push ek baar. `Open()` me `PairBlocked` = SKIP. Chalu trade ko nahi chhoota (TP / book / TIME / SL wahi). Din = server din (05:30 IST).
- Dashboard me "AAJ BAND" line; `/candle/ea/state` me `blk`.
- User (saath me): "uski jagah dusra pair app me auto ON ho jaaye, notification deke". `AutoReplace` (true) + `ReserveOrder`: band pair ki jagah pehla pair jiski koi currency chalu (band nahi) pair se na takraye, broker me ho, XAU nahi → `/candle/cfg` `pairs` me PATCH + `/candle/cfg/auto/<NAME>` {d (din), for, t} + push. Ek band pair = din me ek badla (`SSC_REP_<login>_<NAME>`). `AutoExpire()` har 60 sec: pichhle din ke `auto` pair `pairs` se hata kar `auto/<NAME>` DELETE + push. App (SAMUSIGNAL-AI v1.34.0) ab `/candle/cfg` PATCH karta hai (auto na mite) aur Firebase ke pairs ko maanta hai.

### SAMUSIGNAL CANDLE EA v1.02 — trade samay + news filter (16 Nov 2026)
- User: v1.01 VPS par lag gaya. "News filter? Trading time 7 AM–5 PM aur 8 PM–10 PM; beech me news ho to news ke 30 min pehle aur 30 min baad koi trade nahi."
- `TradeWindows` "07:00-17:00,20:00-22:00" (IST): bahar naya signal jaancha hi nahi jaata; chalu trade apne niyam se. `NewsOn` + `NewsBeforeMin` 30 / `NewsAfterMin` 30 (MT5 calendar, High; pair ki dono currency; BTCUSD = USD). `NewsCloseOpen` (default false) = us beech chalu trade bhi band — user se poochha hai.
- User: "daily target $2" → `DayTargetUsd` 2.0 (pehle 0): aaj ka band P/L ≥ +$2 = us din naya trade nahi; din = server din (Exness UTC → 05:30 IST se). `DayLossUsd` abhi 0.
- Dashboard: SAMAY (andar / bahar, agla) + NEWS (ruke pair ya agli High news) line; STATUS / app me "samay ke bahar". Code AI AUTO v1.12 wala (WinParse / InWindow / NewsLoad / NewsBlockCur / NextNewsLoad).

### SAMUSIGNAL CANDLE EA v1.00 — naya EA (16 Nov 2026)
- User: "Candle strategy bahut sahi chal rahi hai, iska EA banao" → naya $100 DEMO, ek saath 3 trade, sirf app me ON pair (app se manage).
- Pair / TF: Firebase `/candle/cfg` (app ka Candle page; har 20 sec) — `pairs` (OFF = naya trade nahi) + `tf` 1 / 5. `ExcludeCSV` khaali.
- Signal: MT5 ki apni band candles (250), app `candlerules.signal` jaisa: body ≥ pichhli 10 avg × 1.2 aur ≥ range 50%; BUY hari + EMA9>21 + close>EMA9 + RSI14 50–70; SELL ulta 30–50. Nayi candle khulne ke 20 sec (5m: 60) ke andar MARKET.
- Trade (0.01 lot): TP = body × 50% ($0.10–$1.00, bhare bhaav se), SL $10 (broker par). Candle band par fayde me = BOOK; dusri candle se +$0.05 = BOOK; 1m 200 / 5m 72 candle = TIME. 1 pair 1 trade, `MaxOpen` 3. Spread > $0.50 = SKIP. Din target / ghata input (0 = band). AllowReal=false.
- Comment = VPS paper wali key (`c` + next ms base36 + NAME + tf) → app paper se tulna. Firebase: `/candle/ea/state` (30 sec), `/candle/ea/trades/<key>` (khula / band). Push: khula / band. Chart par bade hare akshar me haal. Magic 7320001.
- App SAMUSIGNAL-AI v1.31.0 (Candle 1.10.0): Live me EA line, Record me "🤖 CANDLE EA (Demo)" + trades.
- Compile VPS Helper par hoga (yahan MetaEditor nahi) — pehli baar Experts / Journal tab ke errors dekhne hain.
