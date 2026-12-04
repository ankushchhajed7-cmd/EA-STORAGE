# STATE — EA-STORAGE

## Abhi ka version
**v1.1.14** (5 Dec 2026) — 05:13 research run: B36 null-model test (nakli gold par GK), B37 worst-basket capital + balance-% basket stop.

## Kya hai
Ankush ke saare forex / gold EA ka record + backup. Trade ya deploy yahan se nahi hota (deploy pehle jaisa `Samusignal/vps-ea` → VPS Helper).

## Version history
- **v1.1.14 (5 Dec 2026, 05:13 IST run)** — IDEAS B36 null-model test (Chen-Chen-Jang arXiv 2506.11921: seedhe grid ki expected kamaai 0 → v1.13 ko block-shuffle / random-walk gold par 200 raaste chala ke dekho profit asli edge hai ya poonch bechna; har idea ka doosra jaanch), B37 sabse buri basket se capital (measuring run) + basket stop = balance ka 3 / 4 / 5% (Petruschke: Fairway stop ke saath DD 9.0% vs bina 57.8%); RESEARCH-NOTES §33–34, §15 me swap / time promo blog + Kalman filter (EMA se behtar nahi) + run log; PLAN-STATUS Plan 1 me 2 row, Plan 2 me 1 row. Test nahi (sirf 17:13).
- **v1.1.13 (4 Dec 2026, 23:35 IST)** — Ankush: "INVESTOR-ID repo jod sakte ho". Gold M1 data Lab me copy (SAMU-BACKTEST-LAB v0.9.12, PR #34) aur `shield.mjs` ka pehla asli test: v1.13 net $5,659 / DD $3,772 (34.2%); B22a net $5,266 / DD $3,567 (WF-2 DD $691, net −6.7%) → ⭐⭐ hi; B22b fail; B24 MAE (TP-wali P95 L8, P05 −$391); B26 UI / Martin chalu. IDEAS B22 / B24, PLAN-STATUS (rukawat hal) update.
- **v1.1.12 (4 Dec 2026, 23:13 IST run)** — IDEAS B34 Unger Weekly / Daily Factor + Day Drop (5 din body ÷ range = sikudan / trend, sirf OHLC; MQL5 code pehle se, number kamzor), B35 Initial Balance close-position (NQ: close upar aadhe → High pehle 77%, neeche → Low 74%; extension P90) → GK basket side gap / freeze; B26 me CED 90% (Goldberg-Mahmoud) Lab scorecard; RESEARCH-NOTES §30–32, §15 me gold realized-vol macro forecast (quarterly, kaam ka nahi) + GVZ (paper nahi mila) + run log; PLAN-STATUS Plan 1 me 2 row, Plan 2 me 1 row, din ka saar message log. Test nahi (sirf 17:13).
- **v1.1.11 (4 Dec 2026, 17:13 IST run)** — IDEAS B32 intraday momentum ya palat (Gao et al. JFE 2018 + China metals papers: futures me momentum; Fukushima XAUUSD London 2,158 din: 49.1%, bade pehle ghante ke baad 46.6% = halka palat), B33 Larry Williams volatility breakout line (open ± k × kal ka range — disha wali trend-din ghanti); RESEARCH-NOTES §27–29 (§29 Polikarpov: 2026 me gold ka din range ~4×, 7 saal ka 80.6% move 4 mahino me), §15 Raschke Scribd (padh nahi paaye) + run log; PLAN-STATUS Plan 1 me 2 row + B22 status, Plan 2 me 1 row, rukawat + message log. **Lab test:** SAMU-BACKTEST-LAB v0.9.10 me `research/gold-killer/shield.mjs` (v1.13 baseline vs B22a / B22b + B24 MAE + B26 Ulcer + walk-forward) — chala NAHI: `XAUUSDm_M1.csv.gz` Lab repo me nahi (INVESTOR-ID me).
- **v1.1.10 (4 Dec 2026, 11:13 IST run)** — IDEAS B30 macro news "jump khidki" (Sobti 2025 IRFA: gold intraday jump ~34% US macro news se, FOMC sabse bada; MT5 Calendar API + tester ke liye CSV) → news ±30 min START mana + naye level band; B31 equity-curve switch sirf jab replay test "mausami" loss dikhaye (Harty Monte Carlo: mausami EA 95% DD −53%, random EA par sirf profit kam); RESEARCH-NOTES §25–26, §15 me Asghar gold-news promo blog (kaam ka nahi) + run log; PLAN-STATUS Plan 1 me 2 row, Plan 2 me 1 row.
- **v1.1.9 (4 Dec 2026, 05:13 IST run)** — IDEAS B27 Ehlers Trend / Cycle mode (Hilbert phase — START sirf cycle mode me), B28 bada FVG / displacement = ek-taraf chaal ki ghanti (Forex Tester 264k-gap study: FVG fill par edge nahi), B29 EVT / GPD se gold ki moti poonch → max level / L16 ka asli chance (Chen-Giles, Chinhamu); RESEARCH-NOTES §22–24, §15 me FVG fill entry + FXNX blog (kaam ka nahi) + run log; PLAN-STATUS Plan 1 me 3 row, Plan 2 me 1 row.
- **v1.1.8 (3 Dec 2026, 23:13 IST run)** — IDEAS B24 MAE se basket ki had (John Sweeney: TP-wali baskets kitni gehri gayi → max level / stop data se), B25 TD Sequential Setup 9 / Countdown 13 (L8+ sirf thakaan ke baad), B26 Ulcer Index + Martin ratio (Lab scorecard: DD ki gehraai + lambai); RESEARCH-NOTES §19–21, §15 me Turtle Soup (kaam ka nahi) + run log; PLAN-STATUS 3+1 row, din ka saar message log. SAMU-BACKTEST-LAB repo is run me clone ho gaya.
- **v1.1.7 (3 Dec 2026, 17:13 IST run)** — IDEAS B21 Directional Change + overshoot niyam (Glattfelder / Dupuis / Olsen), B22 Alpha Engine (gehri basket me gap 2× / 4×, lot ½ / ¼, Liquidity L — GK ke 1.3× ka ulta), B23 OHLC / Yang-Zhang volatility; RESEARCH-NOTES §16–18 + run log; PLAN-STATUS Plan 1 me 3 row, Plan 2 me 1 row, message log. 17:13 Lab test fail: SAMU-BACKTEST-LAB repo task ko nahi mila (dusri baar).
- **v1.1.6 (3 Dec 2026, 11:13 IST run)** — IDEAS B18 ADR gauge (aaj ka range ÷ ADR20, Nakayama), B19 Hidden Semi-Markov 4-haalat regime gate (Gbadebo / Chen — seedha trade par loss, filter me milajula), B20 mom250 lamba regime + hysteresis (Polikarpov); RESEARCH-NOTES §12–15 (§15 = kaam ka nahi: ICT Judas 50/50, London breakout) + run log; PLAN-STATUS Plan 1 me 3 row, Plan 2 me 1 row.
- **v1.1.5 (3 Dec 2026, 05:13 IST run)** — IDEAS B15 Hurst exponent term structure (Ernest Chan), B16 NR7 / inside bar sikudan (Toby Crabel), B17 volatility se lot + negative skew target aadha (Robert Carver); RESEARCH-NOTES §9–11 + run log; PLAN-STATUS Plan 1 me 3 row, Plan 2 me 2 row.
- **v1.1.4 (2 Dec 2026)** — Ankush: zyada trade SAMUSIGNAL AI se (manual), ideas aise ho ki uski analysis behtar ho aur galat trade kam; auto EA bhi banana hai. README me "Pehli priority", PLAN-STATUS me Plan 2 "Sahi Signal".
- **v1.1.3 (2 Dec 2026, 23:13 IST run)** — IDEAS B12 Variance Ratio (Lo-MacKinlay), B13 Choppiness Index (Dreiss), B14 Grossman-Zhou drawdown floor sizing; RESEARCH-NOTES §6–8 + run log; PLAN-STATUS me 3 row + pehla message log. Rukawat: SAMU-BACKTEST-LAB repo task ko nahi mila.
- **v1.1.2 (2 Dec 2026)** — IDEAS C3: Trend Score SAMUSIGNAL AI (manual LIMIT trade) me bhi.
- **v1.1.1 (2 Dec 2026)** — GOLD KILLER trend filter ki baat: IDEAS me B9 Efficiency Ratio, B10 regression slope + R², B11 Trend Score (0–100, 3 jagah lagega).
- **v1.1.0 (2 Dec 2026)** — `7-IDEA-BANK/`: Ankush: "abhi banana nahi, ideas collect karte jaana, plan pakka ho to message". 14 ideas (5 apne EA se, 8 researchers se: Taranto grid thesis, Bulkowski, López de Prado, Kevin Davey/Pardo, MQL5 gold devs), score 1–5, PLAN-STATUS (Plan 1 = GOLD KILLER v1.14 Shield). Har hafte ek scheduled task naye ideas jodega.
- **v1.0.0 (2 Dec 2026)** — Shuruaat.
  - 228 code files (.mq5 / .mq4 / .ex5) — Samusignal, SAMU-GOLD-KILLER-COMMAND, SAMU-BACKTEST-LAB, INVESTOR-ID, GRID-STARTAGY-2, MEXA-SCALP, FX-TRADER-SKILL-, signalBridge, forexdiagnosis-pro repos ki **saari branches + purani history** se. Har file ka sabse naya copy.
  - 23 apne EA (code ke saath), 17 apne EA sirf chat me (code nahi mila), 8 tools/bridge, 4 bahar ke EA files ke saath + 11 bahar ke EA ki jaankari, 9 ideas.
  - Har EA ka `INFO.md`: strategy, status, sab versions, code header, purani STATE.md se build log, chat links.
  - SAMU Backtest Lab ki strategies + rules docs ki copy (`6-BACKTEST-LAB/`).

## Faisle
- Folder naam: `1-MERE-EA`, `2-TOOLS-BRIDGE`, `3-BAHAR-KE-EA`, `4-SIRF-CHAT-ME`, `5-IDEAS`, `6-BACKTEST-LAB`.
- File ke naam badle nahi gaye — jaise repo me the waise hi (poora naam + version).
- Purane / hataye gaye versions bhi rakhe (jaise PERSONAL FX v9.1–v9.3) — record ke liye.

## Pending
- ~~Lab data~~ hal (4 Dec): Lab `research/gold-killer/data/XAUUSDm_M1.csv.gz`. Data 19 Nov tak — naya data chahiye to INVESTOR-ID se dobara copy.
- 7-IDEA-BANK: Lab me GOLD KILLER v1.13 baseline + har idea ka test (score ⭐⭐⭐ tak le jaana).
- `4-SIRF-CHAT-ME` ke 17 EA ka .mq5 code dhoondh kar `code/` me daalna (VPS ke MQL5\Experts ya phone se, ya chat se).
- Branch par atke builds main me merge karne hain ya nahi, tay karna: AMC Last Candle v1.00, GOLD 1 HOUR v1.00, UT Bot Dual v1.00, ARADHAYA SCALPER v2.05, EMA20 M5 SCALPING v1.02, MEXA SCALP Trade EA v1.02.
- Har naye EA build ke saath yahan bhi copy + INFO.md update.
