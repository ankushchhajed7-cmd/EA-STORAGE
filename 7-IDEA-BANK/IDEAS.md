# IDEAS — sab ideas ek jagah

Format: **ID · Naam** — Kahan se · Kya hai · GOLD KILLER me kaise · Test kaise · Score · Status

Pehla target: **SAMU GOLD KILLER** ko aur behtar banana (abhi sabse safal EA). Uska sabse bada khatra: gold ek taraf lagatar chale to 1.3x basket gehri ho jaati hai (18 Nov: L16, equity DD ~14%).

---

## A. Apne EA se (vault me)

**A1 · Profit Bank / Unwind**
- Kahan se: Tithi Gold ka original EA (15 Oct analysis — jeetne wali trade chhote profit par alag band karke bank karta hai), GridTrend v3.31 (loss trade ko profit trades ke saath jodi banake band), StopCycle SplitVault (Profit / Loss virtual account).
- Kya: jeetne wale side ke chhote profits bank karo, us paise se haarne wali side ki sabse buri trade thodi-thodi kaato.
- GOLD KILLER me: deep basket (L6+) me sabse upar wali (sabse kharab) trade ko doosri side ke banked profit se kaatna → basket gehri nahi hogi.
- Test: Lab simulator me v1.13 vs v1.13+A1 — max level, max DD, net.
- Score: ⭐⭐ · Status: test baaki

**A2 · Level ke saath badhta gap**
- Kahan se: GRIDHEDGEEA v1.3 (5, 7, 9, 11… +$2 har level). GOLD KILLER memory: "wider gap" idea pehle deferred.
- Kya: L1–L5 $0.80, phir har level gap thoda badhe (jaise +$0.40).
- Kyun: tez trend me lot jaldi jama nahi honge. (Research B1 bhi yahi kehta hai: spacing ka DD par seedha asar.)
- Test: 3–4 alag step (0.20 / 0.40 / 0.60) Lab me.
- Score: ⭐⭐ · Status: test baaki

**A3 · Side freeze (ek side ka loss had paar → us side me naye level band)**
- Kahan se: GridTrend Strategy 2 (per-side DD par freeze, live cent account par mahina bhar theek chala).
- GOLD KILLER me: kisi side ka floating loss jaise $300 → us side naye level nahi, khuli trade chalu; doosri side normal.
- Score: ⭐⭐ · Status: test baaki

**A4 · Gehri basket me breakeven TP**
- Kahan se: GRIDHEDGEEA v1.8–v2.8 (average/breakeven TP).
- GOLD KILLER me: L6+ par $30 ki jagah "breakeven + $5" → gehri basket jaldi khatam.
- Score: ⭐⭐ · Status: test baaki

**A5 · Close verify + orphan check + apne magic ka DD**
- Kahan se: GRIDHEDGEEA v2.2 / v2.4 (live bug: dusre EA ka loss DD me gina; close fail hua to trade anaath).
- GOLD KILLER me: code check karna ki ye teeno pehle se hain ya nahi.
- Score: ⭐⭐⭐ (live me saabit) · Status: v1.13 code me jaanch baaki

## B. Duniya ke researchers / developers se

**B1 · Finite cycle + regime gate (Taranto, PhD 2022)**
- Kahan se: A. Taranto, "Bi-Directional Grid Constrained Stochastic Processes…" (USQ 2022); MQL5 article 21833. Details: RESEARCH-NOTES.md.
- Kya: bi-directional grid hamesha chalta rahe to ant me ruin; **chhote, restart hone wale cycle** + market ke haal (regime) se on/off se hi positive ho sakta hai. Sabse bura haal = **kam volatility wala ek-taraf trend**; sabse achha = **range + volatility**.
- GOLD KILLER me: (1) START window + max TP pehle se finite cycle hai ✔. (2) Naya: **cycle ki umar ki seema** + **cycle equity kill %**. (3) Naya: **σ/μ gate** (volatility ÷ drift) — drift zyada ho (seedha trend) to START mana / RED.
- Score: ⭐⭐ · Status: Lab me σ/μ gate test karna

**B2 · ATR(D1) se grid gap**
- Kahan se: Taranto thesis — best static spacing ≈ daily range ka 10–15%; MQL5 EA default ATR(D1) × 0.12.
- GOLD KILLER me: $0.80 fixed ki jagah ATR(D1) × k (cycle shuru par ek baar). Gold ka din ka range bada ho to gap apne aap bada.
- Test: k = 0.02 / 0.03 / 0.05 (GK chhota grid hai, isliye chhota k) vs fixed $0.80.
- Score: ⭐⭐ · Status: test baaki

**B3 · Context layer alag (signal ≠ permission)**
- Kahan se: MQL5 blog "Why Your Gold EA Breaks When the Regime Changes" (Nov 2026): session, spread, volatility regime, macro calendar ek alag layer.
- GOLD KILLER me: app ka GREEN/RED + EA ka SAFE EXIT pehle se isi tarah ✔. Naya: volatility ratio (chhota ATR ÷ lamba ATR) > 1.5 → risk aadha / START mana.
- Score: ⭐⭐ · Status: test baaki

**B4 · Market structure (HH-HL / LH-LL)**
- Kahan se: price action (Al Brooks / SMC ki basic baat); swing nikalne ka ZigZag code BTC EA me pehle se.
- GOLD KILLER me: M15 structure neeche (LH+LL) → BUY side me naye level band; pehla HH bane to khule. SELL ulta.
- Score: ⭐ · Status: niyam pakka likhna + test

**B5 · W / M pattern (double bottom / top)**
- Kahan se: Thomas Bulkowski (Encyclopedia of Chart Patterns, thepatternsite.com). Pattern = neckline (beech wala peak) ke upar close par hi pakka. Bulkowski ke hisaab se Adam & Eve double bottom ke bull market me 12% break-even failure, 69% price target (stocks, daily).
- Dhyan: wo stocks / daily ke number hain, gold M5–M15 par alag honge — hume apna test chahiye.
- GOLD KILLER me: deep bounce (L8 par 0.20 lot) **sirf W confirm hone par** (BUY) / M par (SELL).
- Score: ⭐ · Status: niyam (do low ka farak $, candle doori, neckline close) + test

**B6 · Pichhle din ka High/Low sweep**
- Kahan se: apna DailyLevelSweep_Gold EA (liquidity sweep / false breakout).
- GOLD KILLER me: price PDH/PDL tod ke wapas andar → us disha ki basket ka START achha mauka (app me dikhana).
- Score: ⭐ · Status: test baaki

**B7 · Meta-labeling (López de Prado)**
- Kahan se: M. López de Prado, Advances in Financial Machine Learning (2018), ch. 3 — triple barrier + meta-labeling.
- Kya: pehla model disha deta hai, doosra sirf "is trade ko lo ya chhodo / kitna lot" decide karta hai.
- GOLD KILLER me: har purane START ka record (v1.12 se `cyc`) → data jama ho to ek simple model "is START ka TP aayega ya SAFE EXIT" seekhe → app ka GREEN/RED behtar.
- Score: ⭐ · Status: pehle 100+ START ka data chahiye

**B8 · Walk-forward + Monte Carlo + incubation (Kevin Davey, Robert Pardo)**
- Kahan se: Kevin Davey (Building Winning Algorithmic Trading Systems, 2014); walk-forward analysis — Robert Pardo (1992).
- Kya: setting ek data par chuno, alag (aage ke) data par jaancho; phir Monte Carlo; phir demo "incubation".
- Hum: Lab me har idea ka test isi tarah — tabhi ⭐⭐⭐⭐.
- Score: process (idea nahi) · Status: Lab me walk-forward jodna

**B9 · Efficiency Ratio (seedhapan)**
- Kahan se: Perry Kaufman (KAMA / Efficiency Ratio, "Trading Systems and Methods"). GK Command app me `L.trend` (net ÷ raasta) pehle se isi tarah.
- Kya: ER = (N candle me net move) ÷ (har candle ke move ka jod). 1 ke paas = seedha trend, 0 ke paas = range.
- GOLD KILLER me: M5, N=12 (1 ghanta). ER > 0.5 aur net neeche → BUY side ke naye level band; ER < 0.3 → dono side normal.
- Score: ⭐⭐ · Status: test baaki (2 Dec: trend filter discussion)

**B10 · Linear regression slope + R²**
- Kahan se: aam statistical trend naap (regression line ka dhalaan + kitni seedhi).
- GOLD KILLER me: M15, 20 candle; slope tez + R² > 0.7 = pakka trend → ulti side freeze.
- Score: ⭐ · Status: test baaki

**B11 · Trend Score (B4 + B9 + B10 milake, 0–100)**
- Kya: structure (HH-HL / LH-LL) disha bataye, ER aur R² taakat. Score 0–100 app aur EA dono me.
- GOLD KILLER me 3 jagah: (1) START se pehle — score 70+ ho to RED / START mana; (2) chalti basket — trend ke ulti side me naye level band (freeze), trend wali side chalti rahe; (3) SAFE EXIT ka "15 min $12 ek disha" niyam iski jagah.
- Score: ⭐ · Status: Plan 1 ka mukhya hissa — Lab test baaki

## C. Ankush ke apne ideas (baaki)
- C1 · GOLD KILLER "Strategy 2" — ~$1,000 DD ke baad recovery mode (25 Nov, final nahi).
- C2 · RSI / ADX se alag naye indicators (2 Dec): high-low pattern, M / W → B4, B5.
- C3 · Trend Score (B11) SAMUSIGNAL AI me bhi (2 Dec): manual LIMIT trade (PERSONAL FX) ke liye. App me pehle se: decide.html ka 🏔 Structure + 🧭 Alignment agent (Gemini), deciderules `structure()` / `alignment()` / `effRatio`. Naya: bina AI ka pakka 0–100 score har Analysis / Scan par; pehle sirf dikhana + paper record me 'trend ke saath / ulta' likhna; 100 trade ke baad tulna. Ek hi niyam JS (app) + MQL5 (GOLD KILLER) dono me.
