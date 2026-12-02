# SMC Liquidity Sweep

| | |
|---|---|
| Latest version | **v1.01** |
| Symbol | XAUUSD |
| Status | ⚪ v1.01 main par |
| Code files | 2 (folder `code/`) |

## Strategy (short me)
'AI hedge fund' YouTube video ke idea se liquidity sweep + SMC; v1.01 me fake-breakout protection + Fib golden zone, sab default pehle se set.

## Sab versions

| File | Date | Kahan se mila |
|---|---|---|
| `SMC Liquidity Sweep v1.01.mq5` | 2026-10-12 | Samusignal · main |
| `SMC Liquidity Sweep v1.00.mq5` | 2026-10-12 | Samusignal · main |

## Code header — `SMC Liquidity Sweep v1.01.mq5`

```
//+------------------------------------------------------------------+
//|                                  SMC Liquidity Sweep v1.00.mq5     |
//|                                  Ankush New Vision                 |
//|                                                                    |
//|  XAUUSD ke liye SMC EA. Model wahi jo SweepDesk app me hai:        |
//|     Liquidity Sweep -> CHoCH -> FVG (limit entry)                  |
//|  plus EA me H4 bias, liquidity pools, killzone, news aur risk.     |
//|                                                                    |
//|  Kaam kaise karta hai (har nayi M15 candle close par):            |
//|   1. H4 structure se BIAS: aakhri BOS upar = BULL, neeche = BEAR.  |
//|   2. LIQUIDITY pools: last 4 swing H/L, Equal Highs/Lows,          |
//|      PDH/PDL (pichhle din ka high/low), Asian session high/low.    |
//|   3. SWEEP: candle ki wick pool ke paar jaye (max 1.5 ATR) aur     |
//|      candle wapas andar close ho. Sweep ke baad naya extreme       |
//|      ban gaya to sweep cancel.                                     |
//|   4. CHoCH: sweep se pehle wala swing high (buy) / swing low       |
//|      (sell) pehli baar CLOSE se toote - wahi candle abhi band hui. |
//|   5. ENTRY: is move me bana bina-chhua FVG mila to uske kinare pe  |
//|      LIMIT, warna (allowed ho to) MARKET.                          |
//|   6. SL: sweep wick ke paar + 0.25 ATR buffer.                     |
//|      TP: saamne wali liquidity (swing) ya fixed RR, min RR 1.5.    |
//|   7. Filter: bias match, session (killzone), news, spread,         |
//|      din me max trades / max loss, Friday stop.                    |
//|   Ek samay me sirf 1 trade/pending (is magic par).                 |
//|                                                                    |
//|  Sab kuch sirf band (closed) candles par - repaint nahi.           |
//|  Strategy Tester me "Every tick based on real ticks" se chalao.    |
//|  Tester me news filter apne aap band rehta hai (calendar nahi).    |
//|                                                                    |
//|  CHANGELOG                                                         |
//|  v1.01 (12-Oct-2026) Fake breakout filters + Fib golden zone.      |
//|   Sab default set - kuch badalne ki zarurat nahi.                  |
//|   * Entry mode FVG_OR_FIB: FVG leg ke discount (0.5 ke neeche) me  |
//|     ho to FVG pe limit, warna Fib 0.618 pe limit. MARKET band.     |
//|     Fib leg = sweep wick -> CHoCH ke baad ka high/low.             |
//|   * Displacement: CHoCH candle body >= 0.6 ATR aur close candle    |
//|     ki range ke top/bottom 30% me.                                 |
//|   * CHoCH margin: level se 0.1 ATR paar close.                     |
//|   * Speed: sweep ke baad max 6 candle me CHoCH.                    |
//|   * Acceptance: sweep ke baad koi candle level ke bahar close ho   |
//|     to wo asli breakout hai - setup cancel.                        |
//|   * Session open ke pehle 15 min naya setup nahi.                  |
//|   * ATR band: ATR apne 100-candle average ka 0.5x-2.5x ho.         |
//|   * Early exit: trade me M15 candle sweep level ke ulta paar       |
//|     close kare to trade turant band (SL se chhota loss).           |
//|   * Pending: candle Fib 0.786 ke paar close kare to cancel.        |
//|   * Optional (default off): sweep rejection wick, tick volume.     |
//|   * Chart pe Fib golden zone (0.5-0.786) ka box.                   |
//|  v1.00 (12-Oct-2026) Pehla build.                                  |
//+------------------------------------------------------------------+
```
