# GridTrend EA Strategy 2 (+ Gridstartagy10k)

| | |
|---|---|
| Latest version | **v1.06** |
| Symbol | XAUUSD (cent live) |
| Status | 🟢 Live cent account par (Oct 2026: 'mahine bhar se badhiya') |
| Code files | 6 (folder `code/`) |

## Strategy (short me)
GridTrend v3.29 base se: per-side DD ($400) par trend flip, losing side freeze, 60 min cooldown, max 4 flip/cycle, account backstop $2000. 10K version $10,000 balance ke liye.

## Zaroori baatein
- Monitor app: GRID 2 PWA (repo GRID-STARTAGY-2).
- Idea (Oct 2026): flip par naye trend ki pehli 3 trade losing side ke total lot par $5 TP — abhi final nahi.
- Sirf zaroori badlaav chahiye (v1.04 ke balance-% DD changes par shak tha).

## Sab versions

| File | Date | Kahan se mila |
|---|---|---|
| `GridTrend_EA_Strategy2_v1.06_10K.mq5` | 2026-10-25 | Samusignal · main |
| `GridTrend_EA_Strategy2_v1.05_10K.mq5` | 2026-10-07 | Samusignal · sirf branch / purani history |
| `GridTrend_EA_Strategy2 v1.05.mq5` | 2026-10-02 | GRID-STARTAGY-2 · sirf branch / purani history |
| `GridTrend_EA_Strategy2_v1_04.mq5` | 2026-10-08 | GRID-STARTAGY-2 · sirf branch / purani history |
| `GridTrend_EA_Strategy2_v1_03.mq5` | 2026-10-01 | GRID-STARTAGY-2 · sirf branch / purani history |
| `Gridstartagy10k_v1.01.mq5` | 2026-10-08 | GRID-STARTAGY-2 · sirf branch / purani history |

## Code header — `GridTrend_EA_Strategy2_v1.06_10K.mq5`

```
//+------------------------------------------------------------------+
//|            GridTrend_EA_Strategy2.mq5   v1.08 (10K)              |
//|  v1.08 10K: NEW STRATEGY — SEEDHI (ladder), OFF by default       |
//|   (Enable_NewStrategy=false rehne tak EA bilkul v1.07 jaisa):    |
//|   - Trend palta (Supertrend 2 bar ya DD flip) → purani grid      |
//|     FREEZE, nayi disha mein grid nahi, sirf profit wali seedhi:  |
//|     favour mein gap table pe naya trade (lot table), har trade   |
//|     TP $25 + trailing lock (+10 pe +5, $1 step), TP pe wahin     |
//|     usi lot ka re-entry, lock pe mark point se re-entry.         |
//|   - Seedhi exit: total (booked+khule) +50 paar karke ghat kar 50 |
//|     pe ya breakeven (sirf jab kuch book na hua ho) → 20 min      |
//|     cooldown + mark point. Trend/seedhi -300 pe disha palti.     |
//|   - Sab milakar +50 → saare trades band, nayi cycle (purane      |
//|     niyam se). Seedhi trades ka Magic = Magic_Number+1.          |
//|  v1.07 10K: TREND PROTECTION — 2 naye rule, dono OFF by default  |
//|   (OFF rehne tak EA bilkul v1.06 jaisa chalta hai):              |
//|   - H4 TREND FILTER: kisi side ka PEHLA trade sirf tab jab H4    |
//|     Supertrend usi taraf ho. DD flip wali hedge side allowed.    |
//|   - PROFIT RECYCLING: ek side frozen + loss >= trigger + H4      |
//|     active side ke saath → active side ka booked profit "bank"   |
//|     mein; bank se frozen side ke sabse saste trades band.         |
//|   File naam v1.06_10K hi rakha (VPS Helper isi EA ko update kare)|
//|  v1.06 10K: Strategy 2 (30K) ke saath same account/VPS pe clash   |
//|   na ho, aur 10K ke hisaab se flip chhota (settings only, logic   |
//|   v1.05 jaisa hi):                                                |
//|   - Magic 20250001 -> 20250010, comment "Grid10k_EA"              |
//|   - State/CSV/JSON files "Grid10K_*" (pehle S2 wale hi the)        |
//|   - App bridge Firebase root "gt2" -> "g10k"                       |
//|   - DD_Flip_Dollars 400 -> 300 (10000 ka 3%)                      |
//|   NOTE: Magic badla hai — v1.05 ke khule trades yeh EA manage     |
//|   NAHI karega. v1.05 ke sab trades band hone ke baad switch karo. |
//|  10K EDITION: 10000 balance ke liye. Strategy/lots/gaps/$ limits |
//|   30000 wale jaise hi. Sirf Global_Target_Pct 0.5 → 1.5 kiya,    |
//|   taaki combined basket target 150 hi rahe (pehle 30000×0.5%).   |
//|  10K TRADING HOURS: 7 AM - 5 PM IST hi naya cycle shuru hoga.   |
//|   5 PM ke baad sab trades band hon to koi naya trade nahi. Koi   |
//|   trade khula ho to cycle (grid, flip, TP) 5 PM ke baad bhi chale|
//|  10K DAILY TARGET: din (7 AM IST se) ka profit us waqt ke       |
//|   balance ka 1% ho → sab trades band, agle din 7 AM tak stop.    |
//|  v1.05 SAFETY ONLY (v1.03 base — settings/strategy 100% same):    |
//|   - TOTAL DD LOCKOUT: limit hit → sab band aur EA LOCK. Pehle     |
//|     agle H1 pe dobara trading shuru ho jaati thi. Ab lock restart |
//|     ke baad bhi rehta hai, sirf manual Reset_DD_Lockout se khulega|
//|     (one-shot: reset ke baad input wapas false karna zaroori)     |
//|   - Broker retcode check — order/close sach mein hua tabhi maana  |
//|   - Close fail ho to basket band hone tak har tick retry; tab tak |
//|     na naya trade, na restart (galat entry se bachav)             |
//|   - $400 flip / $2000 Total DD fixed hi rahe (account currency —  |
//|     cent account mein cents). v1.04 wala % system NAHI liya       |
//|  v1.03: GRID 2 MOBILE APP BRIDGE — EA ab apna poora live data     |
//|   (balance, equity, opening bal, profit/loss, buy/sell grid,      |
//|   har trade, flip state, DD, filters, events, cycle history)      |
//|   Firebase /gt2/{account} pe push karta hai. Phone ka GRID 2 PWA  |
//|   isko padhta hai. Push sirf OnTimer se hota hai (OnTick/trading  |
//|   logic 100% same). Tester mein bridge auto-OFF.                  |
//|   MT5 > Tools > Options > Expert Advisors > WebRequest URL list   |
//|   mein Firebase host add hona chahiye (pehle se add hai).         |
//|  v1.02: DESKTOP DASHBOARD FIX — Windows scaling (125%/150%) pe    |
//|   rows overlap nahi hongi (auto DPI scale), aur candles ab panel  |
//|   ke upar nahi aayengi (Chart-on-foreground OFF). Trading same.   |
//|  v1.01 BUG FIXES (settings/strategy same, sirf flip logic fix):   |
//|   - FIX: pehle se DD-frozen side dobara flip count nahi karti     |
//|     (pehle har 60 min wahi frozen side count kha jaati thi, 4 ka  |
//|     cap ~3 ghante mein sirf 1 asli flip se khatam ho jaata tha)   |
//|   - FIX: 4 flips ke baad 6h pause ab SAHI — pause khatam hote hi  |
//|     counter reset, flips phir chalu (pehle pause baar-baar        |
//|     repeat hota tha aur flips kabhi wapas nahi aate the)          |
//|   - FIX: flip counter ab har basket/cycle close pe pakka reset    |
//|     (pehle restart usi tick mein trade khol deta tha)             |
//|   - Frozen side band ho jaye to uska agla basket fresh maana jata |
//|  STRATEGY 2 — base v3.29 (no % DD, no fallbacks, no time close).  |
//|  Naya: PER-SIDE DD FLIP. Buy side aur Sell side ka drawdown alag  |
//|  count hota hai. Jis side ka floating loss DD_Flip_Dollars ($400) |
//|  cross kare, woh side FREEZE (khuli rehti hai, naye level nahi)   |
//|  aur opposite side ka grid 0.01 se fresh start ho jata hai.       |
//|  Purana Stop & Reverse ($180 move wala) is branch mein REMOVE.    |
//|  Max 4 flips per cycle, uske baad pause. Baki sab v3.29 jaisa.    |
//|  v3.29: DONO FALLBACK SYSTEM REMOVE — per-basket time-decay       |
//|         (Enable_Fallback + 4 phases) aur Global Fallback          |
//|         (Global_Phase1/2/3 + Max_Cycle_Hours hard close) dono     |
// … (aage file me)
```
