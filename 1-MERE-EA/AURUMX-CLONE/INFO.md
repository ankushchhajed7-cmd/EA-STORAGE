# AurumX Clone

| | |
|---|---|
| Latest version | **v1.01** |
| Symbol | XAUUSD (M1) |
| Status | 🔴 Exness par nahi chal sakta (25 Nov) — naya AurumX-style EA chahiye (200–300 trade/din) |
| Code files | 2 (folder `code/`) |

## Strategy (short me)
Vantage demo ke 'AurumX' scalper ka clone (EMA100 M1 disha, $0.60 door stop order, SL $0.50, trailing) — real slippage naapne ka 1 din ka test.

## Sab versions

| File | Date | Kahan se mila |
|---|---|---|
| `AurumX Clone v1.01.mq5` | 2026-11-25 | Samusignal · main |
| `AurumX Clone v1.00.mq5` | 2026-11-25 | Samusignal · main |

## Code header — `AurumX Clone v1.01.mq5`

```
//+------------------------------------------------------------------+
//|                                        AurumX Clone v1.01.mq5    |
//|                                        Ankush New Vision         |
//|                                                                  |
//|  Vantage demo par chal rahe "AurumX" scalper ka clone — sirf      |
//|  REAL ACCOUNT par slippage naapne ke 1 din ke test ke liye.       |
//|  Niyam (SAMU Backtest Lab research/aurumx, ticks se pakde):       |
//|   - Disha: M1 pichhli band candle ka close vs EMA(100) M1         |
//|            (upar = sirf BUY, neeche = sirf SELL)                  |
//|   - Khaali ho to STOP order price se $0.60 door, price ke peeche  |
//|     sirf achhi taraf khisakta (har 3 sec)                         |
//|   - Fill par SL $0.50, TP nahi; profit $0.40 par trailing SL      |
//|     best se $0.40 peeche                                          |
//|   - Ek waqt me 1 trade, 0.01 lot                                  |
//|  SURAKSHA ($50 account): din ka loss $3 -> sab band, din me max   |
//|  40 trade, spread $0.20 se upar nayi order nahi. Din 07:00 IST.   |
//|  LOG: MQL5\Files\AurumX_Clone_<acc>.csv — har trade ka maanga     |
//|  price vs asli fill (entry + exit slippage). Investor Account     |
//|  Watcher me JournalFiles = AurumX_Clone_{acc}.csv daalo to        |
//|  GitHub par aa jaata hai.                                         |
//|  v1.01 (25-Nov-2026): Exness demo par loss $0.50 se bada aaya —   |
//|   (1) SL ab ASLI FILL price se $0.50 (pehle maange gaye stop      |
//|       price se tha; fill aage hota to loss 0.50 + slippage)       |
//|   (2) InpMaxLossUsd (0.70): floating loss itna ho to turant band  |
//|   (3) Dashboard: is trade ka entry slippage + spread              |
//|  v1.00 (25-Nov-2026) pehla version.                               |
//+------------------------------------------------------------------+
```

## Build log (purani STATE.md files se)

### AurumX Clone v1.01 — SL asli fill se + max loss (25 Nov 2026, main → VPS Helper)
- Exness demo (MT5Trial7) par owner: loss $0.50 se bada. Wajah: v1.00 SL maange gaye STOP price se lagata tha; fill aage hone par loss = 0.50 + slippage; upar se Exness spread ~$0.25 (Vantage $0.11).
- v1.01: fill hote hi SL = asli fill ∓ $0.50 (AurumX jaisa); price pehle hi us SL ke paar ho to turant band (`SL_FILL`); `InpMaxLossUsd` 0.70 — floating loss itna ho to turant band (`MAXLOSS`); dashboard TRADE card par is trade ka entry slippage.
- Log reason me ab MAXLOSS / SL_FILL bhi. Compile yahan nahi hua — VPS Helper dekhna.

### AurumX Clone v1.00 — real slippage test (25 Nov 2026, main → VPS Helper)
- Wajah: Vantage demo 26209579 ka AurumX scalper demo par +$130 / 10.8 h, par SAMU Backtest Lab (research/aurumx) me slippage $0.05/side par clone minus. Owner ne raasta 2 chuna: 1 din real account par 0.01 se naapna.
- Niyam (Lab clone jaise, `fast` rule ke bina): side = M1 close vs EMA100; STOP order $0.60 door, har 3 s price ke peeche; SL $0.50; trail 0.40/0.40; TP nahi; 1 trade; 0.01 lot; magic 260001.
- Suraksha: din ka loss $3 → sab band; max 40 trade/din; spread > $0.20 → nayi order nahi; reset 07:00 IST; PAUSE / CLOSE ALL.
- Log: `MQL5\Files\AurumX_Clone_<acc>.csv` (req vs fill, entry + SL exit slippage). Watcher input `JournalFiles = AurumX_Clone_{acc}.csv` → GitHub.
- Gold Luxe full-screen dashboard (TREND / TRADE / TODAY / SLIPPAGE cards, DD-of-limit / trades / spread bars, aakhri 10 trade table).
- Yahan compile nahi ho saka — VPS Helper ka compile result dekhna.
- DHYAN: Exness standard XAUUSDm spread ~$0.26 > $0.20 → order nahi lagega; test ke liye InpMaxSpread 0.30 (nuksan ki sambhavna zyada).
