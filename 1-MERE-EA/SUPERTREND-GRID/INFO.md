# SUPERTREND GRID

| | |
|---|---|
| Latest version | **v2.08** |
| Symbol | XAUUSD |
| Status | ⚪ 30 Oct 2026 ke baad update nahi |
| Code files | 9 (folder `code/`) |

## Strategy (short me)
M1 Supertrend + $10 grid basket; Max DD par LOCK (LOCK+TP mode), 30% reserve, Cockpit dashboard.

## Sab versions

| File | Date | Kahan se mila |
|---|---|---|
| `SUPERTREND GRID v2.08.mq5` | 2026-10-30 | Samusignal · main |
| `SUPERTREND GRID v2.07.mq5` | 2026-10-29 | Samusignal · main |
| `SUPERTREND GRID v2.06.mq5` | 2026-10-29 | Samusignal · main |
| `SUPERTREND GRID v2.05.mq5` | 2026-10-29 | Samusignal · main |
| `SUPERTREND GRID v2.04.mq5` | 2026-10-29 | Samusignal · main |
| `SUPERTREND GRID v2.03.mq5` | 2026-10-29 | Samusignal · main |
| `SUPERTREND GRID v2.02.mq5` | 2026-10-29 | Samusignal · main |
| `SUPERTREND GRID v2.01.mq5` | 2026-10-29 | Samusignal · main |
| `SUPERTREND GRID v2.00.mq5` | 2026-10-29 | Samusignal · main |

## Code header — `SUPERTREND GRID v2.08.mq5`

```
//+------------------------------------------------------------------+
//|                                   SUPERTREND GRID v2.08.mq5      |
//|              Ankush New Vision - M1 Supertrend + $10 grid basket |
//+------------------------------------------------------------------+
//| CHANGELOG                                                        |
//| v2.08 (30-Oct-2026) - Ankush: lock wali trade par TP dikhna       |
//|  chahiye. Default InpDDMode ab LOCK+TP (har ulti trade TP $5,     |
//|  round 7 6 5 4 3). Pehle se khuli lock trade (bina TP) par bhi    |
//|  EA TP laga deta hai                                              |
//| v2.07 (29-Oct-2026) - COCKPIT DASHBOARD (Ankush ne 6 me se chuna)|
//|  Badi IST ghadi (second ke saath, server time, session), TREND,   |
//|  MASTER CAUTION (emergency par laal blink + chart ke beech bada   |
//|  flash + awaaz; click = OK), bade number (basket / daily / cycle /|
//|  reserve), 20 khane ka DD gauge, lights (news spread algo weekend |
//|  lock spike), status + PAUSE / CLOSE ALL, reserve USE box.        |
//|  Timer 0.5 sec (blink). Trading niyam v2.06 jaise                 |
//| v2.06 (29-Oct-2026) - 30% RESERVE (Ankush): har cycle ke profit   |
//|  ka 30% reserve me (pichhla loss pehle pura hota hai). AUTO lot / |
//|  din target sirf baaki balance par. Panel [6] RESERVE: kitna      |
//|  bacha, kitna use kiya; box me rakam likho -> USE = utna trading  |
//|  me. Use na karo to reserve pada rahe. Ye usi account me kagzi    |
//|  hisaab hai (MT5 EA alag account me paisa nahi bhej sakta)        |
//| v2.05 (29-Oct-2026) - Ankush ke saath tay:                        |
//|  1. Supertrend TF chuno: M1 / M5 / M15 / M30 (default M1). Upar   |
//|     wale TF ka filter (default M15) - OFF                         |
//|  2. AUTO lot: har $2000 balance par 0.01 ($10,000 = 0.05). Basket |
//|     shuru par tay, poore basket me wahi. Trailing $ (2 / 1 / 1)   |
//|     aur lock TP 0.01 ke hisaab, lot ke saath badhte               |
//|  3. Spread filter: spread > 0.50 -> naya basket / grid nahi       |
//|  4. Weekend: Shukra 3 PM IST ke baad se Somvar 7 AM IST tak naya  |
//|     basket nahi (chalu basket chalta rahe)                        |
//|  5. Push alert (MT5 mobile): Max DD lock / band, cycle profit,    |
//|     din ka target, spike trade                                    |
//|  6. SPIKE: 5 min me basket ke khilaf $30 -> basket ke kul lot     |
//|     jitni EK ulti trade, TP price $5. Khuli rahe tab grid /       |
//|     trailing ruke                                                 |
//|  7. News ke samay grid trade bhi nahi (InpNewsBlockGrid)          |
//| v2.04 (29-Oct-2026) - CYCLE PROFIT $50 (Ankush): basket shuru par |
//|  balance note. Cycle ka kul (band deal + khuli trade) >= +$50 ->  |
//|  sab band, cooldown, naya basket. Lock me atka ho tab bhi isi se  |
//|  bahar. Input InpCycleProfit                                      |
//| v2.03 (29-Oct-2026) - LOCK+TP ghatta hua (Ankush): pehle round me |
//|  basket jitni ulti trade (7), sab TP $5. Saari TP par band ->     |
//|  agle round me ek kam (6), phir 5, 4, 3 (InpLockMinTrades), phir  |
//|  wapas 7 se: 7 6 5 4 3, 7 6 5 4 3 ...                            |
//| v2.02 (29-Oct-2026) - DD par 3 vikalp (InpDDMode, Ankush):        |
//|   0 CLOSE   : sab band + aaj band                                 |
//|   1 LOCK    : (default) utni hi ulti trade, faisla haath se       |
//|   2 LOCK+TP : utni hi ulti trade, har ek ka TP $5 (InpLockTP).    |
//|               Saari ulti trade TP par band -> utni hi phir khulti |
//|               hain, aise hi chalta rahe. Rokna = CLOSE ALL        |
//| v2.01 (29-Oct-2026) - Ankush: Max DD $500, aur DD par band karne  |
//|  ki jagah LOCK: basket ki jitni trade (jaise 5 Buy x 0.01) utni   |
//|  hi ulti trade (5 Sell x 0.01). Lock ke baad EA grid / trailing   |
//|  nahi karta - faisla haath se (CLOSE ALL). Lock wali ulti trade   |
//|  haath se band karo to EA basket phir sambhalta hai              |
//| v2.00 (29-Oct-2026) - NAYI STRATEGY (SUPERTREND HEDGE ki jagah,  |
//|  Ankush): hedge poora hata, grid / averaging                      |
//|  1. Entry  : M1 Supertrend (ATR 10, x3, band candle) jis taraf,   |
//|              nayi M1 candle par 0.01                              |
//|  2. Grid   : pehli entry se har $10 ulta -> usi taraf ek aur 0.01 |
//|              (4000 Buy -> 3990, 3980 ... ), kul 7 trade tak       |
//|  3. Basket : sab trade ka kul profit +$2 -> $1 lock, phir sabse   |
//|              unche profit se $1 peeche lock chale (trailing).     |
//|              Fixed TP nahi. Lock server par SL bhi (sab trade par |
//|              ek hi price) - VPS band ho tab bhi                   |
//|  4. Max DD : basket -$40 -> sab band, aaj band (RESUME se hatao)  |
//|  5. Band hone ke baad 5 min cooldown, phir M1 Supertrend ki       |
//|     mojooda disha me naya basket                                  |
//|  6. Din    : target account balance ka 1% (din ki shuruaat ka)    |
//|  Pehle jaisa: news filter, manual close bhi ginti me, dashboard,  |
//|  PAUSE / RESUME, CLOSE ALL. Naya Magic (hedge EA se alag)         |
//+------------------------------------------------------------------+
```

## Build log (purani STATE.md files se)

### SUPERTREND GRID v2.08 — lock trade par TP (30 Oct 2026)

- **Live (demo $10,000, v2.07):** 3 Buy × 0.05 (4007.155 / 3997.126 / 3987.119, $10 grid sahi) → 3977.8 par khula loss −$300 → **DD LOCK**: 3 Sell × 0.05 (`STG_LOCK`), bina TP. Lock −$300 par laga → Ankush ki setting me Max DD 300 lagti hai (default 500).
- **Ankush:** TP dikhna chahiye.
- **Fix:** default `InpDDMode` ab **LOCK+TP** (har ulti trade TP $5 = 5.00 price, round 7 6 5 4 3). Pehle se khuli lock trade bina TP ho (purana version / mode badla) to EA TP laga deta hai; price TP ke paar ho to band.

### SUPERTREND GRID v2.07 — Cockpit dashboard (29 Oct 2026)

- **Ankush:** dashboard alag / unique chahiye — rang, ghadi, emergency par screen par flash. 6 preview banaye (Design canvas artifact: Neon Cyber, Cockpit, Light Desk, Matrix Terminal, Top Strip, Gold Luxe) → Ankush ne **Cockpit** chuna.
- **Panel (960 px design, chart ki chaudai me scale):** Row1 badi IST ghadi (second, din / tareekh, server time, session) + TREND + **MASTER CAUTION** · Row2 bade number BASKET P&L / DAILY / CYCLE / RESERVE · Row3 **DD gauge** 20 khane (hara / amber / laal) · Row4 lights NEWS / SPREAD / ALGO / WEEKEND / LOCK / SPIKE · Row5 status + PAUSE / CLOSE ALL · Row6 avg / agla grid / lock + reserve USE box. Fonts Consolas + Arial.
- **Alert:** `Notify(msg, level)` — 2 = laal (Max DD lock / band, spike): master caution laal blink, chart ke beech bada flash 15 sec, `alert2.wav`, click = OK · 1 = hara (cycle profit, din target) 60 sec. Timer 0.5 sec.

### SUPERTREND GRID v2.06 — 30% reserve (29 Oct 2026)

- **Ankush:** jo profit aaye uska 30% emergency ke liye alag; panel par dikhe kitna bacha hai aur kitna use karna hai; use na karo to pada rahe ($10k → $20k ho jaaye tab bhi).
- **Sach (bataya):** MT5 EA paisa alag account me nahi bhej sakta (Exness Personal Area → Transfer haath se). Isliye **usi account me kagzi reserve** chuna gaya.
- **Kaise:** har cycle band → us cycle ka P/L (`CSTART` se) → pichhla loss (`RCARRY`) pehle pura, baaki ka **30%** `RES` me (push alert). AUTO lot aur din target sirf **Trading balance = balance − reserve** par. Panel [6] RESERVE: bacha / use kiya / trading balance + box me $ likho → **USE** (reserve se utna trading me, reserve se zyada nahi). Inputs `InpReserve`, `InpReservePct`.
- Kagzi hai → margin call / stop-out me broker poora balance use karta hai; asli suraksha ke liye haath se transfer.

### SUPERTREND GRID v2.05 — TF chuno, AUTO lot, spread / weekend / push / spike (29 Oct 2026)

- **Ankush ke saath tay:**
  - Supertrend TF chuno: **M1** (default) / M5 / M15 / M30. Upar wale TF ka filter (default M15) **OFF** — Ankush: M1 par basket band hokar naye trend se shuru hota hai, dono taraf trade aayenge.
  - **AUTO lot:** har **$2000** balance par 0.01 ($10,000 = 0.05), basket shuru par tay. Trailing ($2 / $1 / $1) aur lock TP ($5) 0.01 ke hisaab, lot ke saath x badhte. Max DD $500, cycle $50, din 1% — account ke hisaab, nahi badhte.
  - **Spread filter:** spread > 0.50 → naya basket / grid nahi.
  - **Weekend:** Shukra **3 PM IST** ke baad se Somvar **7 AM IST** tak naya basket nahi (chalu basket chalta rahe).
  - **Push alert:** Max DD lock / band, cycle profit, din ka target, spike.
  - **SPIKE:** pichhle 5 min (M1) me basket ke khilaf **$30** → basket ke kul lot jitni **ek** ulti trade, **TP price $5** (0.05 lot par $25). Khuli rahe tab grid / trailing / Max DD lock ruke. Agla spike kam se kam 5 min baad.
  - **News ke samay grid bhi nahi** (`InpNewsBlockGrid`, default ON).

### SUPERTREND GRID v2.04 — cycle profit $50 (29 Oct 2026)

- **Ankush:** kabhi atak jaaye (lock) to jab opening balance se +$50 ho jaaye, saare trade band, naya basket / naya cycle.
- **Badlav:** `InpCycleProfit` 50: basket ki pehli trade se ab tak ki band deals (lock ki TP wali Sell bhi, manual close bhi) + khuli trade ≥ +$50 → CloseAll → cooldown → naya basket. Panel [1] me naya row "CYCLE P&L x / +$50".

### SUPERTREND GRID v2.03 — LOCK+TP round 7 6 5 4 3 (29 Oct 2026)

- **Ankush:** DD par pehle round 7 Sell (basket jitni), sab TP $5; market aur neeche → sab band → agle round 6, phir 5, 4, 3, phir wapas 7 — 7 6 5 4 3, 7 6 5 4 3 ...
- **Badlav:** mode 2 LOCK+TP me har round ek kam (`InpLockMinTrades` 3 tak), phir basket jitni se dobara. Round GV `LOCKK`. Status: "LOCK+TP round k".
- **⚠️ Hisaab (Ankush ko bataya), 7 Buy:** har $5 neeche wale round me net = (Sell k − 7) × $5 → 7: 0 · 6: −5 · 5: −10 · 4: −15 · 3: −20 → ek poora chakkar ($25 neeche) ≈ **−$50** aur. Kam Sell = basket ki disha me khula exposure → market palte to tezi se wapas, na palte to DD badhta. Basket ka apna exit lock me nahi — CLOSE ALL.

### SUPERTREND GRID v2.02 — DD par 3 vikalp (29 Oct 2026)

- **Ankush (soch rahe hain, vikalp chahiye):** Max DD $500 par jitni Buy (jaise 7 × 0.01) utni Sell, har Sell ka TP $5; market aur neeche gaya to 7 Sell TP par band → phir 7 Sell, aise hi chalta rahe.
- **Account:** Ankush ise **$10,000** balance par chalayenge → $500 DD = 5%, stop-out ki chinta nahi (pehle wali $81 wali chetavani demo ke liye thi).
- **`InpDDMode`:** 0 CLOSE (sab band + aaj band) · **1 LOCK (default)** · 2 LOCK+TP (ulti trade ka TP `InpLockTP` $5; saari TP par band → utni hi phir; rokna = CLOSE ALL).
- **⚠️ Hisaab (Ankush ko bataya):** LOCK+TP me har $5 neeche: Sell +$35 book, Buy −$35 aur khule → equity wahi; phir upar aaye to Buy +$35, nayi Sell −$35 → equity wahi. Yani equity lagbhag jam jaati hai, har nayi 7 Sell par spread (~$1.75) jaata hai, basket kabhi khud band nahi hota — sirf "loss book + profit book" ka roop badalta hai.

### SUPERTREND GRID v2.01 — Max DD $500 par LOCK (29 Oct 2026)

- **Ankush:** Max DD $500, aur DD pahunchne par jitni Buy trade chalu hain utni hi Sell trade lagni chahiye.
- **Badlav:** `InpMaxDD` 40 → **500**; naya `InpDDLock` (default true): DD par sab band karne ki jagah basket ki har trade ke saamne ek ulti trade (5 Buy × 0.01 → 5 Sell × 0.01, comment `STG_LOCK`). Lock ke baad EA grid / trailing nahi karta — faisla haath se (CLOSE ALL). Lock wali ulti trade haath se band ho to EA basket phir sambhalta hai. `InpDDLock` false = purana (sab band + aaj band).
- **⚠️ Ankush ko bataya:** $81 account par $500 DD kabhi nahi aayega — usse pehle broker ka stop-out. 7 trade tak (0.07 lot, −$60) khula loss ~−$210 = account khatm. $500 tabhi matlab ka jab account bada ho.

### SUPERTREND GRID v2.00 — nayi strategy, hedge ki jagah grid (29 Oct 2026)

- **Ankush:** hedge wala achha nahi chal raha (demo ~$98 → ~$81). Supertrend se entry wahi, baaki badlo.
- **Niyam (Ankush ke saath tay):**
  - Entry: **M1** Supertrend (ATR 10, ×3, band candle) ki disha, nayi M1 candle par **0.01**.
  - Grid: pehli entry se har **$10** ulta → usi disha me ek aur 0.01, **kul 7 trade** tak.
  - Basket: kul profit **+$2** → **$1 lock**, phir sabse unche profit se **$1 peeche** trailing. Fixed TP nahi. Lock ka SL server par bhi (sab trade par ek hi price, avg + lock / lots).
  - **Max DD $40** (basket) → sab band, aaj band (RESUME se hatao).
  - Band hone ke baad **5 min cooldown**, phir M1 Supertrend ki mojooda disha me naya basket.
  - Din ka target: din ki shuruaat ke balance ka **1%**.
  - Pehle jaisa: news filter (USD ±30), manual close ginti, dashboard, PAUSE/RESUME, CLOSE ALL. Naya Magic **26102901**, GV prefix `STG2_`.
- **⚠️ Ankush ko bataya:** $10 gap par 3 trade (−$20) ke baad price ~−$23 par hi loss −$40 → Max DD $40 me grid asal me ~3 trade tak; 7 trade tak −$210 khula loss (account ~$81).
- **Pending (baad me):** 5 min me $30 ek-tarfa chaal → ulti disha me basket jitne lot ka ek trade, TP $5 — Ankush ne abhi rok diya.
- **Baaki:** VPS par compile (yahan compile nahi) · Strategy Tester real ticks · demo.
