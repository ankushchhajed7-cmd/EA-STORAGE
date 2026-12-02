# FXBridgeEA

| | |
|---|---|
| Latest version | **v3.53** |
| Symbol | — |
| Status | ⚪ |
| Code files | 5 (folder `code/`) |

## Strategy (short me)
SamuSignal / ForexDiagnosis app aur MT5 ke beech Firebase bridge (app se order MT5 tak).

## Sab versions

| File | Date | Kahan se mila |
|---|---|---|
| `FXBridgeEA v3.53.mq5` | 2026-10-15 | Samusignal · main |
| `FXBridgeEA v3.52.mq5` | 2026-10-01 | Samusignal · sirf branch / purani history |
| `FXBridgeEA.mq5` | 2026-07-26 | forexdiagnosis-pro · sirf branch / purani history |
| `FXBridgeEA.ex5` | 2026-07-29 | forexdiagnosis-pro · main |
| `FXBridgeEA-1.ex5` | 2026-07-29 | forexdiagnosis-pro · sirf branch / purani history |

## Code header — `FXBridgeEA v3.53.mq5`

```
//+------------------------------------------------------------------+
//|                                         FXBridgeEA v3.53.mq5     |
//|              Firebase Bridge for ForexDiagnosis PWA              |
//|                                                                  |
//|  App Firebase pe order likhta hai, ye EA usse padh kar MT5 me    |
//|  pending order place karta hai.                                  |
//|                                                                  |
//|  Firebase path:  <FirebaseURL>/fxbridge/order.json               |
//|  JSON format: {"id":123,"pair":"XAUUSD","type":"SELLLIMIT",      |
//|                "lots":0.01,"entry":4022.36,"sl":4048.51,         |
//|                "tp":3970.06}                                     |
//|                                                                  |
//|  v3.60 (15-Oct-2026): Lock - +$1 profit (0.01 lot) pe SL +$0.50,  |
//|     phir har 10 cent aage (profit se $0.50 peeche). Gold ke alag   |
//|     input (PL_Gold*), abhi same.                                  |
//|                                                                  |
//|  v3.59 (09-Oct-2026): Lock seedhi $ seedhi - har pura $1 profit   |
//|     (0.01 lot) ka 75% pakka: +$1 -> +$0.75, +$2 -> +$1.50 ...     |
//|     (PL_StepUsd / PL_KeepPct). App SL/TP $10 bhejta hai.           |
//|                                                                  |
//|  v3.58 (09-Oct-2026): +$1 profit (0.01 lot) pe SL +$0.75 pakka    |
//|     (PL_FixAtUsd / PL_FixUsd). SL / TP $10 se zyada ho to $10 pe  |
//|     (MaxSlUsd / MaxTpUsd, lot ke saath badhta) + Telegram.        |
//|                                                                  |
//|  v3.57 (08-Oct-2026): Joda (OCO) - app ek hi order.json me dono  |
//|     order bhejta hai ('oco':1 + type2/entry2/sl2/tp2). Dono pending |
//|     lagte hain; jo pehle bhare, doosra khud hat jata hai.          |
//|                                                                  |
//|  v3.56 (06-Oct-2026): BE / lock / trailing app v9.9.37 jaisa -   |
//|     TP ka 50% -> SL entry, 65% -> SL +25%, 75% ke baad trailing. |
//|                                                                  |
//|  v3.55 (06-Oct-2026):                                            |
//|   * License check abhi band (RequireLicense = false). Wapas      |
//|     chahiye to input true karo - ActivationKey wala purana niyam.|
//|                                                                  |
//|  v3.54 (06-Oct-2026):                                            |
//|   * App se bheje order me "pm":1 ho (app ka Breakeven + Profit   |
//|     lock + Trailing switch ON) to MT5 me bhi wahi niyam, TP ke % |
//|     se: 30% -> SL entry, 40% -> SL +20% (kam se kam $0.75 /0.01  |
//|     lot), 60% ke baad SL price se 40% peeche. SL sirf aage.      |
//|     Input AutoProfitLock = false se band.                        |
//|                                                                  |
//|  v3.53 (01-Oct-2026):                                            |
//|   * Firebase URL default me save (forexdiagnosis DB).            |
//|   * AlertPairs = "ALL" -> app ke saare 32 pair (28 FX + XAUUSD,  |
//|     BTCUSD, ETHUSD, US30). App se kisi bhi pair ka order chalega.|
//|   * REAL account pe Firebase rules check: bina secret ke koi     |
//|     fxbridge padh/likh sakta hai to order NAHI lagega.           |
//|   * Symbol na mile to 10 min baad dobara dhundhta hai.           |
//|                                                                  |
//|  v3.52 (01-Oct-2026) REAL ACCOUNT ke liye:                       |
//|   * FirebaseAuth input — har request ?auth=secret ke saath, taaki |
//|     Firebase rules me fxbridge band kar sako (koi aur order na   |
//|     likh sake). Default Firebase URL hataya (khud daalo).        |
//|   * SymbolMap + auto symbol dhundhna (XM: XAUUSD -> GOLD.i#,     |
//|     BTCUSD -> BTCUSD#; Exness: XAUUSDm ...).                     |
//|   * ConfirmRealAccount: REAL account pe ye true kiye bina order  |
//|     nahi lagega (test mode). Auto-trade REAL pe kabhi nahi.      |
//+------------------------------------------------------------------+
```
