# GOLD 1 HOUR

| | |
|---|---|
| Latest version | **v1.00** |
| Symbol | Sab pairs |
| Status | 🟡 Sirf branch par (feature-gold-1-hour-v1.00) |
| Code files | 1 (folder `code/`) |

## Strategy (short me)
Har ghante ek BUY (market direction ki parwaah nahi), har trade ka alag $5 TP, SL nahi, lot 0.01.

## Claude chats
- https://claude.ai/chat/8d9b845b-2c46-4836-8d87-f078b3ea489f

## Sab versions

| File | Date | Kahan se mila |
|---|---|---|
| `GOLD 1 HOUR v1.00.mq5` | 2026-11-13 | Samusignal · sirf branch / purani history |

## Code header — `GOLD 1 HOUR v1.00.mq5`

```
//+------------------------------------------------------------------+
//|                                          GOLD 1 HOUR v1.00.mq5   |
//|                                   Ankush New Vision              |
//+------------------------------------------------------------------+
//| CHANGELOG                                                        |
//| v1.00 (13 Nov 2026) - First build                                |
//|   - Har 1 ghante (naya H1 candle) par 1 BUY market order         |
//|   - Sirf BUY, market direction ka koi filter nahi                |
//|   - Har trade ka alag TP = $5 (money), lot ke hisaab se          |
//|     har pair ka TP price khud calculate hota hai                 |
//|   - Lot size input (default 0.01), SL nahi                       |
//|   - Kisi bhi pair ke chart par chal sakta hai (Gold, EURUSD...)  |
//+------------------------------------------------------------------+
```

## Build log (purani STATE.md files se)

### GOLD 1 HOUR v1.00 — naya EA (13 Nov 2026)
- User ka spec: har 1 ghante (naya H1 candle) par 1 BUY market order, market kisi bhi direction me ho. Sirf BUY.
- Har trade ka **alag** TP = $5 (money). EA lot + pair ki tick value se TP price khud nikalta hai (0.01 lot: gold ~$5 move, EURUSD ~50 pips). TP broker ke order pe laga hota hai.
- SL abhi nahi (user ka faisla). Sabhi pair — jis chart pe lagao usi pair pe chalega.
- Inputs: Lot 0.01, TP $5, Magic 101001, TradeOnAttach false (lagate hi trade nahi, agle ghante se), MaxOpenTrades 0 (= unlimited), Slippage 30, panel ON.
- Trade fail ho (market band / Algo OFF) to usi ghante har 10 s dobara try; ghanta badal gaya to wo ghanta chhoot jaata hai.
- **Baaki:** user "aage ka" batayega (report abhi nahi chahiye). SL na hone se girte market me BUY jama hote rahenge — pehle DEMO.
