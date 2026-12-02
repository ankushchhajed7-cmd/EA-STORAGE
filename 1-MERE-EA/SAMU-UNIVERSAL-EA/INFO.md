# SAMU Universal EA (Step Basket)

| | |
|---|---|
| Latest version | **v1.04** |
| Symbol | XAUUSD |
| Status | 🟡 PAPER mode default (Backtest Lab ke saath) |
| Code files | 5 (folder `code/`) |

## Strategy (short me)
SAMU Backtest Lab ki strategy JSON padh kar chalta hai. Step Basket $10 FINAL: Supertrend se pehli trade, har $5 par nayi trade, $10 basket profit par sab band, daily 1% / SL 5%.

## Zaroori baatein
- QUAD basket (4 EA common $10 exit) 19 Nov ko cancel — iska backtest JSON 6-BACKTEST-LAB me.

## Sab versions

| File | Date | Kahan se mila |
|---|---|---|
| `SAMU Universal EA v1.04.mq5` | 2026-11-19 | Samusignal · main |
| `SAMU Universal EA v1.03.mq5` | 2026-11-19 | Samusignal · main |
| `SAMU Universal EA v1.02.mq5` | 2026-11-19 | Samusignal · main |
| `SAMU Universal EA v1.01.mq5` | 2026-11-19 | Samusignal · main |
| `SAMU Universal EA v1.00.mq5` | 2026-11-19 | Samusignal · main |

## Code header — `SAMU Universal EA v1.04.mq5`

```
//+------------------------------------------------------------------+
//|                                    SAMU Universal EA v1.04.mq5   |
//|  Reads a SAMU strategy JSON (schema samu-strategy/1) and trades  |
//|  it with the same rules as SAMU Backtest Lab                     |
//|  (docs/ENGINE-RULES.md). Gold Luxe full-screen dashboard.        |
//|  v1.04 (19-Nov-2026): Friday stop (filters.friday_stop, IST) +   |
//|  news filter (filters.news, MT5 calendar, USD High, live only).  |
//|  Dono sirf NAYI basket rokte hain; khuli basket TP/SL se chalti. |
//+------------------------------------------------------------------+
```

## Build log (purani STATE.md files se)

### SAMU Universal EA v1.04 + Helper v1.06 — Step Basket $10 FINAL (19 Nov 2026, main → VPS Helper)
- User: Step Basket $10 FINAL VPS pe PAPER test ke liye (SAMU-BACKTEST-LAB v0.6.5/v0.6.6).
- EA v1.04: `filters.friday_stop` (Friday 14:00 IST ke baad + weekend nayi basket nahi) + `filters.news` (MT5 calendar USD High ±30 min, sirf live/paper). Banner FRIDAY STOP / NEWS, info line `News` + `Fri`.
- Helper v1.06: `vps-files/step-basket.json` har terminal ke `MQL5\Files\step-basket.json` me (GitHub pe badle tabhi dobara). FINAL: lot table 0.01×3/0.02×3/0.03×3/0.04, $5 step, max 20, basket +$10 / SL 5%, daily +1% / −5%, Friday 14:00, news on.
- Chart pe v1.03 hata ke **v1.04** lagao (XAUUSDm M1, InpLiveTrading=false, InpAllocBalance=10000 backtest se milane ke liye).
- Helper ka PowerShell code yahan chala ke test nahi hua (pwsh nahi tha) — VPS Helper report me `step-basket.json` ka result dekhna.

### SAMU Universal EA v1.03 — PAPER mode default (19 Nov 2026, main → VPS Helper)
- User: is account par sirf testing / backtest — Universal EA ki asli gold trade nahi chahiye (v1.01 ne 13:29 IST SELL 0.01 XAUUSDm kholi thi, magic 770100; AI AUTO ki nahi thi — AI AUTO XAU exclude karta hai).
- v1.03: `InpLiveTrading = false` (default) → virtual trades, broker ko koi order nahi; dashboard PAPER P/L; log `MQL5\Files\SAMU_UEA_paper_XAUUSDm_770100.csv`.
- Purani asli SELL (magic 770100) EA nahi chhoota → banner warning; haath se band karni hai.
- Chart pe v1.02 / v1.01 hata ke **v1.03** lagao.

### SAMU Universal EA v1.02 — dashboard theek (19 Nov 2026, main → VPS Helper)
- v1.01 VPS pe compile OK + chal raha tha (13:29 IST pehli SELL), lekin laptop (150% DPI, Toolbox khula = chhoti height) pe dashboard bahut chhota / overlap.
- v1.02: DPI factor + compact layout; bada number = **EA P/L** (sirf is EA ke trades); $1000 base aur account equity display se hataye (user: doosre EA ka +/- bhi dikh raha tha). Base > account equity → sirf warning.
- Chart pe v1.01 hata ke **v1.02** lagao (inputs wahi). Basket / peak / day state Global Variables se wapas aata hai.

### SAMU Universal EA v1.01 — purane account pe safe (19 Nov 2026, main → VPS Helper)
- User: VPS pe naya account add karne ki jagah nahi → purane $1000 account pe (doosre EAs ke saath) chart lagayenge.
- **InpOwnMode = true** (default): daily +1% / −5% aur basket SL 1% sirf is EA ke trades + `InpAllocBalance` ($1000) se; doosre EAs ka P/L asar nahi.
- **InpMinMarginLevel = 300**: trade ke baad margin level 300% se neeche → nayi trade nahi. **Magic clash**: 770100 pe doosre EA / symbol ki trade (khuli ya 30 din) → trade band + laal banner.
- Chart: XAUUSDm **M1**, Hedging account. v1.00 file bhi pada hai (compile hoga), lagana **v1.01** hai.

### SAMU Universal EA v1.00 — VPS Helper se pehli baar (19 Nov 2026, main → VPS Helper)
- Source repo: **SAMU-BACKTEST-LAB** (`ea/SAMU Universal EA v1.00.mq5`); yahan sirf deploy copy. Rules = Backtest Lab engine (`docs/ENGINE-RULES.md` wahan).
- Helper JSON copy nahi karta → `MQL5\Files\step-basket.json` na ho to EA built-in Step Basket (preset B) se chalta hai, banner pe likha aata hai.
- Compile pehli baar VPS pe ho raha hai (cloud me MT5 nahi tha) → result COPY tab → VPS Helper me dekhna; error ho to SAMU-BACKTEST-LAB me v1.01.
- Chart: XAUUSDm **M1**, Magic 770100 (default). Pehle demo / Strategy Tester; live se pehle app ke backtest se milana.

### Decisions (Step Basket)
1. Supertrend (M15, ATR 10, ×3.0, closed bar) sirf **pehle trade** ki direction decide karta hai
2. Pehla trade TP $5 price; doosra trade khulte hi TP hat jaata hai
3. Grid $5: sabse neeche entry se $5 neeche SELL, sabse upar entry se $5 upar BUY
4. Lot table: 1–3 = 0.01, 4–6 = 0.02, 7–9 = 0.03, 10–12 = 0.04; max 12, uske baad sirf TP/SL ka wait
5. Basket presets (on/off pieces):
   - **A**: TP +$10, SL nahi, trailing nahi
   - **B**: SL 1% (basket start ka balance), trailing +$10 start / $5 drop
   - **C**: TP +$10 + SL 1%
   - Final choice data se: teeno ko Worst-case path pe compare karenge
6. Daily target 1% / loss 5% (day-start equity). Hit → sab close, us din band, 07:00 IST reset
7. Reset ke waqt khuli basket chalti rahegi (`open_basket_at_reset: keep`)
8. Swap/commission = 0 (Phase 1)
9. (v0.2.0) Jab tak sirf pehla trade hai aur uska TP laga hai, usi side ka grid trade nahi khulta. Warna spread ki wajah se +$5 pe TP se pehle naya BUY khul jaata aur TP kabhi hit nahi hota
10. (v0.2.0) Nayi basket sirf naye M1 bar ke open pe khulti hai (EA bhi yahi karega)
11. (v0.2.0) Supertrend ATR = SMA (MT5 iATR) default; `rma` option. (19 Nov: Ankush ne default = SMA confirm kiya)
15. (EA v1.03) Default PAPER mode — live chart pe sirf virtual trades; asli trade sirf InpLiveTrading = true se (Ankush ka faisla: backtest / testing account pe koi asli trade nahi)
14. (EA v1.00) EA strategy JSON `MQL5\Files\step-basket.json` se padhta hai (Common folder optional). Config galat ho to live chart pe CONFIG ERROR banner, tester mein init fail
12. (v0.2.0) Max DD = floating equity (bar ke low tak) pe, closed-equity peak se
13. (v0.3.0) Din ka P/L = agle din ki start equity − is din ki start equity (floating shamil), isliye saare din jod ke = net. Mahina = trading day (IST, 7 AM) ka mahina

### Step Basket $10 (19 Nov 2026, Ankush ka naya rule)
- Rules: pehla trade (Supertrend M15 direction), $5 neeche → SELL, aur neeche → SELL…; upar wale se $5 upar → BUY. Koi alag TP nahi, sirf basket +$10. Daily target 1% ($10k), basket SL 5%, Friday 14:00 IST ke baad nayi basket nahi, news time avoid (backtest mein news nahi)
- 1 mahina (19 Oct–19 Nov), $10k, Exness CSV spread:
  - **Lot table (0.01×3, 0.02×3, 0.03×3, 0.04 aage), max 20: +$1,111 (+11.1%), DD 4.4%, 147 basket, 97% jeet, 22 trades/din, basket SL 0 baar, 11 target din.** Worst-case same. Spread 300/400 pe bhi +10%
  - 0.01 fixed: −$142 (−1.4%), DD 6.4% — ek basket SL −$510 (6 Nov) ne 1 mahine ki kamai kha li
  - TP $20 (0.01): +6.7% (1 mahina) lekin 101 din −24.9% → nahi
- Lot table, poore 101 din: **+$1,138 (+11.4%)**, DD 6.8%, PF 1.36, 4 basket SL (−$500 ke aaspaas) + 1 daily loss; mahine: 10 Aug–10 Sep −3.2%, 10 Sep–10 Oct +6.6%, 10 Oct–19 Nov +11.9%. Raaste (O→L→H→C / O→H→L→C / Worst) pe bhi +11% se +18%
- Dhyan: sirf 3 mahine ka data; ek basket SL = ~5% ($500). Agla kadam: Universal EA mein Friday stop + PAPER test
