# AMC Last Candle

| | |
|---|---|
| Latest version | **v1.00** |
| Symbol | Forex (M1) |
| Status | 🟡 Sirf branch par (feature-amc-last-candle-v1.00), main me merge nahi dikha |
| Code files | 1 (folder `code/`) |

## Strategy (short me)
Pichhli band candle ka rang = agla trade (green BUY / red SELL), har trade ka alag $1 TP; ek side ki 10 trade atak jaayein to 11vi par pehli 10 ka average group $1 par band. Daily target 1%.

## Zaroori baatein
- Backtest rules: SAMU Backtest Lab docs/LASTCANDLE-RULES.md (6-BACKTEST-LAB folder me copy).

## Sab versions

| File | Date | Kahan se mila |
|---|---|---|
| `AMC Last Candle v1.00.mq5` | 2026-11-20 | Samusignal · sirf branch / purani history |

## Code header — `AMC Last Candle v1.00.mq5`

```
//+------------------------------------------------------------------+
//|  AMC Last Candle v1.00                     Ankush New Vision     |
//|------------------------------------------------------------------|
//|  STRATEGY                                                        |
//|   - Har naye candle (default M1) par pichhli BAND candle dekho:  |
//|       GREEN (close > open) = BUY,  RED (close < open) = SELL,    |
//|       DOJI (close = open) = skip. Ek candle = ek trade.          |
//|   - Har trade ka ALAG TP = $1 (lot ke hisaab se price distance). |
//|   - Ek side (BUY ya SELL) ki 10 single trades atki ho aur 11vi   |
//|     usi side ki trade aaye: pehle wali 10 ek AVG GROUP ban jaati |
//|     hain, unka common TP = poore group ka combined profit $1     |
//|     (average price + swap ke hisaab se, broker TP set hota hai). |
//|     11vi trade se phir se alag-alag $1 TP.                        |
//|   - Daily target = account balance ka 1% (07:00 IST reset):      |
//|     hit hote hi sab band + din bhar nayi trade nahi.             |
//|   - Safety: news filter (MT5 calendar High impact), spread       |
//|     filter, max trades / side, daily loss %, margin guard,       |
//|     Friday stop, HEDGING check, REAL account guard.              |
//|   - Gold Luxe FULL-SCREEN dashboard + PAUSE / CLOSE buttons.     |
//|------------------------------------------------------------------|
//|  CHANGELOG                                                       |
//|   v1.00 (20-Nov-2026) pehla build.                               |
//+------------------------------------------------------------------+
```

## Build log (purani STATE.md files se)

### AMC Last Candle v1.00 — naya EA (20 Nov 2026, branch feature-amc-last-candle-v1.00 → main merge ke baad VPS Helper)
- User: "last candle jis colour ki, agla trade usi colour ka" — har trade $1 TP alag; 10 sell atki aur 11vi sell aaye to pehle 10 average profit $1 me; 11vi se phir alag TP; daily target account ka 1%; news, spread filter; VPS Helper se VPS par.
- Faisle (default, input se badal sakte): lot 0.01 fixed (martingale nahi); M1; doji = skip; naye candle ke pehle 30 sec me entry (spread zyada ho to retry); target hit = khuli trades bhi band (InpTargetCloseAll); daily loss 5%; reset 07:00 IST; Friday 22:00 IST se Monday 03:30 IST tak nayi trade nahi.
- AVG group: GlobalVariable `AMCLC_<symbol>_<magic>_g<ticket>` = group id (restart / VPS reboot ke baad bhi yaad). Broker TP = average price + ($1 − swap) ka distance; TP na lag sake to virtual (EA khud band karta hai). Har 30 sec TP dobara jaanchta hai.
- Daily P/L sirf is EA ka (magic + symbol): aaj ke band deals + floating ka badlav. Base = reset ke waqt account balance.
- Spread default 30 pts forex ke liye — gold (XAUUSDm ~260 pts) par chalana ho to InpMaxSpreadPts badhao.
- MetaEditor yahan nahi tha — compile result VPS Helper card (SamuSignal app COPY tab) me dekhna.
- **Baaki:** DEMO test; SAMU Backtest Lab me backtest (abhi nahi hua).
