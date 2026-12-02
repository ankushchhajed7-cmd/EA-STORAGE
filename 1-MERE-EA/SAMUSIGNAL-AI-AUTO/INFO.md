# SAMUSIGNAL AI AUTO

| | |
|---|---|
| Latest version | **v1.13** |
| Symbol | Forex pairs |
| Status | 🟡 Demo par |
| Code files | 14 (folder `code/`) |

## Strategy (short me)
VPS scanner + AI sahmat hone par auto LIMIT order; Strategy 1/2, spread + spike guard, loss wali currency din bhar band, target lock.

## Sab versions

| File | Date | Kahan se mila |
|---|---|---|
| `SAMUSIGNAL AI AUTO v1.13.mq5` | 2026-11-17 | Samusignal · main |
| `SAMUSIGNAL AI AUTO v1.12.mq5` | 2026-11-14 | Samusignal · main |
| `SAMUSIGNAL AI AUTO v1.11.mq5` | 2026-11-13 | Samusignal · main |
| `SAMUSIGNAL AI AUTO v1.10.mq5` | 2026-11-13 | Samusignal · main |
| `SAMUSIGNAL AI AUTO v1.09.mq5` | 2026-11-13 | Samusignal · main |
| `SAMUSIGNAL AI AUTO v1.08.mq5` | 2026-11-13 | Samusignal · main |
| `SAMUSIGNAL AI AUTO v1.07.mq5` | 2026-11-13 | Samusignal · main |
| `SAMUSIGNAL AI AUTO v1.06.mq5` | 2026-11-13 | Samusignal · main |
| `SAMUSIGNAL AI AUTO v1.05.mq5` | 2026-11-13 | Samusignal · main |
| `SAMUSIGNAL AI AUTO v1.04.mq5` | 2026-11-12 | Samusignal · main |
| `SAMUSIGNAL AI AUTO v1.03.mq5` | 2026-11-12 | Samusignal · main |
| `SAMUSIGNAL AI AUTO v1.02.mq5` | 2026-11-12 | Samusignal · main |
| `SAMUSIGNAL AI AUTO v1.01.mq5` | 2026-11-11 | Samusignal · main |
| `SAMUSIGNAL AI AUTO v1.00.mq5` | 2026-11-11 | Samusignal · main |

## Code header — `SAMUSIGNAL AI AUTO v1.13.mq5`

```
//+------------------------------------------------------------------+
//|                                   SAMUSIGNAL AI AUTO v1.13.mq5   |
//|                                           Ankush New Vision      |
//+------------------------------------------------------------------+
//|  v1.13: TARGET LOCK (user Final): din ka target pura (band     |
//|         trade ka net >= DailyTargetUsd) hote hi pending cancel  |
//|         (pehle jaisa) + chalu trade: net + unka P/L >= target   |
//|         ho to TURANT band. Kam ho to intezaar - kul wapas      |
//|         target par aate hi band (warna apna TP / SL). Target   |
//|         ek baar pura = aaj ka din band hi rahega. Sandesh me    |
//|         target pura hone ke pal ka net. DailyTargetUsd 5 -> 3. |
//|  v1.12: CANDLE PUSH  : VPS scanner (v1.01) app ke Candle page  |
//|         (Strategy 5) ka signal /candle/sig me likhta hai; ye EA |
//|         har 5 sec padh kar phone par push bhejta hai (app band  |
//|         ho tab bhi). Input CandlePushOn. Trade niyam wahi; ye   |
//|         EA candle ka koi order NAHI lagata.                    |
//|  v1.11: SPREAD (user Final): (A) seedhi $ seema - spread ki     |
//|         keemat (0.01 lot) <= MaxSpreadUsd $0.20 (60% wala niyam |
//|         ab sirf MaxSpreadUsd=0 par). (B) SPIKE GUARD - har pair |
//|         ka aam spread (~30 min average, har 10 sec) yaad; abhi  |
//|         ka spread > 2 guna ho to SKIP (pehle 10 min sirf $).    |
//|         (C) PLACED sandesh me spread pts + $.                   |
//|  v1.10: LOSS CURRENCY DIN BHAR BAND (user: b + x): kisi pair me |
//|         loss hua (jaise GBPCHF) to us din (server din, 05:30   |
//|         IST tak) dono currency (GBP + CHF) ke naye trade nahi, |
//|         unke pending cancel, scanner unpe AI nahi poochhta.    |
//|         Chalu trade apne TP / SL tak. Input LossCurBlock.      |
//|  v1.09: Dashboard ke saare grey akshar ab chamakdaar HARE + BOLD |
//|         (user: grey samajh nahi aate). Kaam me koi badlav nahi.|
//|  v1.08: STRATEGY chuno: 1 = abhi wala (TP $0.25 / SL $1.50).    |
//|         2 = 1 + RECOVERY (PERSONAL FX v7.5 Strategy 4 jaisa):  |
//|         aaj loss ke baad baaki ghata > 0 ho to tez (bharne ke  |
//|         15 min me) + 15m ADX >= 25 wala trade +$0.25 par band  |
//|         nahi: SL +$0.10, +$0.30 par +$0.20 pakka, TP $0.50.    |
//|  v1.07: BADE AKSHAR: chhote label / niyam / open trades ~1.4   |
//|         guna (input TextScale), asli size kam se kam 10 px;    |
//|         lambi lines dabbe me kat-ti hain. Niyam me badlav nahi.|
//|  v1.06: CHAUDI SCREEN (PC 16:9): dashboard poori chaudai bharta |
//|         hai - dabbe / patti / meter ki jagah chaudai me phailti, |
//|         meter gol hi rehte, akshar wahi size. Input WideFit.     |
//|         Trade ke niyam me koi badlav nahi.                      |
//|  v1.05: HAR SCAN KA PHONE PUSH (user: option b): har 15m scan  |
//|         ke baad chhota summary - kitne signal, kaun laga, kaun  |
//|         kis wajah se SKIP; signal na mile to 'koi signal nahi'. |
//|         Sirf trade samay me (Sat / Sun / PAUSE / din band nahi).|
//|         Trade ke niyam me koi badlav nahi (trend wahi v1.04).   |
//|  v1.04: (1) TRADE SAMAY (IST): naya trade sirf 07:00-17:00 aur  |
//|         20:00-22:00; samay khatam = EA ke pending cancel, chalu  |
//|         trade apne TP / SL tak. (2) TREND JAANCH: pending bharne |
//|         se pehle 15m trend palta (close EMA21 ke ulta + EMA ulta |
//|         jhuka) to pending cancel; signal ke waqt hi palta = SKIP.|
//|         (3) Spread max default 60% TP (user). News 60/60 wahi.   |
//|  v1.03: Dashboard POORI SCREEN (chart chhupa, apne aap size),    |
//|         bug fix: beech ki IST ghadi + server time khaali the.    |
//|  v1.02: DASHBOARD - user ka chuna design 4 (Twin Gauge): profit  |
//|         meter, loss meter, IST ghadi, agla scan, TP/SL, open /   |
//|         pending, scanner, spread, aaj ke signal ki patti, open   |
//|         trades, agli news, PAUSE + CANCEL PENDING button, mini.  |
//|         Trade ke niyam me koi badlav nahi.                       |
//|  v1.01: Inputs ke naam saaf (MT5 note dikhata hai): FirebaseAuth, |
//|         TP $, SL $ ... Kaam me koi badlav nahi.                  |
//|  KAAM:                                                           |
//|   VPS Scanner (C:\SamuScanner, node scanner.mjs) har 15m candle  |
//|   par app wala engine + Gemini AI chalata hai. "AI sahmat" signal  |
//|   Firebase /samuai/auto/sig me aata hai -> ye EA LIMIT order.    |
//|                                                                  |
//|  NIYAM (user, 11 Nov 2026):                                      |
//|   - XAUUSD / BTCUSD nahi. Sirf AI sahmat (bharosa >= MinConf).   |
//|   - TP $0.25 / SL $1.50 (0.01 lot par; lot ke saath badhta).     |
//|   - 1 pair = 1 trade (EA ka trade / pending band hone tak naya   |
//|     nahi). Ek signal sirf ek baar. Jitne pair sahmat, sab le.    |
//|   - High news se 60 min pehle se 60 min baad tak naya order nahi |
//|     aur is beech EA ke saare PENDING cancel. Chalu trade chalta  |
//|     rehta hai (SL laga hai).                                     |
//|   - Spread filter: v1.11 se spread $ > MaxSpreadUsd ya spike.    |
//|   - Din me 4 loss YA din ka profit $5 -> us din naya trade nahi, |
//|     pending cancel; chalu trade apne TP / SL tak chalte hain.    |
//|   - LIMIT 60 min me na bhare -> cancel.                          |
//|   - SURAKSHA: REAL account par tabhi trade jab AllowReal = true  |
//|     (user ne DEMO kaha hai).                                     |
// … (aage file me)
```

## Build log (purani STATE.md files se)

### SAMUSIGNAL AI AUTO v1.13 — TARGET LOCK + target $3 (17 Nov 2026)
- User: $3 target, $4 par pahunch kar bhi USDCAD (−$0.92) chalu raha — "minus trade band karke $3 par din band hona chahiye tha". v1.12 target par sirf pending cancel karta tha. User "Final" + "default target $3".
- `DailyTargetUsd` 5 → 3. `TargetLock` (true): `DoTargetLock()` har second — target pura (band trade net ≥ target, din me pehli baar `g_TgtDay` / `g_TgtNet`) aur Magic ke chalu trade: net + chalu P/L ≥ target → DayStats dobara, sab `PositionClose` + push "TARGET LOCK … din band". Kam ho → push ek baar "intezaar", kul wapas target par aate hi band, warna apna TP / SL. Target ek baar pura = din bhar band (pehle net ghatne par dobara chalu ho sakta tha). `g_StopWhy` = "target poora $<pal ka net> | LOCK …".

### 🕯️ CANDLE app band ho tab bhi — VPS Scanner v1.01 + AI AUTO EA v1.12 push (14 Nov 2026)
- User: Candle page (Strategy 5) app band hone par bhi signal + paper + phone push → option A + "push chahiye".
- **Scanner v1.01** (`vps-scanner/scanner.mjs`): ENG_FILES me `candlerules.js` (app ka hi code, Pages se). Har run (Task Scheduler har 1 min) me 15m AI scan ke saath `candleLoop` (~54 sec, scan lamba ho to tab tak): app ka `/candle/cfg` {pairs, tf, autoPaper} padh kar har nayi band candle ke ≥4 sec baad (feed ki candle 25 sec tak intezaar) `signal()` → `/candle/sig/<c+next36+NAME+tf>` {sym, n, dir, tf, at, next, why, rsi, t, sendSec}; autoPaper ON ho to `/candle/paper/<key>` (spread live se, k = pipUsd) + har 15 sec `paperResolve` (TP / SL / CANDLE CLOSE, 6 ghante = DATA NAHI). Heartbeat `/candle/vps` {t, v, tf, pairs, paper, last} har min. Safai din me ek baar: sig 3 din, paper 60 din. Data Feed band (weekend) = kuch nahi. KOI ORDER NAHI. Scanner khud ko GitHub se 6 ghante me update karta hai.
- **AI AUTO EA v1.12**: `PollCandle()` har PollSec — `/candle/sig` aakhri 8; naya (≤ 2 min purana) → push "CANDLE: XAUUSD BUY | 1m candle 21:47 IST | MT5 button N sec" (ya "paper me juda"). EA shuru hone par purane ka push nahi. Input `CandlePushOn` (true). Trade niyam wahi.
- Mock Firebase se jaancha: heartbeat + sig + paper + purane paper ka nateeja PUT hue.

### SAMUSIGNAL AI AUTO v1.11 — Spread $0.20 + spike guard 2× (13 Nov 2026)
- User Final "$0.20 + 2 guna". (A) `MaxSpreadUsd` 0.20: spread ki keemat (spr × k × 0.01) > $0.20 → SKIP; 60% wala niyam sirf MaxSpreadUsd=0 par. (B) `SpikeMult` 2.0: `SpreadSample()` har 10 s 28 pair (cache Resolve), EMA /180 (~30 min), 60 namoone (10 min) baad guard; 30 min gap = reset; purana bhaav (>120 s) chhodo. Abhi ka spread > 2× aam → SKIP "spread spike". (C) PLACED me "spread N pts $x". Dashboard SPREAD dabba "MAX $0.20 + SPIKE 2x", aakhri $.
- 13 Nov 8 PM: 7 signal, 4 spread SKIP (AUDNZD / EURNZD / EURAUD / GBPUSD, PPI ke baad) — isi liye.

### SAMUSIGNAL AI AUTO v1.10 — Loss currency din bhar band (13 Nov 2026)
- User: "kisi pair me loss to us din us currency ka koi trade nahi" → Final **b + x** (dono currency, sirf demo AI AUTO; REAL PERSONAL FX nahi).
- `DayStats` me aaj (server din) ke har loss deal ke pair ki dono currency `g_BlkCur` (",GBP,CHF,"). `LossCurBlocked()` → ProcessSig SKIP "loss currency: ..."; `CheckLossCur()` (har 10 s) un currency ke pending CANCELLED + ek push "aaj band (loss): GBP, CHF"; PublishState un pair ko `busy` me (scanner AI nahi poochhta). Dashboard signal patti par "AAJ BAND (loss): GBP, CHF". Input `LossCurBlock` (true). Chalu trade TP / SL tak. Spread wala sujhaav ab v1.11.

### SAMUSIGNAL AI AUTO v1.09 — Grey akshar hare + bold (13 Nov 2026)
- User: "grey words samajh nahi aate, green dark + bold karo". `cLbl` 167,169,174 → 134,239,172 (chamakdaar hara); `DTxt` / `DRun` me cLbl wala text hamesha bold; Fit bhi bold se naapta. Kaam / niyam wahi. Spread wala sujhaav ab v1.10.

### SAMUSIGNAL AI AUTO v1.08 — Strategy 1 / 2 (13 Nov 2026)
- User: "PERSONAL FX ki Strategy 4 isme Strategy 2 ke roop me; abhi wala Strategy 1".
- Input `Strategy` (default **1** = abhi wala, TP $0.25 / SL $1.50). **2** = 1 + RECOVERY, v7.5 S4 ka port: `S2Debt()` (aaj ke is Magic ke band deal, loss jodo / baad ki jeet ghatao), `S2Adx()` (M15 ADX14), `S2Manage()` har second: SL backup, badhaya hua (SL profit me) → TP $0.50 + lock +$0.20 @ +$0.30; aam trade yogya (bharne ke ≤15 min + ADX ≥25 + baaki ghata > 0) → +$0.25 par SL +$0.10 (ya +$0.20) aur TP $0.50, warna $0.25 par band; broker TP yogya par $0.50.
- Inputs S2_BigTP_Usd 0.50, S2_LockAt 0.30, S2_LockTo 0.20, S2_PreLock 0.10, S2_FastMin 15, S2_AdxMin 25. Push "SAMUSIGNAL AI AUTO S2: ..." sirf recovery / lock par (TP / SL push pehle jaisa OnTradeTransaction se).
- Dashboard news dabbe me line: "STRATEGY 2 RECOVERY: ON - baaki ghata $x" / "taiyaar" / "STRATEGY 1".
- Spread wala sujhaav ab v1.09.

### SAMUSIGNAL AI AUTO v1.07 — Bade akshar (13 Nov 2026)
- User (v1.06 screenshot): "sahi hai, par words itne baarik ki dikhte nahi" (Toolbox khula = aadhi oonchai).
- `SetFont`: design size ≤13 wale akshar × `TextScale` (input, 1.4; 0.8–2.0), asli size kam se kam 10 (pehle 7). Pill / button text 12→14. News dabbe ki lambi lines `Fit` se katti hain; scan tile `28|18|AI 5|2 ok`.
- Dabbe / meter / ghadi / niyam wahi. Spread wala sujhaav ab v1.08.

### SAMUSIGNAL AI AUTO v1.06 — Chaudi screen poori bhare (13 Nov 2026)
- User (PC screenshot): dashboard 960×640 (3:2) tha, chaudi window me beech me chhota + side kaali.
- Ab `g_Kx` (1.0–2.0): oonchai se scale, bachi chaudai me saari x-jagah / dabbe ki chaudai phailti; meter (DGauge) apni jagah par gol hi bante, akshar ka size wahi. Click hit-test bhi `g_Kx` se. Input `WideFit` (true). Mini patti / PanelScale>0 par purana jaisa.
- Saath me user ko bataya: Ctrl+T / Ctrl+M / Ctrl+N + F11 se chart ko zyada jagah.

### SAMUSIGNAL AI AUTO v1.05 — Har scan ka phone push (13 Nov 2026)
- User ne option **b** chuna: har 15m scan ke baad MT5 push — `AI AUTO 11:47 | 2 signal | laga: NZDUSD SELL | SKIP: GBPJPY SELL trend`; signal na mile to `koi signal nahi | achhe 19, AI ne dekhe 5, sahmat 0`.
- Sirf trade samay me (07-17, 20-22 IST), Sat / Sun nahi, PAUSE / din band par nahi. Scan fail (`ok:false`, jaise Data Feed band) par ek hi baar push, theek hone tak.
- Input `ScanPushOn` (true). Trade ke niyam me koi badlav nahi.
- **Trend niyam dheela karna (sujhaav 1 / 2 / 1+2) — user ne PENDING rakha.**

### SAMUSIGNAL AI AUTO v1.04 — Trade samay + 15m trend jaanch (12 Nov 2026)
- Wajah: CADJPY BUY LIMIT 112.164 (demo, 11 Nov ~23:45 IST bhara) — signal ke baad M5 par trend neeche palat gaya, LIMIT girte bhaav me bhar gaya (~-$0.91, SL nahi laga tab tak). User ne sirf sujhaav A (trend jaanch) Final kiya + trade samay.
- (1) `TradeWindows` = "07:00-17:00,20:00-22:00" (IST). Bahar: naya signal SKIP ("trading samay ke bahar (agla 20:00 IST)"), EA ke saare pending CANCEL (samay khatam), chalu trade apne TP / SL tak. Firebase state stop=true -> scanner AI nahi poochhta. Dashboard: "SAMAY BAHAR" + "naya trade 20:00 IST se" / "trade samay 17:00 IST tak".
- (2) `TrendRecheck` (15m EMA `TrendEMA`=21, band candle): BUY pending cancel jab aakhri band 15m close < EMA aur EMA neeche jhuka (EMA[1] < EMA[2]); SELL ulta. Har 10 sec jaanch (15m candle band hone par badalta hai); signal ke waqt hi aisa ho to SKIP "trend: ...". iMA handle har symbol ka cache. Data taiyar na ho to rok nahi.
- (3) `MaxSpreadPctOfTP` default 25 -> **60** (user). News rok 60 min pehle / baad alag se wahi chalta hai. Badlav SIRF is naye EA me (PERSONAL FX nahi chhua).
- B (tez girawat), C (LIMIT 30 min), D (raat JPY) NAHI bane. Spread ka pakka hal ab **v1.05**.

### SAMUSIGNAL AI AUTO v1.03 — Dashboard poori screen (12 Nov 2026)
- v1.02 VPS par compile + chal gaya; user: "full screen show hona chahiye". Ab PanelScale = 0 (default) = chart ke size se apne aap (min(W/960, H/640)), beech me; FullScreen=true par CHART_SHOW=false + background dashboard jaisa (EA hatane / mini par wapas). CHARTEVENT_CHART_CHANGE par dobara size. Mini patti = poori chaudai, upar.
- Bug fix: TimeToString(.., TIME_SECONDS / TIME_MINUTES) sirf "hh:mi(:ss)" deta hai — v1.02 me StringSubstr(11) se beech ki IST ghadi aur server time khaali the. Meter ka bada ank sui ke neeche (cy+42).
- Spread ka pakka hal ab **v1.04**.

### SAMUSIGNAL AI AUTO v1.02 — Dashboard "Twin Gauge" (design 4) (11 Nov 2026)
- User ne 6 design me se **4 (Twin Gauge)** chuna (canvas: claude.ai/artifact/Qtj8HhVKd25Q9gPoxhSoRB). "Baaki mat banana" — sirf ye panel; trade ke niyam me koi badlav NAHI.
- CCanvas (OBJ_BITMAP_LABEL "SSA_DASH", 960x640 x PanelScale 0.8): profit meter ($0 -> DailyTargetUsd), loss meter (0 -> MaxLossesPerDay, aakhri khaana laal), beech me IST ghadi + server + session + halat (CHALU / AAJ BAND / PAUSE / ALGO BAND / NET ERROR / BAND (REAL)) + DEMO/REAL + agla scan countdown; 4 khaane (TP/SL + jeet %, open / pending + floating, scanner aakhri scan, spread aakhri signal ka); aaj ke signal ki patti (lage / spread / news / 1-pair / baaki — terminal GlobalVariables `SSA<magic>_<din>_<pl|sp|nw|pr|ot|in>`); open trades (5 tak, pending ka bacha min); agli High news (36 ghante, har 10 min) ya "news rok abhi chalu"; niyam; ALGO / FIREBASE / REAL LOCK; aakhri signal + nateeja.
- Buttons: **PAUSE / RESUME** (naya order nahi; GlobalVariable `SSA<magic>_pause`, restart me bhi; Firebase state stop=true + paused, scanner AI nahi poochhta), **CANCEL PENDING** (2 baar dabana, 4 sec me), **-/+** chhoti patti (mini).
- Inputs: PanelOn (false = purana Comment text), PanelScale, PanelX, PanelY. Sab text ASCII (MetaEditor encoding).
- Compile yahan nahi hota — VPS Helper card me dekhna (CCanvas LineThick / FontSet).
### Baaki
- Spread ka pakka hal ab **v1.03** (pehle v1.02 kaha tha) — "Final" ka intezaar. TP -> SL trail — faisla baaki.

### SAMUSIGNAL AI AUTO v1.01 — Inputs ke naam saaf (11 Nov 2026)
- MT5 input ka note naam ki jagah dikhata hai — v1.00 me FirebaseAuth "News Pusher / Data Feed EA wala hi" aur TP / SL dono "$ per 0.01 lot" dikhte the. Ab: "FirebaseAuth (News Pusher wala hi)", "TP $ (0.01 lot par)", "SL $ (0.01 lot par)" ... Kaam me koi badlav nahi.
- VPS par chalu (11 Nov 22:36 IST, demo 434476133, XAUUSDm M15 chart). Scanner install ho gaya (test: 28 pair, AI 5, sahmat 2). Pehle 2 signal (22:46) spread filter se SKIP (18 / 21 pts > 9 / 10). User faisla: spread 25% hi rahega (A) — 2-3 din dekhna kitne trade lagte hain.
- config.json fix (scanner): Notepad me quote / comma chhoote to bhi keys padh leta hai.

### SAMUSIGNAL AI AUTO v1.00 + VPS Scanner v1.00 — AI sahmat par auto LIMIT (11 Nov 2026, DEMO)
- User ki strategy: XAUUSD / BTCUSD chhod kar sirf AI sahmat; TP $0.25 / SL $1.50 (0.01 lot); 1 pair 1 trade (band hone par naya); jitne pair sahmat sab; High news 60 min pehle - 60 min baad naya order nahi + EA ke pending cancel; spread filter; din me 4 loss ya $5 profit -> din band (chalu trade TP / SL tak chalte hain); LIMIT 60 min. User ke faisle: rasta B (VPS scanner), LIMIT, 0.01, chalu trade chalne do, DEMO.
- **Scanner** `vps-scanner/scanner.mjs` (Node 22, `C:\SamuScanner`, Task Scheduler har 1 min, har 15m slot me ek scan, candle ke 25 sec baad): app ka engine GitHub Pages (`SAMUSIGNAL-AI/src/{symbols,data,engine,ai}.js`) se har 6 ghante taaza (app badle to scanner bhi), MT5 feed se 15m + 1H, Grade A/B + 15m/1H saath, top 5 par `aiCheck` (60 min cache, roz `aiPerDay` 300), sahmat + bharosa >= 70 -> `/samuai/auto/sig/<a+base36 ms>` {sym, dir, entry, sl, grade, conf, why, live, at, exp}. Ek signal 2 din tak dobara nahi. Halat `/samuai/auto/scan`. EA ki `/samuai/auto/state` padhta hai: busy / news pair par AI nahi; EA 10 min chup ya din band -> scan chhodta hai. Khud ka naya version raw GitHub se (6 ghante). Keys sirf VPS ki `config.json` me. `--test` = likhta nahi, dikhata hai.
- **Install**: `vps-scanner/install.ps1` (ek line PowerShell): portable Node v22.11.0, config.json Notepad me (gKey + fbAuth user khud), task "SamuScanner", test scan.
- **EA** `SAMUSIGNAL AI AUTO v1.00.mq5` (magic 7310001, comment "SSA"+sig id): har 5 sec `/samuai/auto/sig?orderBy="$key"&limitToLast=30`; jis par `st` nahi use nipatata: PLACED / SKIP (wajah) / ERROR, pending hatane par CANCELLED / EXPIRED. TP / SL doori = $ / (OrderCalcProfit se $ per price per lot x 0.01). Spread > TP doori ka 25% -> SKIP. BUY LIMIT entry ask se neeche hona chahiye (warna SKIP). Din = broker server din, EA ke deals se (loss = DEAL_PROFIT < 0 wala exit). Har 30 sec `/samuai/auto/state` {t, stop, why, losses, net, open, pend, busy[], news[], status} (balance / login NAHI). Push: lagaya / bhara / TP-SL + aaj ka hisaab / din band / news cancel. REAL account par AllowReal=false -> koi order nahi.
- Test (yahan): scanner nakli Firebase + nakli Gemini ke saath — sahmat signal likha, ek slot me ek hi scan. EA ka compile yahan nahi hota -> VPS Helper card me compile result dekhna.
### Baaki
- VPS par install + DEMO chart par EA lagana (user). 1-2 hafte demo nateeja, phir REAL ke liye alag "Final".
- Spread asal hisaab me: paper ($0.25) me spread nahi tha; demo se asli tasveer milegi.
