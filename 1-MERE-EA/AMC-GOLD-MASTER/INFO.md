# AMC GOLD MASTER

| | |
|---|---|
| Latest version | **v1.01** |
| Symbol | XAUUSD |
| Status | 🔴 Pehli shaam ke baad 'successful nahi' (bade loss) |
| Code files | 2 (folder `code/`) |

## Strategy (short me)
GrowthMasters (khareeda hua gold EA) ke style me apna EA, Cockpit dashboard.

## Sab versions

| File | Date | Kahan se mila |
|---|---|---|
| `AMC GOLD MASTER v1.01.mq5` | 2026-10-30 | Samusignal · main |
| `AMC GOLD MASTER v1.00.mq5` | 2026-10-30 | Samusignal · main |

## Code header — `AMC GOLD MASTER v1.01.mq5`

```
//+------------------------------------------------------------------+
//|                                       AMC GOLD MASTER v1.01.mq5  |
//|                 Ankush New Vision - M5 candle momentum gold EA   |
//+------------------------------------------------------------------+
//| CHANGELOG                                                        |
//| v1.01 (30-Oct-2026) - COCKPIT dashboard + JOURNAL                |
//|  - Comment ki jagah Cockpit panel (SUPERTREND GRID jaisa):       |
//|    IST ghadi + server + session | SIGNAL (agli candle ki disha  |
//|    + countdown) | MASTER CAUTION (SL laga = laal blink + chart   |
//|    ke beech flash + awaaz; jeet / 5 trade poore = hara)          |
//|    TRADE P&L | DAILY (x/5 trade) | LOCK | RISK                   |
//|    RISK GAUGE (khula loss vs 1 trade ka risk, 20 khane)          |
//|    Lights: TRADES / SPREAD / ALGO / TIME / LOCK / DAY             |
//|    Status + PAUSE / CLOSE ALL buttons, niche BAL/EQ/entry/SL/TP  |
//|  - JOURNAL: MQL5\Files\AMC_GM_journal_<account>.csv              |
//|    har candle ka faisla (ENTRY / SKIP + kaaran), har LOCK, har   |
//|    band trade (result, peak, worst, kitni der) - aage badlav ke   |
//|    liye. Experts log me bhi.                                      |
//|  - Push notification (InpPush) SL / jeet / din poora par          |
//|  - FIX: 'lock fail code 10011' - SL modify bahut jaldi-jaldi      |
//|    (har tick + 0.5 sec timer) server mana karta tha. Ab ek modify |
//|    ke baad 1 sec, fail ke baad 3 sec ruk kar hi agla modify        |
//|  - Strategy wahi v1.00 wali (koi badlav nahi)                     |
//| v1.00 (30-Oct-2026) - pehla build                                |
//|  GrowthMasters (purchased) ke 4 din / 20 trade ke observation se |
//|  - ENTRY: har M5 candle khulte hi (pehle 30 sec me), sirf jab     |
//|    apna koi trade khula na ho. Pichhli candle HARI = BUY,         |
//|    LAAL = SELL, doji (body < 0.10) = skip                         |
//|  - SL: pichhli candle ke low (BUY) / high (SELL) se 0.30 bahar,    |
//|    kam se kam 1.00, 10.00 se bada = trade skip                    |
//|  - TP: SL doori x 1.5 | LOT: balance ka 1% risk                   |
//|  - LOCK ($): profit $2 par SL = +$1, phir har +$1 par lock +$1     |
//|  - Din me max 5 trade (server din, 00:00 se)                      |
//+------------------------------------------------------------------+
```

## Build log (purani STATE.md files se)

### AMC GOLD MASTER v1.01 — Cockpit dashboard + journal (30 Oct 2026)

- **Ankush:** v1.00 VPS par laga diya; dashboard SUPERTREND GRID wala **Cockpit** jaisa chahiye, aur tracking rakhni hai ki EA kaise chal raha hai (aage badlav ke liye).
- **Panel (Cockpit, 960 px design, chart me fit):** IST ghadi + server + session · SIGNAL (chalti candle ki disha = agla trade + countdown) · MASTER CAUTION (SL laga = laal blink + chart ke beech flash + awaaz, click = OK; jeet / din poora = hara) · TRADE P&L (side, lot, peak) · DAILY (x/5 trade) · LOCK (pakka $) · RISK / TRADE · RISK GAUGE (khula loss vs 1 trade risk, 20 khane) · lights TRADES / SPREAD / ALGO / TIME / LOCK / DAY · status + PAUSE / CLOSE ALL (REAL par confirm) · ENTRY/SL/TP ya BAL/EQ.
- **Journal:** `MQL5\Files\AMC_GM_journal_<acc>.csv` — START (settings), har candle ENTRY (candle O/H/L/C, SL doori, spread, risk) ya SKIP (kaaran), LOCK, CLOSE (SL/TP/lock, peak, worst, kitni der), PAUSE/RESUME. Push notification (InpPush).
- **Investor Account Watcher v1.06:** journal file ko GitHub `INVESTOR-ID/data/<acc>/AMC_GM_journal_<acc>.csv` par bhejta hai (badle to, har 5 min) — Claude yahin se padh ke analysis karega. Watcher aur AMC **same terminal** me hon (MQL5\Files same).
- Strategy v1.00 jaisi hi (koi badlav nahi). Magic 20261030.

### AMC GOLD MASTER v1.00 (30 Oct 2026)

- **Kahan se:** GrowthMasters (Ankush ne kharida) ke 4 din / 20 trade (account 434151546, magic 20261014) ka observation.
- **Rules:** har M5 candle khulte hi (pehle 30 sec) entry, sirf jab apna trade khula na ho · pichhli candle hari = BUY, laal = SELL, doji (body < 0.10) skip · SL = pichhli candle low/high ± 0.30 (min 1.00, 10.00 se bada = skip) · TP = SL x 1.5 · lot = balance ka 1% risk · lock: profit $2 par SL +$1, phir har +$1 par lock +$1 (fixed $, GrowthMasters jaisa; `InpLockPerLot` ON = 0.01 lot ke hisaab) · din me max 5 trade (server 00:00 se).
- **Magic 20261030.** Extra suraksha default OFF: day loss %, day target %, max spread.
- **Dhyan:** 1% risk vs ~$10 avg jeet (10k par) — ek pura SL ≈ 10 jeet. Pehle DEMO.
- **Baaki:** GrowthMasters ka SL buffer feed offset ki wajah se pakka nahi (0.30 andaza); 1–2 hafte aur data se pura-SL ki dar dekhni hai.
