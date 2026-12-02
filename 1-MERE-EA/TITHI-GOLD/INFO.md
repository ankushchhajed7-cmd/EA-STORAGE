# Tithi Gold (pehle 'Basket Grid 3USD')

| | |
|---|---|
| Latest version | **v2.06** |
| Symbol | XAUUSD |
| Status | ⚪ 16 Oct 2026 ke baad update nahi |
| Code files | 13 (folder `code/`) |

## Strategy (short me)
Investor login se dekhe gaye EA ka clone: 30 buy stop + 30 sell stop, basket $3 profit par sab band + naye pending. v2.00 = original ki input photo ke hisaab se poora rebuild.

## Zaroori baatein
- Original whipsaw me jeetne wali trades alag-alag chhote profit par bank karta hai — Tithi sirf net dekhta tha (15 Oct analysis).

## Claude chats
- https://claude.ai/chat/4bcc9952-4aba-47de-9c5a-0a96d48413e3

## Sab versions

| File | Date | Kahan se mila |
|---|---|---|
| `Tithi Gold v2.06.mq5` | 2026-10-16 | Samusignal · main |
| `Tithi Gold v2.05.mq5` | 2026-10-16 | Samusignal · main |
| `Tithi Gold v2.04.mq5` | 2026-10-16 | Samusignal · main |
| `Tithi Gold v2.03.mq5` | 2026-10-14 | Samusignal · main |
| `Tithi Gold v2.02.mq5` | 2026-10-14 | Samusignal · main |
| `Tithi Gold v2.01.mq5` | 2026-10-14 | Samusignal · main |
| `Tithi Gold v2.00.mq5` | 2026-10-14 | Samusignal · main |
| `Tithi Gold v1.05.mq5` | 2026-10-14 | Samusignal · main |
| `Tithi Gold v1.04.mq5` | 2026-10-14 | Samusignal · main |
| `Tithi Gold v1.03.mq5` | 2026-10-14 | Samusignal · main |
| `Tithi Gold v1.02.mq5` | 2026-10-13 | Samusignal · main |
| `Tithi Gold v1.01.mq5` | 2026-10-13 | Samusignal · main |
| `Basket Grid 3USD v1.00.mq5` | 2026-10-13 | Samusignal · sirf branch / purani history |

## Code header — `Tithi Gold v2.06.mq5`

```
//+------------------------------------------------------------------+
//|                                        Tithi Gold v2.06.mq5      |
//|                     Ankush New Vision - Gold Straddle Grid       |
//+------------------------------------------------------------------+
//| CHANGELOG                                                        |
//| v2.06 (16-Oct-2026) - DEFAULT both sides always = true: trend ho  |
//|  ya na ho, hamesha dono side (buy + sell) ke stop lagenge         |
//| v2.05 (16-Oct-2026) - REAL EA ki live setting jaisa:              |
//|  - DEFAULT lot 0.01 / 0.05 / 0.20 (30 level = 10 / 10 / 10)       |
//|  - DEFAULT cycle target 50, both sides always = false            |
//|  - FIX: side ab poore cycle ke liye lock nahi. Trend khatam ho to |
//|    chalu cycle me doosri side ke stop wapas lagte hain; trend     |
//|    ulta ho jaaye to side bhi palat jaati hai                      |
//| v2.04 (16-Oct-2026) - DEFAULT: din ka HARD loss cap 300 -> 3000   |
//|  Baaki saari settings v2.03 jaisi (Ankush ke screenshot jaisi).   |
//|  Trading niyam same                                               |
//| v2.03 (14-Oct-2026) - Pending lagane ka kram original jaisa:      |
//|  B1, S1, B2, S2 ... (beech se bahar). Pehle saare buy phir saare |
//|  sell nahi. Trading niyam same                                    |
//| v2.02 (14-Oct-2026) - "Both sides always = true" ab CHALU cycle   |
//|  par bhi turant lagta hai (pehle sirf naye cycle se). Trend wala |
//|  ek-side cycle chal raha ho to doosri side ke stop bhi lag jaate |
//|  hain. Algo Trading OFF ho to panel par "ALGO TRADING OFF" dikhe  |
//|  - DEFAULT ab us original account jaise jo hum dekh rahe hain:    |
//|    dono side hamesha, 30 level, lot 0.01 / 0.03 / 0.09 (10/10/10),|
//|    cycle target 3, din ka profit cap 250, loss cap 300            |
//| v2.01 (14-Oct-2026) - FIX: deposit / withdrawal ko din ka profit  |
//|  samajh liya tha (balance badhaya -> "DAY PROFIT CAP +280").      |
//|  Ab din ka P/L = equity - din ki shuruaat equity - (deposit /     |
//|  withdrawal / credit jo uske baad hue). Restart par agar profit  |
//|  cap galat laga tha (sahi hisaab cap se kam) to apne aap hat-ta  |
//| v2.00 (14-Oct-2026) - POORA NAYA EA (original EA ki input photo   |
//|                       ke hisaab se, sab default photo jaise)      |
//|  1. Account : Magic 26011001, log level 0                         |
//|  2. Grid    : har side 20 level, gap = 1.0 x (price / 3000)       |
//|               (4160 par 1.39), asli buy/sell stop chart par.      |
//|               Lot tier: near 0.01 / mid 0.05 / far 0.20           |
//|               (levels 3 hisso me: 20 = 7 / 7 / 6)                 |
//|               Band hua level price wapas aaye to dobara lagta hai |
//|  2b Lot mode: FIXED (ya AUTO: balance / 5000 x 0.01/0.05/0.15)    |
//|  3. Target  : CYCLE NET = is cycle ka BANK (band trades) +        |
//|               khuli trades ka P/L. Target 50 (AUTO: 0.1% balance) |
//|               pahunchte hi sab band, naya cycle                   |
//|  3b Din     : profit cap 250, HARD loss cap 3000 (ya % me 2/20)   |
//|               loss ke baad 1 din band, phir 1 din lot+target x2   |
//|  4. Trend   : 6 candle me 30 ka move = trend -> sirf us taraf     |
//|               ka grid. Floating -800 + trend = trend side lot x2  |
//|  5. Trailing: sirf PROFIT wali trade - 2 gap profit par trailing  |
//|               chalu, 1 gap peeche SL. Equity < balance ho to      |
//|               trailing nahi (photo default). Losers cycle target  |
//|               tak pakde rehte hain                                |
//|  7. Chart   : neon panel                                         |
//|  Tithi extras (photo me nahi, default OFF): news, weekend,       |
//|  spread, dabba filter. Smart close, restart safety, mobile alert |
//|  ON (ye trading ka niyam nahi badalte)                           |
//+------------------------------------------------------------------+
```

## Build log (purani STATE.md files se)

### Tithi Gold v2.06 — hamesha dono side (16 Oct 2026)

- Ankush ka faisla: trade hamesha dono side lagni chahiye (real EA me dono side dikhti hai). Default **both sides always = true**. Baaki sab v2.05 jaisa.

### Tithi Gold v2.05 — real EA ki live setting jaisa (16 Oct 2026)

- Real EA (investor login) ke live pending dekh ke pakka hua: 30 level/side, tier 10 / 10 / 10, lot **0.01 / 0.05 / 0.20**, gap 1.39 (gold 4166 pe). Photo wali "20 level" purani setting thi.
- Naye default: mid lot **0.05**, far lot **0.20**, cycle target **50**, both sides always **false**. Loss cap 3000 (v2.04 se).
- FIX: pehle side cycle shuru hote hi lock ho jaati thi (trend tha to poore cycle sirf ek side). Ab har tick dobara check: trend khatam -> dono side ke stop wapas, trend ulta -> side palat. Dono se ek side beech cycle me nahi jaata.
- Wajah (kyun demo loss me tha): target 3 se chhota profit, loss cap 300 se loss book, aur trend me side lock.
- Risk: ek taraf ~42 move pe 2.6 lot tak khule ho sakte hain. Real account ~$8,454 ka hai.
- Baaki: real EA ka chart timeframe pata karna (trend 6 candle us TF pe ginta hai); 0.05 -> 0.20 ka exact level (16-20 dikha nahi) confirm karna.

### Tithi Gold v2.04 — din ka loss cap 3000 (16 Oct 2026)

- Sirf default badla: **HARD day equity loss cap 300 → 3000** (account currency). Baaki saari settings v2.03 jaisi, Ankush ke Inputs screenshot ke hisaab se.
- Default settings: magic 26011001, 30 level/side, gap 1.0 × price/3000, lot 0.01 / 0.03 / 0.09 (FIXED), cycle target 3, day profit cap 250, loss cap **3000**, after-loss ×2 ON, pause 1 din, dono side hamesha, trend 6 bar / 30, deep DD 800 ×2, trailing arm 2 / dist 1, trail-if-red OFF, hold losers ON, extras (news/weekend/spread/dabba) OFF, push ON, close-by ON, slippage 1000.
- Global Variables ka prefix `TG2_` same hai, isliye purana pause/daydone state v2.04 pe bhi lagu hota hai.
- Baaki: compile check VPS Helper me (yahan compile nahi hota).
