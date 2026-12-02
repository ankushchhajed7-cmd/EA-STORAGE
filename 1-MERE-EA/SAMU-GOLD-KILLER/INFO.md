# SAMU GOLD KILLER

| | |
|---|---|
| Latest version | **v1.13** |
| Symbol | XAUUSD |
| Status | 🟡 Exness demo (…1546) par, GK Command app se START |
| Code files | 14 (folder `code/`) |

## Strategy (short me)
InstaForex MT4 par chal rahe 'GOLD KILLER' EA ka MT5 clone (gold basket grid). Trade sirf GK Command app ka START dabane par; time window + news filter; SAFE EXIT.

## Zaroori baatein
- Control app repo: ankushchhajed7-cmd/SAMU-GOLD-KILLER-COMMAND.
- v1.04: naye basket sirf 09:00–10:30 aur 22:30–00:30 IST; raat 9 ke baad high USD news ho to raat ka trading skip.
- 18 Nov: pehle demo din ~14% equity DD — DD kam karna hai. 'Strategy 2' (≈$1,000 DD ke baad recovery) abhi final nahi.

## Sab versions

| File | Date | Kahan se mila |
|---|---|---|
| `SAMU GOLD KILLER v1.13.mq5` | 2026-12-02 | Samusignal · main |
| `SAMU GOLD KILLER v1.12.mq5` | 2026-12-02 | Samusignal · main |
| `SAMU GOLD KILLER v1.11.mq5` | 2026-12-02 | Samusignal · main |
| `SAMU GOLD KILLER v1.10.mq5` | 2026-12-02 | Samusignal · main |
| `SAMU GOLD KILLER v1.09.mq5` | 2026-12-02 | Samusignal · main |
| `SAMU GOLD KILLER v1.08.mq5` | 2026-11-26 | Samusignal · main |
| `SAMU GOLD KILLER v1.07.mq5` | 2026-11-26 | Samusignal · main |
| `SAMU GOLD KILLER v1.06.mq5` | 2026-11-25 | Samusignal · main |
| `SAMU GOLD KILLER v1.05.mq5` | 2026-11-25 | Samusignal · main |
| `SAMU GOLD KILLER v1.04.mq5` | 2026-11-18 | Samusignal · main |
| `SAMU GOLD KILLER v1.03.mq5` | 2026-11-18 | Samusignal · main |
| `SAMU GOLD KILLER v1.02.mq5` | 2026-11-18 | Samusignal · main |
| `SAMU GOLD KILLER v1.01.mq5` | 2026-11-18 | Samusignal · main |
| `SAMU GOLD KILLER v1.00.mq5` | 2026-11-18 | Samusignal · main |

## Code header — `SAMU GOLD KILLER v1.13.mq5`

```
//+------------------------------------------------------------------+
//|                                   SAMU GOLD KILLER v1.13.mq5       |
//|                                   Ankush New Vision                |
//|                                                                    |
//|  "GOLD KILLER V10" (MT4, InstaForex 72929366, magic 666888) ka     |
//|  MT5 clone. Rules = 16 din ki history (2267 trades) + 3 ghante ka  |
//|  Live Record (har tick + har order) se nikale, simulator se match: |
//|  lot 27/27, pending lagna 21/22, fill 23/27, basket $30 3/4.       |
//|                                                                    |
//|  KAAM (BUY side; SELL bilkul ulta, dono saath + alag chalte hain): |
//|   1) Market BUY nahi - BUY STOP lagta hai Ask + PendingDistance    |
//|      ($0.80) par.                                                  |
//|   2) Price neeche jaye to BUY STOP bhi neeche khiskta hai (hamesha |
//|      Ask + $0.80), kam se kam TrailStep ($0.05) ke step me.        |
//|   3) Price $0.80 wapas uthe -> stop lag jata hai (girte gold ko    |
//|      palat'te hi pakadna).                                         |
//|   4) Agla level: naye BUY STOP ki price pichhle (sabse neeche)     |
//|      BUY se kam se kam MinGridGap ($0.80) neeche ho tabhi lagta.   |
//|   5) Lot = StartLot x 1.3^(level-1), 2 decimal round:              |
//|      0.01 0.01 0.02 0.02 0.03 0.04 0.05 0.06 0.08 0.11 0.14 0.18   |
//|      0.23 0.30 0.39 0.51 0.67 0.87 ...                             |
//|   6) Side ka floating profit >= BasketTP_USD ($30) -> us side ke   |
//|      sab trade band + pending delete -> turant naya 0.01 BUY STOP. |
//|                                                                    |
//|  SAFETY (original me nahi tha, 22 level tak bina SL jata tha):     |
//|   MaxLevels, MaxLossUSD (side ka loss -> basket band), MaxSpread   |
//|   (default OFF - original me spread filter nahi tha).              |
//|  NEWS FILTER (v1.01): high-impact USD news se 30 min pehle + 30    |
//|   min baad naya pending nahi, purana pending delete. Khule trade   |
//|   ka $30 TP / MaxLoss chalta rehta hai.                            |
//|  OPTIONAL: H1 trailing SL (1-trade basket) - default OFF.          |
//|                                                                    |
//|  DHYAN: Account HEDGING hona chahiye (BUY + SELL saath).           |
//|  Distance $ me hain (InstaForex GOLD 80 points = $0.80), isliye    |
//|  XAUUSDm (3 digit) / XAUUSD (2 digit) dono par same chalega.       |
//|                                                                    |
//|  CHANGELOG                                                         |
//|  v1.13 (02-Dec-2026) KUL $5 PROFIT PAR EXIT + SEEMA $8 / $12:       |
//|   - START band (SAFE EXIT / window / TP poore / STOP) ke baad ab    |
//|     koi side akele band NAHI hoti. BUY + SELL ka KUL profit >=     |
//|     EndCloseUSD ($5, 1-5 rakh sakte ho) -> sab band. Loss me nahi. |
//|     (v1.12: jeet wali side $1 par turant band, haar wali akeli     |
//|     -$29 tak gayi.)                                                |
//|   - SAFE EXIT seema: 5 min $6 -> $8, 15 min $8 -> $12 (3.5 din:    |
//|     $6/$8 par ~49% START jaldi katte, $8/$12 par ~34%).            |
//|  v1.12 (02-Dec-2026) HAR START KA HISAAB (pichhle 3):              |
//|   - START par: samay, gold price, balance. Band (START khatam + sab|
//|     trade band) par: samay, balance, nateeja (sirf is EA ke deal), |
//|     kyun band (TP poore / window khatam / SAFE EXIT + wajah / STOP |
//|     / CLOSE ALL), aakhri close kaise hua, max level, sabse bura    |
//|     floating. status.json "cyc" (pichhle 3) + "cycNow" (chalu).    |
//|     File: MQL5\Files (Common) SGK_cyc_<magic>.txt (restart safe).  |
//|  v1.11 (02-Dec-2026) NEWS TIME = TRADE NAHI (START dabane par bhi):|
//|   - v1.07 se START dabane par news filter hat jaata tha. Ab badi   |
//|     USD news se NewsBeforeMin (30) min pehle se NewsAfterMin (30)  |
//|     min baad tak: app / chart ka START mana (EA "NEWS TIME" jawab  |
//|     deta hai), aur START chalu ho tab bhi naya pending nahi.       |
//|   - SafeNewsMin default 30: START ke beech news 30 min door aate   |
//|     hi SAFE EXIT (START band, kul $1+ profit par band).            |
//|   - StartOverride ab sirf Shaant check ($5 / 30 min) hatata hai.   |
//|  v1.10 (02-Dec-2026) SAFE EXIT - khatra aaya to profit lo, niklo:  |
//|   - START ke baad EA har tick / har second dekhta hai. Inme se koi |
//|     bhi -> SAFE EXIT: badi USD news SafeNewsMin (15) min me (ya    |
//|     abhi aayi), 5 min me SafeMove5 ($6) ka range, 15 min me        |
//|     SafeTrend15 ($8) ek disha (START se pehle ka move nahi gina),  |
//|     kisi side ka level SafeLevel (L6).                             |
//|   - SAFE EXIT = START band, nayi basket nahi, khali side ka        |
//|     pending hata. Khuli basket LOSS me band NAHI hoti - BUY+SELL   |
//|     ka kul profit EndCloseUSD ($1)+ ho to sab band, ya koi side    |
//|     akeli $1+ ho to wo side band.                                  |
//|   - Window khatam / TP poore / STOP par bhi kul profit wala niyam. |
//|   - Banner "SAFE EXIT" (laal), status.json me "safe".              |
//|  v1.09 (02-Dec-2026) TP POORE = CYCLE KHATAM:                      |
//|   - 30 min / 1 TP: TP 10 min me aa gaya to bhi START turant band   |
//|     (pehle window ke aakhir tak "armed" rehta tha). Doosri side ki |
//|     khuli basket $1+ profit (EndCloseUSD) par band, nayi basket    |
//|     nahi. 2 TP chuna to 2 TP ke baad band.                         |
//|   - Deep bounce ka TP ($15) bhi TP gina jaata hai.                 |
//|   - Window khatam -> khuli basket thode bhi profit ($1+) par band  |
//|     (pehle jaisa).                                                 |
// … (aage file me)
```

## Build log (purani STATE.md files se)

### SAMU GOLD KILLER v1.13 — kul $5 profit par exit, SAFE EXIT $8 / $12 (2 Dec 2026)
- User: "seema 8 / 12; exit total profit par, $1 bahut kam, $5 theek".
- `vps-ea/SAMU GOLD KILLER v1.13.mq5`: SafeMove5 $8, SafeTrend15 $12; EndCloseUSD $5; START band ke baad ek side akele band nahi, BUY+SELL kul profit >= $5 → sab band (loss me nahi).
- App v1.4.2. Chart par v1.12 hata ke v1.13 lagana manual.

### SAMU GOLD KILLER v1.12 — har START ka hisaab (2 Dec 2026)
- User: "2 trade chhote profit me kat gaye, har trade ka hisaab chahiye" (pichhle 3).
- `vps-ea/SAMU GOLD KILLER v1.12.mq5`: START par samay / price / balance; band par samay / balance / nateeja (sirf is EA ke deal) / kyun band / trade kaise band / max level / sabse bura floating. status.json `cyc` (3) + `cycNow`; file `SGK_cyc_<magic>.txt`. Close text "START band ke baad profit".
- Aaj: 08:50 START +$8.54 (SAFE EXIT 10 min: 15 min $8.1 upar), 09:29 START +$5.72 (SAFE EXIT 3 min: 5 min $6.1). Aaj gold 30 min me $14–20 → $6 / $8 seema tight (owner se poochna).
- App v1.4.0 (PR #10). Chart par v1.11 hata ke v1.12 lagana manual.

### SAMU GOLD KILLER v1.11 — news time me trade nahi, START par bhi (2 Dec 2026)
- User: "high news time me START dabaya to bhi trade nahi — 30 min pehle aur 30 min baad". Jaanch: v1.07 StartOverride se START par news ki rok hat gayi thi.
- `vps-ea/SAMU GOLD KILLER v1.11.mq5`: `NewsStartBlock()` — news ±30 min me app / chart START mana ("Ignored: NEWS TIME"); START chalu ho tab bhi naya pending nahi (`newsStop = newsBlock`); banner "NEWS TIME" laal; SafeNewsMin 30. StartOverride ab sirf Shaant check hatata hai.
- App v1.3.1 (PR #9): news ±30 min me START button "NEWS TIME — trade nahi", command nahi jaata.
- Chart par v1.10 hata ke v1.11 lagana manual.

### SAMU GOLD KILLER v1.10 — SAFE EXIT (2 Dec 2026)
- User: "START ke beech achanak news / badi movement aaye to ring RED ho aur jo thoda profit ho wo lekar band, loss me nahi".
- `vps-ea/SAMU GOLD KILLER v1.10.mq5`: `SafeCheck()` (har tick + har sec, sirf START chalu ho tab): badi USD news `SafeNewsMin` 15 min me (ya abhi aayi) / 5 min range >= `SafeMove5` $6 / 15 min ek disha >= `SafeTrend15` $8 (START se pehle ka move nahi) / kisi side ka level >= `SafeLevel` 6 → START band (Disarm), khali side ka pending hata. `NetClose()`: START band ke baad BUY+SELL kul profit >= EndCloseUSD ($1) → sab band; ek side $1+ wala purana niyam bhi. Loss me khud kabhi band nahi (deep bounce L8 / $4000 hard pehle jaisa). Banner "SAFE EXIT" laal, status.json `safe`.
- App SAMU-GOLD-KILLER-COMMAND v1.3.0 (PR #7): ring START nahi = market mood, START = countdown GREEN, SAFE EXIT = RED; ANALYSIS ~7 sec jaanch; STOP = "PROFIT ME BAND KARO".
- Chart par v1.09 hata ke v1.10 lagana manual.

### SAMU GOLD KILLER v1.09 — TP poore = cycle khatam (2 Dec 2026)
- User: "30 min + 1 TP: 30 min tak hi cycle chale, 1 TP (10 min me bhi) aaye to band; 30 min ke baad thoda bhi profit dikhe to band; 2 TP chuna to 2 TP".
- `vps-ea/SAMU GOLD KILLER v1.09.mq5`: naya `CountTP()` — basket TP ($30) ya DEEP TP ($15) par is START ka TP ginta, max TP poore hote hi turant `Disarm` (pehle window ke aakhir tak armed rehta tha). Band hote hi doosri side ki khuli basket EndCloseUSD ($1+) par band, nayi basket nahi. Window khatam par pehle jaisa.
- App SAMU-GOLD-KILLER-COMMAND v1.2.0 (PR #6): sirf GREEN (trade lo) / RED (avoid), 🔍 ANALYSIS button (sideways / trend). RED zyada aane ki wajah: itihaas ka ek −$4k din slot ko hamesha RED karta tha + $10/30 min ki purani seema.
- Helper sirf copy + compile; chart par v1.08 hata ke v1.09 lagana manual (token SGK_tok file me, JODO CODE dobara nahi).

### SAMU GOLD KILLER v1.08 — sirf naye app command se trade (26 Nov 2026)
- User: "app ka button dabaye bina auto trade chalu ho gaya, aisa nahi hona chahiye". Kaaran: v1.07 lagate hi 18:43 ka purana START (MT5 GlobalVariable, 19:13 tak) wapas uth gaya -> SELL L1 0.01 18:56:37 (user ne mobile se band kiya, −$0.49).
- `vps-ea/SAMU GOLD KILLER v1.08.mq5`: EA lagte / MT5 restart par purana START hamesha hat-ta; EA lagne se pehle ka app command ignore; GitHubToken input me ho to `SGK_tok_<magic>.txt` me bhi save (agle version par JODO CODE / OFFLINE nahi).
- App OFFLINE (screenshot) ka kaaran: v1.07 token khaali -> JODO CODE ka intezaar. Chart par v1.08 + JODO CODE ek baar (ya token input me).

### SAMU GOLD KILLER v1.07 — START dabaya = trade lagega (26 Nov 2026)
- User: app se scan karke START dabaya par MT5 me trade nahi laga; "RED ho ya GREEN, button dabaya to trade lagna hi chahiye".
- Kaaran: 3 START (25 Nov 23:05, 26 Nov 13:17, 18:43) me EA ne OK diya par Shaant check ($5 / 30 min range) ne basket roki; ~21 ghante me range kabhi $5 se kam nahi hui -> 0 trade. VPS par abhi v1.05 chal raha.
- `vps-ea/SAMU GOLD KILLER v1.07.mq5`: input `StartOverride = true` -> app / chart START window me shaant check + news filter nayi basket nahi rokte (BUY STOP + SELL STOP turant). MaxLevels / max TP / window / spread waise hi. Tester ka khud-START Lab jaisa. `false` = purana tareeka.
- Helper sirf copy + compile; chart par v1.05 hata ke v1.07 lagana manual (ControlMode APP, token khaali -> JODO CODE -> app Settings > EA jodo). App v1.2.0 (chetavni + saaf START sandesh) SAMU-GOLD-KILLER-COMMAND repo me jaana baaki (is session me us repo ki push permission nahi thi).

### SAMU GOLD KILLER v1.06 — token paste nahi, JODO CODE (25 Nov 2026)
- User: VPS par token paste mushkil. `vps-ea/SAMU GOLD KILLER v1.06.mq5`: GitHubToken khaali -> dashboard par 9-akshar JODO CODE; app (SAMU-GOLD-KILLER-COMMAND v1.1.0) Settings > "EA jodo" me code -> token lock ho ke aata, EA `MQL5\Files` (Common) me save karta. Baaki v1.05 jaisa.

### SAMU GOLD KILLER v1.05 — App se START (25 Nov 2026)
- User: "मर्ज कर देना" (naya repo SAMU-GOLD-KILLER-COMMAND ka EA, VPS Helper se VPS par).
- `vps-ea/SAMU GOLD KILLER v1.05.mq5`: v1.04 + ControlMode APP (START/STOP/CLOSE app se GitHub live branch ya chart button se), max 2 TP, window ke baad $1 profit close, 30 min < $5 shaant check, deep bounce L8, har 30 sec status.json. Poora code + app: repo SAMU-GOLD-KILLER-COMMAND.
- Helper sirf copy + compile karega; chart par lagana manual. Pehle demo 1546. MT5 me Allow WebRequest `https://api.github.com` + input GitHubToken.

### SAMU GOLD KILLER v1.04 — Trade Time + raat ki news (18 Nov 2026, main → VPS Helper)
- Wajah: 18 Nov ~21:45–22:15 IST ~$35 giravat, BUY basket L16 (~2.2 lot), equity DD $1,496 (14.5%), phir +$91 par band.
- 2 mahine ke H1 data (InstaForex 72929366): sabse tez 18:30–21:30 IST ($22–26/ghanta, p90 $51), 06:30–08:30 ($18–21); shaant 02:30 ($9), 09:30 ($13), 15:30–16:30 ($12), 22:30–00:30 ($13–16).
- User ka faisla: nayi basket sirf 09:00–10:30 aur 22:30–00:30 IST. Raat 21:00–03:00 IST me koi HIGH USD ya Fed (FOMC / Fed Chair / Powell / Federal Funds / Interest Rate Decision) news → us din raat OFF. ±30 min news filter waisa hi. Bahar: khuli basket level jodti + $30 TP; L1 pending hat jaata.
- Baaki sujhaav (badhta gap, multiplier 1.2 / max lot 0.10, DD Reducer, gehri basket ka jaldi TP, −10% suraksha) — user: "abhi sirf Time + News"; baad me.
- Inputs: UseTradeTime, Session1, Session2, NightNewsSkip, NightNewsFrom, NightNewsTo, FedWords. Dashboard: banner OFF TIME / RAAT OFF, DETAILS "Trade time".
- Compile 0 errors, 0 warnings.

### SAMU GOLD KILLER v1.03 — dashboard door se padhne layak (18 Nov 2026, branch feature-samu-gold-killer-v1.03)
- v1.02 full screen bana par laptop par akshar bahut bareek (6pt) — door se nahi dikhte. Ankush: "clear, bold, green highlighted, door se bhi dikhe".
- Ab: sab text BOLD (Segoe UI Semibold / Black), sabse chhota akshar 10pt (input MinFontSize), input TextScale (1.2 = 20% bade), chamkile rang (hara 0,230,118 / laal 255,90,90 / sona 240,196,64), ALL CLEAR banner hare background par (News/Paused peela, Emergency laal background).
- Kam lines: info line + drawdown bar hataye (DETAILS me: Next BUY/SELL, News, Spread, Drawdown, Levels, Aaj sabse bura, agli news). Trade table me naye trade upar.
- Preview 1270×470 @125% (Ankush ka laptop) — 0 overlap, 5 table rows + 5 details.
- Trading logic same.

### SAMU GOLD KILLER v1.02 — FULL SCREEN dashboard (18 Nov 2026, branch feature-samu-gold-killer-v1.02)
- v1.01 ka panel laptop (Windows scaling ~125%) par chhota aur akshar ek-dusre par chadhe; candles panel ke upar dikh rahi thi. Ankush: "poore screen pe, full size dashboard" — ab har EA ka default.
- Ab: poora chart window = dashboard (CHART_SHOW off, input HideChart=true; EA hatane par chart wapas). Layout unit = min(chart width/100, height/62), font size = DPI se — koi bhi window size / scaling par fit. Preview check (1340×520 @120 DPI, 1880×820 @96, 1000×600) — 0 overlap.
- Upar: title, bada Equity, Balance/Floating/broker #login, IST time + din + server. Status banner. BUY GRID / SELL GRID / TODAY / CYCLES. BUY basket | SELL basket bars (aadha-aadha) + Drawdown bar. Info line. Neeche: trade table (#, type, lot, price, open IST, P&L — jitni jagah utni rows) + DETAILS (next BUY/SELL, news + agli news, spread, max loss, max levels, grid/pending, avg, magic). Buttons PAUSE / CLOSE BUY / CLOSE SELL / CLOSE ALL.
- Trading logic v1.01 jaisi hi (koi badlav nahi).
- Note: us terminal ka Investor Account Watcher GitHub par 401 "Bad credentials" de raha tha — token badalna hai.

### SAMU GOLD KILLER v1.01 — Gold Luxe dashboard + news filter (18 Nov 2026, branch feature-samu-gold-killer-v1.01)
- Dashboard (Ankush ka "Gold Luxe" style — ab har naye EA me default): kaala panel, sone ka bada Equity, Balance/Floating, top-right IST time + din + server time, status banner (All clear / Paused / News / Spread / Emergency: hedging nahi, MaxLevels full, MaxLoss ke 80%), 4 column BUY GRID / SELL GRID / TODAY / CYCLES, bars: BUY basket of $30, SELL basket of $30, Drawdown (MaxLoss, ya OFF ho to 10% balance) + aaj ka sabse bura floating, info line (next BUY/SELL level + lot + pending price, spread, news), trade table (#, type, lot, price, open IST, P&L, 10 row), buttons PAUSE/RESUME, CLOSE BUY, CLOSE SELL, CLOSE ALL (Yes/No confirm). Pause GlobalVariable me yaad rehta hai.
- News filter: MT5 Economic Calendar, USD, sirf High (input se Medium bhi), news se 30 min pehle + 30 min baad naya pending nahi aur purana pending delete; khule trade ka $30 TP / MaxLoss chalta rehta. Tester me calendar nahi hota → off.
- Spread filter: OFF hi rakha (MaxSpreadUSD = 0) — original GOLD KILLER me nahi tha (seller ki settings me input nahi, record me spread fixed $0.80).
- Live demo: Exness 434151546 ($10,000) par v1.00 chal raha — BUY L1 3761.60, SELL STOP Bid − $0.80 par trail sahi.

### SAMU GOLD KILLER v1.00 — naya EA (18 Nov 2026, branch feature-samu-gold-killer-v1.00)
- Source: InstaForex MT4 account 72929366 ("GOLD KILLER @superforexbot", magic 666888) — INVESTOR-ID repo ke Strategy Scan (2267 trades) + 3 ghante Live Record (har tick + har order/SL) se rules nikale, simulator se match kiye: lot 27/27, pending lagna 21/22 (2 sec), fill 23/27 (3 sec / $0.10), basket $30 3/4. Seller video ki settings (Grid 80, trailing step 5, lot ×1.3) bhi match.
- Rules: dono side hamesha chalu; pending = Ask + $0.80 (SELL: Bid − $0.80), market ki taraf hi khiskta hai (min $0.05); naya level tabhi jab pending price pichhle (sabse neeche BUY / sabse upar SELL) se ≥ $0.80 door; lot = 0.01 × 1.3^(level−1) 2 decimal; side ka floating ≥ $30 → us side ke sab trade band + pending delete → turant naya 0.01 pending.
- Safety (original me nahi): MaxLevels 22 (level 22 = 2.47 lot), MaxLossUSD 0 (off), MaxSpreadUSD 0 (off). Original EA 22 level tak bina SL gaya hai — account $5000 bonus se shuru tha.
- Andaaza / OFF: H1 trailing SL (1-trade basket; record me pichhli H1 candle high/low par khiska, history me sirf aadha match) — `UseH1TrailSL=false`.
- Distance $ me (InstaForex GOLD 2 digit 80 points = $0.80) — XAUUSDm (3 digit) par bhi same.
- Compile check: INVESTOR-ID `compile-mq5.yml` (GitHub Windows MT5 MetaEditor).
- Baaki: Strategy Tester (XAUUSDm, Every tick real) $5000+ par; spread $0.80 se kam hone ka asar dekhna.
