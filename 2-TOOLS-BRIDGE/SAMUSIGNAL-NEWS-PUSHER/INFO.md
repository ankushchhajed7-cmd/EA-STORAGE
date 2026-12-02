# SamuSignal News Pusher

| | |
|---|---|
| Latest version | **v1.03** |
| Symbol | — |
| Status | 🟢 |
| Code files | 4 (folder `code/`) |

## Strategy (short me)
MT5 economic calendar ki news app (NEWS SIGNAL page) ko bhejta hai.

## Sab versions

| File | Date | Kahan se mila |
|---|---|---|
| `SamuSignal News Pusher v1.03.mq5` | 2026-11-06 | Samusignal · main |
| `SamuSignal News Pusher v1.02.mq5` | 2026-11-06 | Samusignal · main |
| `SamuSignal News Pusher v1.01.mq5` | 2026-11-06 | Samusignal · main |
| `SamuSignal News Pusher v1.00.mq5` | 2026-11-06 | Samusignal · main |

## Code header — `SamuSignal News Pusher v1.03.mq5`

```
//+------------------------------------------------------------------+
//|                         SamuSignal News Pusher v1.03.mq5          |
//|  MT5 ka apna Economic Calendar -> Firebase /feed/news ->          |
//|  SAMUSIGNAL AI ka NEWS page (news.html). Asli (actual) number     |
//|  release ke kuch second me apne aap — haath se daalna nahi padta. |
//|                                                                    |
//|  Kya likhta hai (FirebaseURL wahi jo Data Feed / PERSONAL FX me):  |
//|   /feed/news/meta        {at, ver, acct, off, n}  (har 30 sec)     |
//|   /feed/news/cal         {at, list:[{id,t,title,imp,kind,fc,pv,act}]}|
//|                          aage DaysAhead din + pichhla 1 din,      |
//|                          har CalMin min + naya number aate hi      |
//|   /feed/news/act/<id>    {t,title,act,fc,pv,mi,seen,px:{XAUUSD,..}}|
//|                          number aate hi TURANT (1 sec ke andar)   |
//|   t / seen = UTC seconds. mi = MT5 ka andaza: +1 currency mazboot, |
//|   -1 kamzor, 0 pata nahi. px = usi pal ka bid (entry ke liye).     |
//|                                                                    |
//|  Lagana: VPS pe kisi bhi EK chart pe (Data Feed wale terminal pe   |
//|  theek, 434476133). Tools > Options > Expert Advisors > Allow      |
//|  WebRequest me Firebase URL pehle se hona chahiye.                |
//|  Trade KUCH NAHI karta.                                            |
//|                                                                    |
//|  v1.01: FIX — Firebase mana kare (401) to har 0.5 sec dobara nahi; |
//|         calendar 30 sec, 401 pe 2 min baad. Meta bhi 401 pe 2 min. |
//|  v1.02: TAPE — number aate hi 6 min tak HAR SECOND ka bid          |
//|         /feed/news/tape/<key> {t0, XAUUSD:"b,b,..", EURUSD:..}    |
//|         (har 3 sec bhejta hai). act me "tape":"<key>". App isse  |
//|         'maine trade liya' ka 1 min exit / $ target sahi ginta hai.|
//|  v1.03: App band ho tab bhi —                                      |
//|   * PHONE PUSH (MT5 app): High news se 5 min / 1 min pehle, number |
//|     aate hi BUY/SELL, 1 min baad nateeja, $ target aane par.       |
//|     Tools > Options > Notifications me MetaQuotes ID + Enable.     |
//|   * AUTO PAPER TRADE yahin (VPS pe): har High news signal = paper  |
//|     trade (usi pal ka bid, 0.01 lot). 1 min exit / $ target (gold  |
//|     $10, baaki $3, na aaye to 30 min) / 5 min. -> /feed/news/paper |
//|     /<id>. App History isi ko dikhata hai. ORDER KABHI NAHI.       |
//|   Niyam (app jaisa): USD data forecast se zyada = USD mazboot ->   |
//|   XAUUSD/EURUSD SELL (USDxxx BUY); Unemployment/Claims me ulta;    |
//|   speech/statement = no trade; naam na pehchane to MT5 ka andaza.  |
//+------------------------------------------------------------------+
```
