# SamuSignal EA

| | |
|---|---|
| Latest version | **v1.00** |
| Symbol | Forex pairs (15m) |
| Status | ⚪ Purana |
| Code files | 1 (folder `code/`) |

## Strategy (short me)
SamuSignal app (index.html) ka poora signal logic MQL5 me — 15m/1H/4H/1D bias, 50 agents, 10 checks → TRADE / LIMIT / STOP / WAIT. File ka naam v1.00, andar ka version v1.03.

## Sab versions

| File | Date | Kahan se mila |
|---|---|---|
| `SamuSignal EA v1.00.mq5` | 2026-10-15 | Samusignal · main |

## Code header — `SamuSignal EA v1.00.mq5`

```
//+------------------------------------------------------------------+
//|                                      SamuSignal EA v1.00.mq5       |
//|  SamuSignal app (index.html) ka poora signal logic, auto trade.    |
//|  (File ka naam v1.00 hi hai taaki chart setup na tute - asli       |
//|   version neeche #property version aur chart panel me.)            |
//|                                                                    |
//|  Har pair pe har nayi 15m candle par app jaisa hisaab:             |
//|    15m + 1H + 4H + 1D bias, 50 agents, quality, 10 technical       |
//|    checks, signal umar, EMA Plan, Smart Filter -> FAISLA            |
//|    TRADE LO (market) / LIMIT LAGAO / STOP LAGAO / WAIT              |
//|  Logic ka core app ke JavaScript se 7000+ test cases me milaya     |
//|  gaya hai (same candles -> same faisla).                           |
//|                                                                    |
//|  v1.03 niyam:                                                      |
//|   * 28 pairs, 5 group (app ke Market page jaise). Har group me ek  |
//|     samay sirf 1 trade/order. Ek candle pe group ke kai pairs me   |
//|     signal ho to sabse zyada quality (phir technical %) wala.      |
//|   * Micro-confirmation: TRADE LO pe turant nahi - price signal ki  |
//|     taraf 0.15 ATR chale tab entry; ulta chale ya 15 min beete to  |
//|     cancel. (LIMIT/STOP pending pe nahi.)                          |
//|   * Spread filter: spread SL ke 10% se zyada ho to entry ruki.     |
//|   * Lot fix 0.01, SL/TP $2.5 / $5 per 0.01 lot (R:R 1:2).          |
//|   * Ek pair pe din me max 2 (IST din). 08:00-22:00 IST Som-Shukra. |
//|   * High-impact news +-30 min naya trade nahi, pending bhi hatao.  |
//|   * Pending 3 ghante me na bhare to hatao. Default sirf DEMO.      |
//|  v1.04: Profit lock - profit $2 pahunche to SL +$1 par (kam se kam |
//|     $1 book). Trailing $ me: $3 ke baad SL price se $2 peeche.     |
//|     (+$1 -> +$2 -> ... -> TP $5). Breakeven ab $1.5 pe.            |
//|  v1.11: Lock - +$1 profit (0.01 lot) pe SL +$0.50, phir har 10    |
//|     cent aage (profit se $0.50 peeche). Gold ke alag input.       |
//|  v1.10: Lock seedhi - har pura $1 profit (0.01 lot) ka 75% pakka:  |
//|     +$1 -> +$0.75, +$2 -> +$1.50 ... (InpStepUsd / InpKeepPct).   |
//|     SL/TP niyam wahi (A+, SL $2.5 tak).                          |
//|  v1.09: +$1 profit (0.01 lot) pe SL +$0.75 pakka (InpFixAtUsd /  |
//|     InpFixUsd) - app + FXBridge v3.58 jaisa. Baaki BE/lock/trail   |
//|     waise hi, SL sirf aage.                                       |
//|  v1.08: Waqt ki seema hatayi (poora din, Som-Shukra). Sirf high-  |
//|     impact news se 1 ghanta pehle aur 1 ghanta baad naya trade   |
//|     nahi (pending bhi hatao). Inputs se waqt wapas laga sakte ho. |
//|  v1.07: A+ setup -                                                |
//|   * Jagah: BUY sirf 6 ghante ki range ke neeche wale hisse se,    |
//|     SELL upar wale se (kinare pe ho to LIMIT pullback pe).        |
//|   * SL pichhle swing ke peeche, kam se kam 10 pip. R:R >= 1.3.    |
//|   * Ek currency pe ek hi trade (USDJPY + CHFJPY saath nahi).      |
//|   * Sirf London + New York: 12:30 - 21:30 IST.                    |
//|   * Breakeven 50%, lock 65% -> +25%, trailing 75% ke baad.        |
//|  v1.06: Pin Bar agent band (live record 15%) - vote 49 agents pe. |
//|  v1.05: market ke hisaab se 3 mode, sab auto:                     |
//|   * NORMAL - app jaisa faisla. TREND - tagde trend me EMA9         |
//|     pullback pe entry (timing ki wajah se WAIT nahi). RANGE -      |
//|     shaant market me range ke kinare se beech tak chhota trade.    |
//|   * SL/TP ATR se (SL 1.2 ATR, TP 1.6x / trend 2x), TP $1 - $5.     |
//|     SL $2.5 se bada ho to trade nahi. Din ka loss $5 -> us din bas.|
//|   * BE / profit lock / trailing ab TP ke % se (TP chhota ho ya     |
//|     bada, sab us hisaab se). Lock kam se kam +$0.75 (jahan ho sake)|
//|                                                                    |
//|  Lagana: kisi bhi ek chart pe (jaise XAUUSDm) - EA saare pairs     |
//|  khud dekhta hai. MT5 me "Algo Trading" ON hona chahiye.           |
//+------------------------------------------------------------------+
```
