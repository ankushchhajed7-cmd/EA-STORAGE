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

**B12 · Variance Ratio (range hai ya trend — ganit se)**
- Kahan se: Lo & MacKinlay (1988) Variance Ratio test; MQL5 article 24572 (K. M. Oyetunde, Nov 2026) me poora MQL5 code; N. Firoozye blog (2025). Details: RESEARCH-NOTES §6.
- Kya: VR(k) = k candle ke return ka variance ÷ (k × 1 candle ka variance). VR ≈ 1 = random; **VR < 1 = price wapas aati hai (range — grid ke liye achha)**; **VR > 1 = ek disha chalti hai (trend — grid ke liye khatra)**. Z* (robust) se pata chalta hai farak asli hai ya sirf shor.
- GOLD KILLER me: M15 close, 200 candle, k = 5. START se pehle: VR > 1 aur Z* > +1.96 → START mana / RED. Chalti basket me VR tezi se 1 ke upar jaaye → ulti side freeze (A3 / B11 ke saath).
- Dhyan: M1 / M5 par VR < 1 aksar sirf bid-ask ka shor hota hai — M15 / H1 lo. Article me koi backtest nahi; EURUSD H1 par koi lag significant nahi nikla.
- Test: Lab me har purane START par VR nikaalo → jo cycle L10+ gaye unme VR zyada tha ya nahi? Phir gate ON vs OFF (max DD, net, max level).
- Score: ⭐ · Status: test baaki

**B13 · Choppiness Index (CHOP — range / trend, high-low se)**
- Kahan se: E. W. Dreiss (Australian commodity trader); TradingView CHOP docs. RSI / ADX se alag — sirf High, Low aur ATR se.
- Kya: CHOP = 100 × log10( 14 candle ka ATR(1) jod ÷ (14 ka sabse High − sabse Low) ) ÷ log10(14). 0–100. **61.8 se upar = choppy / range**, **38.2 se neeche = trend**. Disha nahi batata.
- GOLD KILLER me: M15 CHOP(14). START sirf CHOP > 50 par (range); CHOP < 38.2 → START mana. Disha ke liye B4 structure saath (B11 Trend Score ka ek aur hissa ban sakta hai, ER ki jagah ya saath).
- Test: Lab me CHOP gate ON vs OFF; 38.2 / 45 / 50 teen threshold.
- Score: ⭐ · Status: test baaki

**B14 · Drawdown floor sizing (Grossman & Zhou, 1993)**
- Kahan se: S. Grossman & Z. Zhou, "Optimal Investment Strategies for Controlling Drawdowns", Mathematical Finance 1993; C.-H. Hsieh, arXiv 2609.23272 (Sep 2026). Details: RESEARCH-NOTES §7.
- Kya: niyam — equity kabhi "α × ab tak ki sabse oonchi equity" se neeche na jaaye. Risk (lot) us **gaddi (cushion) = equity − α × peak** ke anupaat me. Peak ke paas = poora lot; floor ke paas = lot apne aap chhota, floor par zero.
- GOLD KILLER me: α = 0.90 (max ~10% DD). Agla level kholne se pehle: (cushion ÷ shuru ka cushion) se us level ka lot guna; cushion ek had se kam → naya level nahi (sirf khuli trade chalu). A3 (fixed $ par freeze) se farak: yahan dheere-dheere kam hota hai, ek jhatke me nahi. 18 Nov (DD ~14%) jaisa din 10% par ruk jaata.
- Dhyan: (1) Klass & Nowicki (2005): discrete time (asli trading) me ye niyam "optimal" nahi rehta — sirf guide. (2) Grid ko recovery ke liye gehre level chahiye; lot chhota karne se recovery dheemi / kuch cycle loss me band ho sakte hain — isliye net profit bhi dekhna.
- Test: Lab me α = 0.85 / 0.90 / 0.93 vs v1.13 — max DD, net, max level, kitne cycle loss me band.
- Score: ⭐⭐ (ganit me saabit, gold par test nahi) · Status: test baaki

**B15 · Hurst exponent "term structure" (Ernest Chan)**
- Kahan se: Ernest Chan blog, "Mean reversion, momentum, and volatility term structure" (Apr 2016). Details: RESEARCH-NOTES §9.
- Kya: alag-alag lag (τ) par return ka variance nikaalo; log(variance) vs log(τ) ki line ka dhalaan ÷ 2 = Hurst H. H = 0.5 random, **H < 0.5 = wapas aane wala (range — grid ke liye achha)**, **H > 0.5 = trend**. Chan ne dikhaya ki ek hi market alag samay-paimane par alag bartav karta hai — GLD (gold ETF) intraday H ≈ 0.505 (lagbhag random), daily H ≈ 0.469 (thoda range), aur badlaav ~16–32 din par.
- B12 (Variance Ratio) se farak: VR ek lag par haan/na deta hai; yahan **poori line** dekhte hain → pata chalta hai gold **kis timeframe / kitne samay tak** range jaisa chalta hai. Wahi samay cycle ki umar ki seema (B1) ban sakta hai — Chan ke blog ke comments me bhi "transition time = holding period ki had" ki baat hai.
- GOLD KILLER me: (1) Lab me XAUUSD M1→H4 ka H term structure ek baar nikaalo → jis paimane par H sabse kam, wahi grid ka timeframe / cycle umar. (2) Rolling H (M15, 200 candle) > 0.55 → START mana / RED; chalti basket me ulti side freeze.
- Signal AI me: Analysis par "H (M15/H1)" dikhana; LIMIT (wapas aane wala) trade sirf H < 0.5 par "achha", H > 0.55 par chetavni.
- Dhyan: H ka andaaza shor wala hota hai (chhoti window = galat); bid-ask bounce chhote timeframe par nakli mean reversion dikhata hai (B12 jaisa) — mid-price / M15+ lo. Chan ke number SPY/GLD 2013–16 ke hain, humare XAUUSD par dobara naapna.
- Test: Lab — (a) term structure ek baar; (b) purane START par H vs cycle kitna gehra gaya; (c) gate ON vs OFF: max DD, net, max level.
- Score: ⭐ · Status: test baaki

**B16 · NR7 / Inside bar — "sikudan ke baad phailaav" (Toby Crabel)**
- Kahan se: Toby Crabel, *Day Trading with Short Term Price Patterns and Opening Range Breakout* (1990); LuxAlgo NR4/NR7 concept page. Details: RESEARCH-NOTES §10. Sirf High / Low se — RSI / ADX se bilkul alag (Ankush ki C2 maang).
- Kya: NR7 = pichhle 7 candle me sabse chhota range (High − Low). NR4 = 4 me sabse chhota. Inside bar = High pichhli candle ke High se neeche aur Low pichhli ke Low se upar. ID/NR4 = dono ek saath. Niyam: market **sikudta – phailta** baari-baari; chhoti candle ke baad aksar badi (tez) candle aati hai — par **disha nahi batata**, aur "hamesha" nahi.
- GOLD KILLER me (ulta istemaal — grid ke liye khatre ki ghanti): H1 / H4 par abhi-abhi NR7 ya ID/NR4 bana ho → tez ek-taraf chaal aane ka chance → **START ruko** jab tak price NR candle ke High ya Low ke bahar nikal kar disha na bata de; nikal jaaye to sirf us disha ki side normal, ulti side ke gehre level band (B11 / A3 ke saath). Chalti basket ke dauraan H1 NR7 dikhe → naye level ka gap thoda bada (A2).
- Signal AI me: H1 NR7 / inside bar par LIMIT (wapas aane wala) trade par chetavni "breakout aa sakta hai"; breakout ke baad hi entry. App me ek chhota tag: "🔸 Sikudan (NR7)".
- Dhyan: page par koi pakke aankde nahi; Crabel ki tables purane futures market ki thi ("theek-thaak, chhota edge"). Bahut shaant / band market (Asia raat) me NR candle ka koi matlab nahi — ATR ki ek minimum had lagao.
- Test: Lab — purane cycle me: START se pehle H1 NR7 tha to max level / SAFE EXIT kitni baar, bina NR7 ke kitni baar. Phir "NR7 par START ruko" ON vs OFF: max DD, net, START ki ginti.
- Score: ⭐ · Status: test baaki

**B17 · Volatility se lot (Robert Carver) + "negative skew → target aadha"**
- Kahan se: Robert Carver, *Systematic Trading* (2015) — the7circles.uk ka saar (2020). Details: RESEARCH-NOTES §11.
- Kya: pehle tay karo roz kitna $ upar-neeche (1 standard deviation) sweekar hai = daily cash target (saal ka target ÷ 16). Phir lot = daily cash target ÷ (1 lot ka roz ka $ volatility). Volatility = 25 din ka standard deviation ya EMA-36. Roz dobara nikaalo; naya lot purane se 10% se kam alag ho to mat badlo. **Negative skew strategy (chhote-chhote profit, kabhi-kabhi bada loss — grid bilkul aisi hai) ka target aadha karo.**
- B14 se farak: B14 drawdown dekh ke lot ghatata hai (nuksaan ke baad); B17 market ki volatility dekh ke **pehle se** lot chhota karta hai (tez din se pehle). Dono saath ho sakte hain: lot = base × B17 vol scalar × B14 cushion.
- GOLD KILLER me: L1 ka 0.01 aur 1.3x seedhi same, par **poori seedhi ka base** = (aaj ka target ÷ ATR(D1) ya 25 din ka σ) — gold ka din ka range dugna ho to base lot aadha. Cent account par 0.01 se neeche nahi ja sakte → us din START hi mana (lot ki jagah "ON/OFF").
- Signal AI me: har Analysis ke saath "sujhaya lot" = (Ankush ka roz ka risk $ ÷ aaj ka ATR × $/point) — manual trade me bade din par apne aap chhota lot.
- Dhyan: Carver futures / multi-market trend system ke liye likhte hain; ek market + grid par seedha nahi lagta, sirf soch. Unki chetavni: backtest Sharpe 2+ ho to bharosa mat karo, ¼–⅓ ghata ke maano.
- Test: Lab — base lot = k ÷ ATR(D1) (k aisa ki average lot v1.13 jaisa) vs fixed: max DD, net, sabse bura din; aur "ATR(D1) > X par START mana" wala version.
- Score: ⭐⭐ (badi research / book me saabit, gold grid par test nahi) · Status: test baaki

**B18 · ADR gauge — "aaj ka din kitna kharch ho chuka" (today range ÷ ADR20)**
- Kahan se: Yuki Nakayama, MQL5 blogs "The XAUUSD Trading Day…" (4 Jul 2026) aur "Gold's Day in Three Sessions…" (13 Oct 2026). Details: RESEARCH-NOTES §12. Sirf High / Low se — RSI / ADX se alag.
- Kya: ADR20 = pichhle 20 din ke (High − Low) ka average. ADR% = aaj abhi tak ka range ÷ ADR20. Unke hisaab se: NY se pehle ~40% se kam = din ki chaal abhi baaki; ~90–130% = din lagbhag kharch; 130% se upar = sirf naye news par. 100% "chhat" ya reversal signal nahi — sirf "kitni jagah bachi".
- GOLD KILLER me: START ke waqt ADR% dekho — London / NY khulne ke paas ADR% < 40% → aage badi ek-taraf chaal ki jagah bachi hai → START ruko ya pehle 5 level ka gap bada (A2 / B2). ADR% 90–130% aur koi bada news nahi → din thaka hua, range ka chance → START theek. ADR% > 130% → news wala din, START mana. Chalti basket: ADR% 150%+ → ulti side freeze (A3).
- Signal AI me: har Analysis ke saath "ADR% aaj" + session (Tokyo / London / NY). LIMIT (wapas aane wala) trade ko 90%+ par "achha", 40% se kam (London / NY se pehle) par chetavni "abhi din ki chaal baaki".
- Dhyan: blog me koi backtest / aankde nahi (kitni baar din ADR paar karta hai — wo bhi nahi). Lekhak apna panel bechta hai. Server time broker ke hisaab se badalta hai.
- Test: Lab — purane har START par ADR% nikaalo → L10+ / SAFE EXIT wale cycle ADR% < 40% par zyada the ya nahi. Phir gate ON vs OFF: max DD, net, START ginti. Saath me ginti: XAUUSD me kitne % din range > 100% / 130% / 200% ADR20.
- Score: ⭐ · Status: test baaki

**B19 · Hidden (Semi-)Markov regime — 4 haalat: TrendUp / TrendDown / Range / HighVolChop**
- Kahan se: A. B. Gbadebo, MQL5 article 24460 (Sep 2026, HSMM); Zhuo Kai Chen, MQL5 article 16830 (Jan 2025, HMM). Details: RESEARCH-NOTES §13.
- Kya: market ki "chhupi haalat" ko model pehchaanta hai — 20 candle ke 3 naap (volatility ka badlaav, Kaufman ER, return skew) se 4 haalat. "Semi" = har haalat kitni der tikti hai uska bhi hisaab (M5 par max 60 candle), aur palatne se pehle 3 candle + 55% bharosa (hysteresis) → baar-baar flip nahi.
- GOLD KILLER me (sirf GATE, entry nahi): Range haalat → START theek; TrendUp / TrendDown → START mana + ulti side ke naye level band; HighVolChop → lot / level kam. Haalat ki "bachi umar" → cycle umar ki seema (B1 / B15 ke saath). B11 Trend Score ka "ML wala bhai" — pehle B11 (simple) test, phir dekhna HMM kuch aur deta hai ya nahi.
- Signal AI me: Analysis par haalat ka naam + bharosa %; LIMIT sirf Range haalat me.
- Dhyan (saboot milajula): HSMM ko seedha trade signal banaya to XAUUSD M5 (Jan–Aug 2026) par **loss**: PF 0.99, DD 32.26%, 2,336 trade (lekhak ne khud bataya, duration gate ka alag test nahi kiya). HMM sirf filter ke roop me: XAUUSD H1 out-of-sample PF 1.48 → 1.73 (70% trade hate), par rolling test (2004 se) PF sirf 1.10. Chen khud kehte hain simple volatility filter bhi itna hi kar sakta hai; overfit ka khatra. Model Python me train, MQL5 me chalana — mehnat zyada.
- Test: Lab — Python (hmmlearn) se 4-haalat model 1 saal par train, agle saal par: har START ki haalat vs cycle ka nateeja. Gate ON vs OFF vs B11 / B13 (simple filter) — agar simple jitna hi, to simple rakho.
- Score: ⭐ · Status: test baaki (B11 ke baad)

**B20 · Lambi momentum regime + hysteresis (mom250: 0.20 par ON, 0.15 par OFF)**
- Kahan se: Pavel Polikarpov, MQL5 blog "Regime filter for gold EAs: why trend lanes should sleep in a flat year" (14 Nov 2026). Details: RESEARCH-NOTES §14.
- Kya: mom250 = aaj ka close ÷ 250 din pehle ka close − 1 (din me ek baar). |mom250| ≥ 0.20 → "trend saal" ON; 0.15 se neeche aaye tabhi OFF (do alag had = hysteresis, roz flip nahi). Unke gold EA (XAUUSD H1, Jan 2024 – Nov 2026): gate ke saath net $4,724.76, PF 3.54, DD 9.31%, 331 trade; gate band: net $4,653.40, PF 2.97, DD 10.91%, 378 trade — DD thoda kam, profit lagbhag same. Par 2020–23 me usi EA ka DD 38.21% — gate bure saal ko nahi bacha paya.
- GOLD KILLER me (ulta istemaal — grid ka khatra): jab |mom250| ≥ 0.20 (gold saal bhar me 20%+ upar/neeche), tab **trend ki ulti side** ki seedhi chhoti: max level kam (jaise 16 ki jagah 10) ya 1.3x ki jagah 1.2x; trend wali side normal. 18 Nov jaisa ek-taraf din aksar bade trend saal me hi aata hai. **Hysteresis ka niyam humare saare gate (B9 ER, B12 VR, B13 CHOP, B15 H) me bhi** — ON aur OFF ki alag had, taaki gate har candle par na palte.
- Signal AI me: Analysis ke upar "📈 Saal ka trend: ON (mom250 +x%)" — trend ke ulta LIMIT par chetavni, trend ke saath wale ko pehli jagah.
- Dhyan: vendor (apna EA bechta hai), alag tarah ka EA (trend lane, grid nahi), sirf ek broker. Farak chhota hai. Din ka gate hai — intraday 18 Nov jaisi chaal ko akela nahi pakdega, sirf "kis saal me zyada sambhal ke".
- Test: Lab — v1.13 cycle ko mom250 ON / OFF din me baanto: L10+ aur SAFE EXIT kahan zyada? Phir "ON me ulti side max level 10" vs v1.13: max DD, net, sabse gehra level.
- Score: ⭐⭐ (gold data par dusre EA me DD thoda kam, profit same; humare grid par test nahi) · Status: test baaki

**B21 · Directional Change (intrinsic time) + overshoot ka niyam — "trend kitna aage jaayega" ka andaaza**
- Kahan se: Glattfelder, Dupuis, Olsen, "Patterns in high-frequency FX data: 12 empirical scaling laws" (Quantitative Finance 2011, arXiv 0809.1040); Glattfelder & Olsen, "The Theory of Intrinsic Time: A Primer" (arXiv 2406.07354, Jun 2024). Details: RESEARCH-NOTES §16. Sirf price ke high / low turning point se — RSI / ADX se bilkul alag; ZigZag jaisa par **% had (δ)** se, candle / timeframe se nahi.
- Kya: δ (jaise 0.25%) tay karo. Price apne aakhri high se δ% gire = "Directional Change (DC) neeche"; aakhri low se δ% chadhe = "DC upar". DC ke baad jo aage chaal jaati hai = **overshoot (OS)**. Paper (13 FX pair, 5 saal tick data) ka niyam: **average overshoot ≈ δ** (kul chaal ≈ 2δ), aur overshoot ~2 guna samay / tick leta hai. Lekin ye sirf average hai — zyada overshoot chhote, kuch bahut bade (lamba tail).
- GOLD KILLER me: (1) **Grid ka gap δ ke hisaab se** (samay / ATR nahi, chaal ke hisaab se). (2) Basket shuru hone ke baad trend δ se zyada chala = overshoot chal raha hai → average ke hisaab se ~1δ aur; **2–3δ ke baad** ki chaal "tail" hai — wahan se seedhi ka lot / level band (B22). (3) Lab me XAUUSD ke liye khud naapo: δ = 0.1% / 0.25% / 0.5% par OS ÷ δ ka average aur 95% / 99% — yahi batayega L16 jaisa 18 Nov kitna "durlabh" tha aur max level kitna rakhna chahiye.
- Signal AI me: Analysis par "DC: upar / neeche, overshoot abhi x δ" — LIMIT (ulta) trade sirf jab overshoot ≥ 1δ ho chuka (average poora), 0.3δ par chetavni "abhi trend ka average hissa baaki".
- Dhyan: paper FX (2002–07) ka hai, gold ka nahi. MQL5 article 23814 me EURUSD 2026 par count-law exponent −1.944 (paper −1.908, random walk −1.974) — yaani ye niyam **random walk me bhi lagbhag aate hain**; khud edge nahi, sirf naapne ka paimana.
- Test: Lab — XAUUSD tick / M1 se DC / OS table (δ teen); phir purane GK cycle: START ke waqt overshoot kitna ho chuka tha vs cycle kitna gehra gaya.
- Score: ⭐ (FX par research saabit, gold par naapa nahi) · Status: test baaki

**B22 · Alpha Engine — basket badi ho to gap chauda + lot chhota (inventory ke saath asymmetric)**
- Kahan se: Golub, Glattfelder, Olsen, "The Alpha Engine: Designing an Automated Trading Algorithm" (SSRN 2951348, 2017); M. M. Qamar, MQL5 article 23814 (1 Oct 2026) me EA. Details: RESEARCH-NOTES §17.
- Kya: ye bhi **counter-trend, trend ke ulta position jodta hai** (bilkul grid jaisa) — har δ par ek unit jodo (cascade), wapas aaye to ghatao (de-cascade). Unka grid-wale khatre ka ilaaj: **inventory 15 unit se upar → ulti disha (aur jodne wali) ki had 2× chaudi; 30 se upar → 4×**; aur saath me jodne wala unit **½, phir ¼**. Plus "Liquidity L" (0–1): DC / OS ka "surprise" naapta hai — L 1 ke paas = normal market, **L 0 ki taraf = ek-taraf (one-sided) market** → unit aur chhota.
- GOLD KILLER se farak: GK gehre level par lot **1.3× badhata** hai (martingale jaisa) — Alpha Engine ulta, gehri basket me **gap badhata + lot ghatata** hai. 18 Nov (L16) ka seedha jawab.
- GOLD KILLER me: L1–L6 v1.13 jaisa; **L7–L10: gap 2×, lot ka badhna ruke (1.0×)**; **L11+: gap 4×, lot ½**. L < 0.2 → naye level band (A3 / B11 ke saath). A2 (gap badhe) se farak: yahan lot bhi chhota aur L indicator saath.
- Signal AI me: L (liquidity) har Analysis par — L kam = ek-taraf market → LIMIT par chetavni.
- Dhyan: (1) Paper ke number (8 saal, 23 pair, 21.34%, DD 0.71%) humne article ke zariye padhe, khud paper nahi; leverage ke bina. (2) Article ka EA (EURUSD, 6 mahine, real tick): +10.68%, PF 2.21, DD 10.10%, 318 trade — par swap −620 aur aakhir me khuli 24 position ka zabardasti band −823; lekhak khud kehta hai "ek pair, ek samay — edge saabit nahi", aur poori position ka exit nahi = sabse bada khatra. (3) Random walk par 200 me 200 baar "realised" profit, par khuli position milake sirf 123/200 positive — **matlab realised profit dhoka deta hai, floating loss gino** (GK ke liye bhi wahi seekh). (4) Lot chhota karne se recovery dheemi — net profit dekhna zaroori.
- Test: Lab — v1.13 vs "L7+ gap 2× / L11+ gap 4× lot ½": max DD, net, sabse gehra level, kitne cycle SAFE EXIT; phir L gate alag.
- **Lab nateeja (4 Dec 2026, Lab v0.9.12, `research/gold-killer/SHIELD.md`; Exness M1 101 din, $10k):** v1.13 net $5,659 / max DD $3,772 (34.2%). **B22a** (L7+ gap 2×, deep ON): net $5,266 (−6.9%) / DD $3,567 (−5.4%); WF-2 (baad ke 40%) DD $2,781 → $691 par net $2,092 → $1,952 (−6.7%). **B22b** (deep OFF, L11+ gap 4× lot ½): net $4,659 / DD $2,552, max level 22; apni tulna (deep OFF $7,071 / $3,397) se net −34% → fail.
- Score: ⭐⭐ (Lab me DD thoda kam par **net kam** → niyam ke hisaab se ⭐⭐⭐ nahi) · Status: tested — B22a ka WF-2 DD bahut kam hua, isliye "gap 2× ki jagah 1.5×" jaisa halka roop agla test ho sakta hai

**B23 · High-Low se volatility (Parkinson / Garman-Klass / Rogers-Satchell / Yang-Zhang)**
- Kahan se: Parkinson (1980), Garman-Klass (1980), Rogers-Satchell (1991), Yang-Zhang (2000); MIT OCW 18.642 (P. Kempthorne, 2024) case study; B. Andrée (World Bank), arXiv 2603.02898 (2026). Details: RESEARCH-NOTES §18.
- Kya: ATR / close-to-close σ ki jagah **candle ke Open-High-Low-Close** se volatility. Close-to-close se kahin zyada sateek (Garman-Klass ≈ 7.4× efficient, MIT ke hisaab se) → **kam candle me sahi σ** → volatility badalne ka pata jaldi. Rogers-Satchell aur Yang-Zhang trend (drift) me bhi theek; Parkinson trend me galat (bias). Yang-Zhang gap (week open) bhi sambhalta hai.
- GOLD KILLER me: B1 ka σ/μ gate, B17 ka vol lot, B2 ka gap — sab me ATR ki jagah YZ(20, M15/H1). **Apna sawaal (source nahi, test karna):** trend me Parkinson zyada / RS kam dikhata hai → ratio Parkinson ÷ Rogers-Satchell ka badhna = ek-taraf drift ka sanket? Lab me dekhna.
- Signal AI me: Analysis par "Vol (YZ) aaj vs 20 din average" — 1.5× se upar = bada din, sujhaya lot chhota (B17).
- Dhyan: World Bank paper khaane ke daam (mahine ka data) par hai, trading par nahi; "jaldi pakadta hai" case study se, out-of-sample test nahi. Indicator khud disha nahi batata.
- Test: Lab — ATR vs YZ: kaunsa 18 Nov jaise din se pehle jaldi uthta hai (kitne ghante pehle 1.5× paar); phir B17 vol lot dono σ se.
- Score: ⭐ (ganit / statistics me saabit, gold grid par test nahi) · Status: test baaki

**B24 · MAE se basket ki had — "jeetne wali basket kabhi itni gehri nahi gayi" (John Sweeney)**
- Kahan se: John Sweeney, *Maximum Adverse Excursion: Analyzing Price Fluctuations for Trading Management* (Wiley, 1997); pehla lekh Stocks & Commodities (Oct 1985). NexusFi wiki + LuxAlgo MAE/MFE page (community saar). Details: RESEARCH-NOTES §19.
- Kya: har trade ke dauraan price **kitna ulta gaya (MAE)** aur kitna sahi disha me (MFE) — likh lo. Phir jeetne wali aur haarne wali trades ka MAE alag-alag histogram. Aksar jeetne wali trades zyada ulta nahi jaati, haarne wali jaati hain. Jis had ke paar **jeetne wali lagbhag koi nahi gayi** (jaise jeetne walon ka 95th percentile + thoda), wahi stop.
- GOLD KILLER me (cycle = ek "trade"): Lab ke har purane basket ka MAE = sabse gehra level + sabse bura floating $ + kitne minute. TP par band hui baskets vs SAFE EXIT / loss wali — dono ka histogram. Agar TP wali 95% baskets L9 / −$X se pehle hi laut aayi, to **max level / basket stop wahi** (abhi 22 / 16 andaaze se). Saath me "samay MAE": jo basket N minute me TP nahi hui, uske TP hone ka chance kitna bacha (B1 cycle umar ka data-wala jawab).
- Signal AI me: paper record ke har trade ka MAE (entry se kitna ulta gaya) — jeetne walon ka 95% MAE = sujhaya SL; LIMIT trade ka SL andaaze se nahi, data se.
- Dhyan: (1) 200+ basket chahiye (30 par curve-fit); 101 din me baskets kaafi hain par sirf ek samay. (2) Volatility badle to MAE badalta hai — news / tez din alag naapo (B18 / B23 ke saath). (3) M1 candle ke andar raasta pata nahi → MAE thoda galat (tick data behtar). (4) 95% wali had bhi past se fit — walk-forward me jaancho.
- Test: Lab — v1.13 ki baskets ka MAE table (TP vs SAFE EXIT); phir "MAE-had par basket band" vs v1.13: max DD, net, kitni TP-wali baskets galti se kati.
- **Lab naap (4 Dec 2026, v1.13, 308 basket):** TP-wali 275 basket — level P50 4, P95 8, max 8; sabse bura floating P50 −$20, P05 −$391. Loss wali 33 — level P95 7, P05 −$162. (Max 8 kyunki deep bounce L8 par grid rokta hai.)
- Score: ⭐⭐ (naap hua — ye khud filter nahi; "L9+ = TP-wali basket kabhi nahi gayi" ka niyam abhi test nahi) · Status: naap ho gaya, niyam ka test baaki

**B25 · TD Sequential "thakaan ginti" (Tom DeMark) — gehre level sirf jab trend thaka ho**
- Kahan se: Tom DeMark, *The New Science of Technical Analysis* (1994); Jason Perl, *DeMark Indicators* (2008); Oxford Capital Strategy pages (rules + 42 futures backtest 1980–2013). Details: RESEARCH-NOTES §20. Sirf close / high / low ki ginti — RSI / ADX se bilkul alag (Ankush ki C2 maang).
- Kya: **Setup 9** — lagatar 9 candle ka close, 4 candle pehle ke close se neeche (BUY setup = girte-girte thakaan) / upar (SELL setup). Beech me ek bhi candle toda to ginti phir se. **Countdown 13** — setup ke baad, close ≤ 2 candle pehle ka low (lagatar zaroori nahi), 13 tak ginti = gehri thakaan.
- GOLD KILLER me (ulta 18 Nov ka ilaaj): M5 / M15 par jis side ki basket gehri ho rahi hai (BUY side, price gir raha) — **L8+ ke naye level sirf jab us disha ka Setup 9 poora ho chuka** (girne ki thakaan); setup chal raha (count 3–8) = trend jawaan hai → naya level ruko (A3 freeze jaisa, par ginti se khule). Countdown 13 = "deep bounce" (B5 W pattern ki jagah / saath) ka mauka. Hysteresis (B20) ki zaroorat nahi — ginti khud reset hoti hai.
- Signal AI me: Analysis par "TD: BUY setup 7/9" jaisa tag — LIMIT (ulta) trade sirf 9 poora hone par "achha", 3–8 par chetavni "trend abhi jawaan".
- Dhyan: Oxford pages par koi pakka number text me nahi (sirf chart image + CFTC hypothetical disclaimer); daily futures ka test, gold intraday nahi. Bahut lambe trend me 9 ke baad doosra 9 bhi aata hai (thakaan ≠ palat). Perfection / TDST jaise baaki niyam pages par nahi mile — pehle simple 9 / 13.
- Test: Lab — har purani basket me L8 ke waqt TD count kya tha; L12+ gayi baskets me count 3–8 zyada tha ya nahi. Phir "L8+ sirf Setup 9 ke baad" vs v1.13: max DD, net, sabse gehra level.
- Score: ⭐ · Status: test baaki

**B26 · Ulcer Index + Martin ratio — DD ki gehraai AUR lambai ek number me (Lab ka scorecard)**
- Kahan se: Peter Martin & Byron McCann (1987/1989); Wikipedia "Ulcer index", StockCharts ChartSchool. Details: RESEARCH-NOTES §21.
- Kya: har din (ya ghanta) equity peak se kitne % neeche = R. **UI = √(R² ka average)**. Gehra DD zyada sazaa paata hai (square), aur lamba DD bhi (har din ginta hai). Max DD sirf ek sabse bura pal dekhta hai; UI poora "dard" dekhta hai. **Martin ratio (UPI) = (return − risk-free) ÷ UI** — Sharpe jaisa, par upar-neeche dono ki jagah sirf neeche ka dard.
- GOLD KILLER me: (1) Lab ki har tulna me max DD + net ke saath **UI aur Martin ratio** bhi likho — do idea me max DD same ho to UI batayega kaunsa kam der tak neeche raha. Ankush ka niyam "win % akela safalta nahi" ka ganit wala roop. (2) EA dashboard: pichhle 20 din ka UI ek had se upar → naye cycle ka lot chhota (B14 / B17 ke saath).
- Signal AI me: paper record ka UI + Martin ratio — "galat %" ke saath ek number jo bataye loss kitna gehra / lamba raha.
- Dhyan: process / naap hai, khud edge nahi. Equity kitni baar naapi (din / ghanta) se number badalta hai — sab test me ek jaisa rakho. Risk-free hum 0 maan sakte hain.
- Test: Lab ke `sim.mjs` result me UI + Martin jodna (baseline v1.13 ke saath) — tabhi baaki idea ke ⭐⭐⭐ ka faisla saaf.
- Jod (4 Dec 23:13): **CED (Conditional Expected Drawdown)** — Goldberg & Mahmoud (RESEARCH-NOTES §32): ek tay khidki (jaise 20 din) ke **max DD** ka bura 10% ka average. Lab me cycle list ko bootstrap (1,000 raaste) karke max DD ka vitran → "CED 90%" bhi scorecard me; ek akela backtest ka max DD kismat ho sakta hai, CED poori poonch dikhata hai (B29 EVT ke saath).
- Score: process (B8 jaisa) · Status: Lab scorecard me jodna

**B27 · Ehlers "Trend mode / Cycle mode" (Hilbert transform ka phase) — market lehar me hai ya seedha chal raha**
- Kahan se: John F. Ehlers — "Adaptive Trends and Oscillators" (Stocks & Commodities, May 2000); "Cycle Measurements" (MESA technical paper); *Rocket Science for Traders* (Wiley 2001); TA-Lib `HT_TRENDMODE` (1 = trend, 0 = cycle). Details: RESEARCH-NOTES §22. RSI / ADX se alag — signal-processing (DSP) se, price ki "lehar" ka naap.
- Kya: Hilbert transform se abhi ki **dominant cycle (lehar ki lambai, candle me)** aur uska **phase** nikalte hain. Lehar chal rahi ho (cycle mode) to phase usi raftaar se ghoomta hai jitni lehar ki lambai; **trend me phase lagbhag ruk jaata hai** → ye trend ka jaldi sanket (par disha nahi batata). Saath me "instantaneous trendline" (ek lehar par average) — price lehar ki aadhi se zyada candle tak trendline ke ek hi taraf = trend. Sine / LeadSine (phase + 45°) trend me shayad hi cross karte hain.
- Ehlers ki apni baat: tradable lehar sirf **~15% samay** hoti hai — yaani zyada samay market "cycle" nahi hai. Grid (GK) asal me lehar / range par jeet-ta hai → ye batata hai **kab grid ka mahaul hai**.
- GOLD KILLER me: M15 `HT_TRENDMODE` (MQL5 me TA-Lib ka C code port, ya Ehlers ka EasyLanguage). START sirf cycle mode (0) me; trend mode (1) lagatar N candle → START mana + chalti basket me ulti side freeze (A3 / B11). **Dominant cycle ki lambai** = cycle ki umar ki seema ka ek aur naap (B1 / B15 ke saath): agar lehar 30 candle M15 (~7.5 ghante) ki hai aur basket usse zyada der khuli → trend me phansi.
- Signal AI me: Analysis par "〰 Cycle mode (lehar ~N candle)" ya "➡ Trend mode" — LIMIT (wapas aane wala) trade sirf cycle mode me "achha".
- Dhyan: pages par **koi backtest number nahi**, aur poora decision niyam (thresholds) bhi text me nahi — TA-Lib source code (`ta_HT_TRENDMODE.c`) dekhna padega. Trendline me aadhi-lehar ka lag. Disha nahi deta → B4 structure saath. B9 ER / B13 CHOP jaisa hi kaam — Lab me dekhna kuch naya deta hai ya nahi (nahi to simple rakho).
- Test: Lab — Python TA-Lib (`HT_TRENDMODE`, `HT_DCPERIOD`) XAUUSD M15 par → har purane START par mode; L10+ / SAFE EXIT wale cycle trend mode me zyada the ya nahi. Phir gate ON vs OFF vs B13 CHOP: max DD, net, max level.
- Score: ⭐ · Status: test baaki

**B28 · FVG / "displacement" candle = ek-taraf chaal ki ghanti (FILL ka bharosa NAHI)**
- Kahan se: Andy Beren, Forex Tester, "Does Fair Value Gap Trading Work? A 264,541-Gap Backtest" (24 Nov 2026) — EURUSD, GBPUSD, USDJPY, **gold**, US tech index; 3 saal; 5M / 1H / 4H; control group ke saath. Details: RESEARCH-NOTES §23. Sirf High / Low se — Ankush ki C2 maang (structure / price action).
- Kya: FVG = 3 candle me candle 1 aur candle 3 ki range overlap na kare (beech ki badi candle ne "khaali jagah" chhodi). SMC kehta hai price wapas aake gap bharta hai. Study ka nateeja: **gap bharna khaas nahi** — EURUSD 1H par gap 81.9% bhara, par wahi doori ka ek aam level (control) 86.4% chhua gaya; gap ke edge par LIMIT entry ka jeet % 24.6–30.9%, jabki 1:2 par break-even 33.3% — **edge nahi**. Confluence jodne se aur kharab. **Kaam ki baat:** chhote gap (< 2 pip) 65.3% ek hi chaal me paar ho gaye, bade gap (> 10 pip) sirf 12.7% — **badi khaali jagah = price wapas nahi aata, aage bhaagta hai**.
- GOLD KILLER me (ulta istemaal — grid ki suraksha): M5 / M15 par **bada FVG (gap ≥ 0.5 × ATR14)** basket ki ulti disha me bane (BUY basket khuli, price ne neeche bada bearish FVG chhoda) → "displacement" = tez ek-taraf chaal shuru → us side ke naye level ruko (A3 freeze) jab tak price gap ke andar wapas na aaye. START ke waqt pichhle 1 ghante me bada FVG → START ruko. 18 Nov jaisa din aksar ek-do badi displacement candle se shuru hota hai — Lab me dekhna.
- Signal AI me: "gap bhar jaayega" wala LIMIT **mat lo** (study: edge nahi). Bada FVG dikhe to us disha ke ulta LIMIT par chetavni "displacement — wapas aana pakka nahi".
- Dhyan: vendor blog (apna software / MCP bechta hai) par pre-registered + control group — imaandar negative nateeja. Gold ka alag number nahi diya. Spread ke bina (gross). FXNX broker ka "gold 71% tap" wala lekh **bharose layak nahi** (number aapas me mel nahi khate, promo) — use nahi kiya.
- Test: Lab — XAUUSD M5 / M15 par saare FVG (size ATR ke hisaab se); (a) gold par bhi bade gap kam bharte hain? (b) purane GK cycle: L10+ jaane se pehle ulti disha ka bada FVG tha ya nahi; (c) "bada FVG → us side freeze" ON vs OFF: max DD, net, max level.
- Score: ⭐ (FX par bada study, gold ka alag number nahi; trading signal ke roop me negative) · Status: test baaki

**B29 · EVT (Extreme Value Theory) se "kitni badi chaal kitni baar" — max level / basket stop ka ganit**
- Kahan se: Q. Chen & D. E. Giles, "Risk Analysis for Three Precious Metals: An Application of Extreme Value Theory" (Univ. of Victoria EWP1704, 2017); K. Chinhamu et al., "Extreme Risk, VaR and ES in the Gold Market" (IBER 14(1), 2015); Bloss, Ernst, Geisinger, "EVT and Gold Price Extremes, 1975–2025" (Commodities 4(4), MDPI 2025). Details: RESEARCH-NOTES §24.
- Kya: normal (bell curve) maan ke "kitni badi chaal aa sakti hai" nikaalo to **gold ki badi chaal kam aanki jaati hai**. EVT sirf sabse badi chaalon (ek had ke upar — peaks-over-threshold) par alag curve (GPD) fit karta hai. Chen & Giles (gold, roz ka data 1968–2014): poonch (tail) ka shape ξ ≈ 0.17 (neeche) / 0.18 (upar) = **moti poonch**; 1% VaR: EVT −4.68% vs normal −2.95% (neeche), +4.72% vs +3.0% (upar) — yaani normal ~1.6× kam batata hai. Chinhamu (mahine ka data): GPD ne Kupiec / Christoffersen backtest pass kiya, normal / Student-t kuch me fail.
- GOLD KILLER me: B21 (overshoot) aur B24 (MAE) **data ginte** hain; EVT us data ki **poonch ka andaaza** deta hai — jo 101 din me dikha hi nahi (100 din me ek baar wali chaal). Lab me: har GK cycle ki umar (jaise 6 ghante) ke andar XAUUSD ki sabse badi ulti chaal ($) → GPD fit → "$X ki chaal 1% / 0.1% cycle me". Phir: L16 tak pahunchne ke liye kitne $ chahiye (seedhi ke gap se) → **L16 ka asli chance** + max level aisa ki 0.1% wali chaal par bhi equity DD ek had (jaise 10%) se kam. 18 Nov kitna durlabh tha, iska number.
- Signal AI me: har Analysis ke saath "aaj ki 99% chaal ≈ $X (EVT)" — LIMIT trade ka SL usse bahar, ya lot us hisaab se chhota (B17 ke saath).
- Dhyan: papers **roz / mahine** ke data par hain, intraday nahi; threshold chunna mushkil (Chen-Giles ne mean-excess plot ko bekaar paaya, stability plot + AIC liya) — threshold badle to number badle. Volatility samay ke saath badalti hai → pehle volatility se normalise (B23 YZ) phir EVT, warna purana shaant samay poonch ko chhota dikhayega. Ye khud edge nahi — **risk ki had** ka naap.
- Test: Lab — XAUUSD M1 se 6-ghante (aur 24-ghante) ki max ulti chaal; GPD fit (Python scipy `genpareto`); pehle 70% data par fit, baaki 30% par jaancho (kitni baar 99% had paar hui — ~1% honi chahiye). Phir "EVT se max level" vs v1.13: max DD, net.
- Score: ⭐⭐ (gold par published research, roz ke data; intraday grid par naapa nahi) · Status: test baaki

**B30 · Macro news "jump khidki" — FOMC / NFP / CPI ke aas-paas START band + chalti basket me naye level ruko**
- Kahan se: Neharika Sobti, "What triggers intraday price jumps and co-jumps in gold?" (International Review of Financial Analysis 105, 104380, 2025; COMEX gold futures + GLD, 2010–2018, high-frequency). MT5 Calendar API ka tareeka: U. K. Iorkumbul, MQL5 article 22580 (28 May 2026). Details: RESEARCH-NOTES §25. RSI / ADX se alag — **samay / ghatna** ka naap, price ka nahi.
- Kya: abstract ke hisaab se gold me intraday jump bahut durlabh (har interval ka chance 0.43%) par bade (neeche ka jump −1.78%, upar ka 1.59%), aur roz ke hisaab se 32% din me koi jump; **US macro news ~34% intraday jump "predict" karta hai, sabse bada FOMC rate faisla**. Liquidity (spread / order imbalance) bhi jump se pehle badalti hai. Matlab grid ke liye sabse khatarnak pal (ek jhatke me 4–5 level) ka ek-tihai **pehle se pata** hota hai — calendar par.
- GOLD KILLER me: MT5 `CalendarValueHistoryByEvent` se US HIGH importance (FOMC, NFP, rate, GDP; CPI MODERATE par bhi gold me bada — ON rakho) → (1) event se 30 min pehle se 30 min baad tak **START mana**; (2) chalti basket me us khidki me **naye level band** (A3 freeze jaisa), TP chalu; (3) FOMC din: pura NY session gap 1.5× (A2 / B2). Strategy Tester me API nahi chalta → article ka CSV logger tareeka (`NewsCalendarLog_XAUUSD.csv`). Signal AI / Smart Order ke liye bhi wahi file.
- Signal AI me: har Analysis / Scan par "⚠ 45 min me FOMC" — news khidki me LIMIT trade **mat lo** ya lot aadha; jaane ke baad 30 min ruk ke spread normal ho tab.
- Dhyan: poora paper paywall — sirf abstract padha; 34% ka matlab (kul jump ka hissa?) saaf nahi, kaunsa minute nahi diya; data 2010–2018 (aaj ka gold zyada tez). 66% jump bina calendar ke aate hain → ye akela 18 Nov jaise din nahi rokega (B11 / B28 saath). Bahut lambi khidki = trade kam. Article ke 30/30 min ka koi backtest nahi.
- Test: Lab — (a) XAUUSD M1 par 2025–26 ke FOMC / NFP / CPI time (CSV) ke ±30 min me sabse badi 5-min chaal vs baaki din: kitni guna; (b) purane GK cycle: L10+ / SAFE EXIT me se kitne news khidki me shuru / gehre hue; (c) "news khidki START + naye level band" ON vs OFF: max DD, net, max level, cycle kam kitne hue.
- Score: ⭐⭐ (peer-reviewed gold research + saaf MT5 tareeka; humare data par nahi) · Status: test baaki — calendar CSV chahiye

**B31 · Equity-curve switch — par pehle "replay test" se saabit karo ki GK ke loss "mausam" me aate hain**
- Kahan se: Michael Thomas Harty, MQL5 blog 782705, "Switching an EA Off Below Its Equity Curve Only Helps If Its Losses Come in Seasons" (1 Dec 2026; vendor, par saaf Monte Carlo); Mark Fric, StrategyQuant "Better results with equity control" (bina number). Details: RESEARCH-NOTES §26.
- Kya: EA ki "parchhai" equity (har trade gino, chahe liya ho ya nahi) ka 20-trade MA; parchhai MA ke neeche → asli trade chhodo (parchhai chalti rahe taaki wapas ON ho). Harty ka Monte Carlo (10,000 raaste × 1,000 trade, +1.5R / −1R): **random loss wala EA** — profit +125R → +81R, 95% DD 34.5R → 31R (sirf trade kam, faayda nahi). **"Mausami" EA** (55% / 35% jeet ke daur, ~50 trade lambe) — profit +125R → +127R, **95% DD 67.5R → 32R (−53%)**. Pehchaan: lag-1 autocorrelation kamzor test hai; **replay test** (liye trade ka avg R − chhode trade ka avg R) 300 trade par: random EA me +0.15R se upar sirf 12.5% baar, mausami me 51.1%. StrategyQuant: basic filter "aksar profit kam + DD zyada", chop me kharab.
- GOLD KILLER me: har **cycle** = ek trade (net $). Lab me pehle v1.13 ke saare cycle par replay test — agar chhode cycle ka avg R saaf negative (mausam hai) tabhi: parchhai-equity < MA20 (cycles) → naya START **paper mode** (EA sirf ginta hai) ya lot ½ (B14 / B17 ke saath). Agar random nikla → filter mat lagao (Harty: tab sirf lot chhota karo). Basket ke andar nahi — sirf START ke faisle par (grid ka exposure badalta hai, article ka model fixed-risk tha).
- Signal AI me: paper record ke trade par wahi replay test → agar Signal AI ke loss daur me aate hain, to "pichhle 20 trade MA ke neeche" par Analysis me "🟠 thanda daur — lot ½ / sirf A+ signal".
- Dhyan: Harty ka data simulated, asli EA nahi; grid / martingale par kisi ne naapa nahi. GK ki jeet % bahut oonchi → har cycle +chhota, kabhi −bada — R ka naap MAE / basket stop (B24) se tay karna. 101 din me cycle kam ho sakte hain (300+ chahiye) → walk-forward zaroori. Ye edge nahi, **risk switch** hai.
- Test: Lab — v1.13 cycle list → (1) replay test + autocorrelation; (2) MA10 / MA20 switch ON vs OFF: max DD, net, Ulcer (B26), max level; pehle 60% par MA chuno, baaki 40% par jaancho.
- Score: ⭐⭐ (saaf simulation + test ka tareeka; GK par naapa nahi) · Status: test baaki — Lab me naapna aasaan (cycle list pehle se)

**B32 · Intraday momentum ya palat — session ke pehle 30 / 60 min ki chaal aage chalegi ya ulti? (gold par saboot aapas me ulta)**
- Kahan se: Gao, Han, Li, Zhou, "Intraday Momentum: The First Half-Hour Return Predicts the Last Half-Hour Return", *J. Financial Economics* 129(2), 2018; Bouri, Ma, Xu, Zhou, "Night trading momentum…: Chinese metal futures" (SHFE gold, M1 2008–2021); **ulta saboot:** R. Fukushima, MQL5 blog 780305 (13 Nov 2026, XAUUSD M5, 2,158 din). Details: RESEARCH-NOTES §27.
- Kya: session khulte hi pehle 30 / 60 min ka net move → baaki session me **usi disha me chalega (momentum)** ya **palatega (reversal)**. Futures (SPY, China gold) me halka momentum mila, high volatility / news din me zyada. Par spot XAUUSD London par: pehle ghante ki disha 13:00 tak sirf 49.1% din aage gayi, aur **bada pehla ghanta** (≥ 1.16× 20-din avg) ke baad sirf 46.6% — matlab halka **palat**.
- GOLD KILLER me: GK grid ulti disha ka hai → palat = GK ke liye achha, momentum = basket gehri. Lab me naapo: har START (09:00 / 22:30 IST) se pehle ke 30 / 60 min ka net move (÷ ATR) bucket vs us START ka max level + net. Momentum nikla → bade pehle move par START ruko / jis side ki basket doobegi us side freeze (A3). Palat nikla → bade move ke **baad** hi START achha.
- Signal AI me: Analysis par "session ka pehla ghanta +$X (1.4× avg)" — LIMIT (ulta) trade ko gold London data ke hisaab se thoda sahara, par news din (Gao: momentum zyada) par chetavni.
- Dhyan: (1) saboot ulta-pulta — SPY / China futures ≠ XAUUSD spot. (2) Fark sirf 2–5% ka — akela signal nahi, sirf filter. (3) Fukushima blog me spread nahi, significance test nahi, aakhir me apne product ka promo. (4) China paper ke gold-wale number humne poore text me verify nahi kiye.
- Test: Lab — history.mjs jaisa: har START slot par pichhle 30 / 60 min ka net move (chhota / beech / bada) vs maxLv, net; 60 / 40 walk-forward.
- Score: ⭐ · Status: test baaki

**B33 · Larry Williams "volatility breakout" line — din ke open se k × kal ka range paar = trend din ki ghanti (disha ke saath)**
- Kahan se: Larry Williams (1982; *Long-Term Secrets to Short-Term Trading*, 1999); LuxAlgo "Volatility Breakout" concept page. Details: RESEARCH-NOTES §28. Sirf Open / High / Low — RSI / ADX se alag (Ankush ki C2 maang).
- Kya: upar ki line = aaj ka open + k × kal ka (High − Low), neeche ki = open − k × range; k aam taur par 1 se kam. Din me **jaldi** line paar = trend din ka sanket (Williams isi par breakout trade leta tha).
- B18 (ADR gauge) se farak: B18 sirf kitna range kharch hua (disha nahi); B33 open se **kis disha me** kitna door, kal ke range ke hisaab se → batata hai **kaunsi side ki basket** khatre me.
- GOLD KILLER me: price ≥ upar ki line (k = 0.5 / 0.7) → SELL basket (upar chalne par doobne wali) ke L5+ naye level band + us din START mana; neeche ki line paar → BUY side ulta. Lab me dekho: 11 Aug / 4 Nov / 18 Nov jaise din me basket gehri hone se **pehle** line paar thi ya nahi.
- Signal AI me: Analysis par "WVB: upar ki line paar ✅ (open +$X)" → us disha ke ulta LIMIT par chetavni.
- Dhyan: koi naapa hua aankda nahi mila (sirf niyam); Williams ne khud likha ki baad ke saalon me pehle jaisa kaam nahi kiya. Gold 24 ghante → "open" kaunsa (broker 00:00 / IST 03:30) tay karna. 2026 me gold ka din ka range ~4× (RESEARCH-NOTES §29) → k data se chunna, walk-forward zaroori.
- Test: Lab — har din line paar hone ka samay; line-paar din vs baaki din me GK max level; phir "line paar → ulti side freeze" vs v1.13: max DD, net, max level.
- Score: ⭐ · Status: test baaki

**B34 · Unger "Weekly Factor" / "Daily Factor" — 5 din (ya 1 din) ki body ÷ range = sikudan / anirnay ka naap (sirf OHLC)**
- Kahan se: Andrea Unger (World Cup Trading Championship vijeta), "The Weekly Factor Pattern", *Technical Analysis of Stocks & Commodities* Aug 2023 (Traders' Tips Sep 2023, MetaQuotes / TradingView / NinjaTrader code); Unger Academy "Daily Factor" video (25 Jul 2023); Unger "Day Drop" (Benzinga, Nov 2023). Details: RESEARCH-NOTES §30. RSI / ADX se alag — sirf Open / High / Low / Close ki banawat (Ankush ki C2 maang).
- Kya: **Weekly Factor** = |5 din pehle ka Open − kal ka Close| < f × (5 din ka sabse ooncha High − sabse neecha Low). Sach = 5 din me ghoome bahut par pahunche kahin nahi (sikudan / anirnay) → aage **phailaav** ka chance. f: 0.4–1.0 (MetaQuotes default 50%). **Daily Factor** = kal ki body ÷ kal ka range (chhoti body = anirnay). **Day Drop** = kal ka close apne range ke neeche ke 20% me (Unger ise long ke liye filter lete hain).
- B16 (NR7) se farak: NR7 sirf range chhota dekhta hai; Weekly Factor range bada ho sakta hai par body chhoti — "upar-neeche khoob, net kuch nahi" = **range market ka pakka roop**, jo grid ke liye achha hai, aur phir breakout ka khatra.
- GOLD KILLER me (Lab se chunna, do ulti sambhavna): (a) Weekly Factor sach (sikudan) → aaj breakout din ho sakta hai → START ke pehle 2 ghante ruko ya gap 1.3× (A2 / B2); (b) Weekly Factor jhooth (5 din ki body bada = trend chal raha) → trend ke ulti side ki basket me L5+ freeze (A3). Day Drop / "Day Rise" (close range ke upar 20% me) → agle din ulti side par chhota lot.
- Signal AI me: Analysis par "WF: sikudan (5 din body 18% of range)" → LIMIT (range) trade theek, par breakout chetavni; "WF: trend (body 72%)" → trend ke ulta LIMIT par chetavni.
- Dhyan: kisi page par **net / DD ke number nahi** — sirf crude oil 15m par Daily Factor se ~3,000 → ~1,800 trade, avg trade ~$4–5 → ~$50 (Unger Academy video, bina DD). Breakout system ke liye bana hai, grid ke liye nahi — asar ulta bhi ho sakta hai. Gold 24 ghante → din ka open (broker 00:00) tay karna. f data se chunna → walk-forward zaroori.
- Test: Lab — har din Weekly Factor (f 0.3 / 0.5 / 0.7) + Day Drop; un dino me GK ka max level / SAFE EXIT / net vs baaki din; phir (a) aur (b) dono niyam vs v1.13: max DD, net, max level; 60 / 40 walk-forward.
- Score: ⭐ (jaane-maane developer ka niyam, gold par number nahi) · Status: test baaki

**B35 · Initial Balance (session ka pehla ghanta) — IB ke andar close kahan hua → kaunsi side pehle tootegi + kitni door jaayegi**
- Kahan se: Market Profile (J. Peter Steidlmayer, CBOT 1980s; James Dalton, *Mind Over Markets*); 2 TradingView statistical script (NQ futures): "Initial Balance Statistical Mapping" (2013–2025, 3,000+ session) aur "NQ IB Odds" (1,814 session, Jun 2019 – Oct 2026). Details: RESEARCH-NOTES §31. Indicator nahi — **high / low structure** (Ankush ki C2 maang).
- Kya: IB = session ka pehla ghanta ka High / Low. NQ par: pehle ghante ka close IB ke **upar aadhe** me → IB High pehle tooti **77%** (Low 20%, koi nahi 3%); **neeche aadhe** me → IB Low pehle **74%**. Neeche ka breakout har size class me upar se zyada door gaya. Extension percentile: P90 upar +1.00%, neeche −1.37%. Feb 2025 ke baad extension ~10–15% chhota.
- B32 se farak: B32 pehle ghante ka **net move** (momentum / palat); B35 IB ke **andar close ki jagah** + IB ka size (pichhle 20 din ke session range se chhota / beech / bada) → **kaunsi side** aur **kitni door** (P75 / P90).
- GOLD KILLER me: START 09:00 IST (Asia) / 22:30 IST se pehle ka 1 ghanta = IB. Close IB ke upar aadhe me → upar tootne ka chance zyada → **SELL basket** (upar jaane par doobti) ke gehre level ka gap IB P90 extension tak chauda / L5+ freeze; neeche aadhe me → BUY side ulta. Chhota IB (pichhle 20 ke 0.58× se kam) → bada extension sambhav → START ruko.
- Signal AI me: Analysis par "IB: close upar aadhe (High pehle tootne ka itihaas ~77% — NQ)" → ulta LIMIT par chetavni; P90 extension ke bahar SL.
- Dhyan: saare number **NQ (Nasdaq) futures RTH** ke — gold 24 ghante, session ka "open" saaf nahi; dono script vendor ke, method poora nahi dikhta (ek protected). Win % jaisa 77% akela kaafi nahi — GK me asli sawal "basket kitni gehri hui". London / NY / Asia teeno IB alag naapne.
- Test: Lab — XAUUSD M1 par har START se pehle ka IB: (1) gold ke liye apni table (close upar / neeche aadha → kaunsi side pehle, extension P50 / P90); (2) IB side-freeze ON vs v1.13: max DD, net, max level; 60 / 40 walk-forward.
- Score: ⭐ (NQ par bada sample, gold par nahi) · Status: test baaki — B32 ke saath ek hi script me naapna aasaan

**B36 · "Nakli gold" (null model) test — GK ka profit grid ka hai ya sirf poonch bechne ka? (Lab ka imaandari test)**
- Kahan se: Kai-Yuan Chen, Kai-Hsin Chen, J.-S. Roger Jang (National Taiwan University), "Dynamic Grid Trading Strategy: From Zero Expectation to Market Outperformance" (arXiv 2506.11921, Jun 2025); B22 wala Alpha Engine random-walk test (MQL5 23814). Details: RESEARCH-NOTES §33.
- Kya: paper ka daawa — sikke jaisi (50/50) chaal par, fees ke bina, **seedhe grid ki expected kamaai = 0**; fees ke saath negative. Matlab grid khud koi edge nahi; profit tabhi jab market me sach me "wapas aana" (mean reversion) ho, ya grid tab chale jab range ho. Unka DGT (range ke bahar nikle to naye centre par grid reset, profit dobara lagao) BTC / ETH 2021–24 par chala, par lekhak khud kehte hain nateeja zyada tar crypto ke upar jaane se aaya — Sharpe / out-of-sample nahi. Alpha Engine random walk par bhi "realised profit 200/200" par khuli position milake sirf 123/200 (B22).
- GOLD KILLER me (naya — Lab ka test, EA ka feature nahi): v1.13 ko **nakli gold** par chalao — (1) asli XAUUSD M1 ke return ko 1-din ke block me shuffle (block bootstrap: volatility / session bachi rahe, din ka kram toote); (2) shuddh random walk (same σ). 200 raaste. Agar GK asli data par nakli data jitna hi kamaata hai aur nakli me kabhi-kabhi bada DD → GK ka profit = "chhota profit, kabhi bada loss" (poonch bechna), edge nahi → har filter (B11 / B13 / B20 …) ka asli kaam DD ki poonch kaatna hai. Agar asli data par saaf zyada → gold me sach me range / wapsi hai — kis session me, wahi START ka samay.
- Har naye idea ke liye bhi: idea asli data par DD kam kare **aur** nakli data par na kare → idea market ki asli baat pakad raha hai (curve-fit nahi). Ye ⭐⭐⭐⭐ ke walk-forward ke saath doosra jaanch.
- Signal AI me: paper record ke LIMIT niyam ko shuffle kiye price par chalao — nakli par bhi utna hi "jeet %" aaye to niyam me dum nahi.
- Dhyan: paper ka "zero" ka ganit do alag model jodta hai (seedhi chaal par negative, sikke par zero), fees ka hissa maana hua — saboot kamzor, par baat purani aur sahi (fair game par koi seedhi / martingale expected value nahi badalti). 101 din data → 1-din block me ~100 block, chhota. Ye test edge nahi deta, sirf **jhooth pakadta hai**.
- Test: Lab — `shield.mjs` me "null" mode: block-bootstrap 200 raaste → net / max DD / max level ka vitran vs asli; asli net nakli ke P95 ke upar hai ya nahi.
- Score: process (B8 / B26 jaisa) · Status: Lab me jodna (aasaan — sim pehle se)

**B37 · Sabse buri basket se capital + basket stop "har $X balance par $Y" (measuring run)**
- Kahan se: Pitt Petruschke, MQL5 blog 780312 "How much capital does a grid EA need? Sizing from the worst basket, not the average month" (13 Nov 2026; vendor — apne EA Snapback Pro / Fairway). Details: RESEARCH-NOTES §34.
- Kya: (1) **Measuring run** — chhota fixed lot aur bahut bada balance, taaki stop-out test ko beech me na kaate → sabse badi basket ka DD **$ me** saaf dikhe. (2) Capital = woh $ DD ÷ jitna % account neeche jaana sweekar (unka thumb rule ≤ ~35%) + aage ke liye margin; phir sabse gehri basket par margin / stop-out jaancho. (3) **Basket stop balance ke anupaat me** — unke Fairway EA (AUDCAD M5, 2024 – Oct 2026, real tick, $3,300): basket stop ke saath net +$226.54, max DD 9.0%, 6 basket stop, PF 1.16; **stop ke bina net −$539.02, DD 57.8%**. Default: har $3,500 balance par $150 (~4.3% har ruki basket).
- GOLD KILLER me: (a) Lab me v1.13 ka measuring run (lot 0.01 fixed, balance $1M) → sabse buri basket ka $ DD → "$10k par kitna L1 lot" ka data wala jawab (abhi lot andaaze se). Cent account ke liye wahi ganit. (b) **Basket stop = balance ka k%** (k = 3 / 4 / 5%) — B24 MAE (TP-wali P05 −$391 pe $10k = ~3.9%) ke saath milake: MAE batata hai TP-wali baskets kahan tak gayi, B37 batata hai account kitna sah sakta hai; jo chhota, wahi stop. A3 freeze se farak: freeze naye level rokta hai, ye poori basket band karta hai.
- Signal AI me: har manual LIMIT trade ka SL $ me = balance ka k% (fixed nahi) — "sujhaya lot" (B17) ke saath.
- Dhyan: vendor blog, apne EA ke backtest (live nahi), AUDCAD, gold nahi. Unki apni 20-pair setting March 2026 me $3,000 par stop-out hui (test me) — yaani "sabse buri basket" bhi past ki hai, aage badi aa sakti hai (B29 EVT se poonch). Basket stop se TP-wali kuch baskets bhi katengi → net dekhna. Swap wala saathi blog (780900) me koi number nahi (§15).
- Test: Lab — (1) measuring run: worst basket $; (2) basket stop 3 / 4 / 5% of balance vs v1.13: max DD, net, kitni TP-wali basket kati, Ulcer; 60 / 40 walk-forward.
- Score: ⭐⭐ (dusre grid EA par stop ke saath / bina ka saaf farak; gold par nahi) · Status: **GOLD KILLER par Lab FAIL (5 Dec 2026, Lab v0.9.13)** — basket stop 4% (mukhya): net $5,659 → **−$2,213**, DD $3,772 → $2,706; 3%: net −$702 / DD $1,570; 5%: net −$1,378 / DD $2,158; walk-forward ke dono hisse bhi minus (sirf 3% WF-1 +$309). 17 stop ne −$5.7k…−$7.3k pakka kiya — baseline me wahi baskets wapas aakar band hui. Measuring run: sabse buri basket floating **−$3,803** → ≤35% DD ke liye ~$10.9k capital. Seekh: GK me basket **kaatna** nahi, gehri banne se pehle **rokna** (gate / freeze / gap). Signal AI wala hissa (SL = balance %) alag hai, test nahi hua.

**B38 · Gol number ($x00 / $x50) — wahan palat, paar hone par tez chaal (Osler: TP orders gol number PAR, stop-loss uske THODA PAAR)**
- Kahan se: Carol Osler (NY Fed) — Staff Report 125 "Currency Orders and Exchange-Rate Dynamics: Explaining the Success of Technical Analysis" (2001; J. of Finance 2003) aur Staff Report 150 "Stop-Loss Orders and Price Cascades in Currency Markets" (2002). Details: RESEARCH-NOTES §35.
- Kya: ek badi bank ke ~9,600 asli order (USD/JPY, EUR/USD, GBP/USD, Aug 1999 – Apr 2000): **take-profit** order gol number (…00) par jama (~9.9% vs stop-loss 3.8%); **stop-loss BUY** gol number ke thoda upar (01–10: 14.3% vs 90–99: 6.9%), stop-loss SELL thoda neeche. Nateeja (minute data, 1996–98): (1) gol number par **palat zyada** (USD/DEM 59.3% vs mamooli level 54.8%; asar < 30 min); (2) gol number **paar hone ke baad chaal tez** (15 min me 0.061% vs 0.054%; asar ~2 ghante tak) — stop-loss ki "cascade" (price cascades = moti poonch ka ek kaaran).
- GOLD KILLER me (naya — level kahan lage): gold me gol number = $x00 / $x50 (aur $x10 chhote). (a) **Gol number paar hua (M1 close 0.5–1 ATR(M15) paar)** → ulti side ki basket me agle 60–120 min naye level band (cascade khidki) — A3 freeze ka "kab" wala trigger, indicator nahi, sirf price. (b) Basket stop / SL kabhi gol number ke thoda paar mat rakho (sabka stop wahi) — gol number se 1 ATR aage ya peeche. (c) Basket ka TP gol number se thoda pehle (jaise $x98), kyunki TP-wale sab wahi khade.
- Signal AI me: LIMIT entry gol number par (palat ka chhota edge, <30 min); SL gol number ke thoda paar par chetavni ("yahan sabka stop hai"); gol number paar hone ke baad 1–2 ghante ulta LIMIT par chetavni.
- Dhyan: data 25 saal purana, FX (gold nahi), ek bank, 7 mahine order; asar chhota (15 min me 0.007% farak) aur "saath hona", kaaran saabit nahi (lekhak khud). Gold ka $4,000+ par $x00 = ~2.5% door — $x50 / $x10 zyada kaam ke ho sakte hain → gold par apna naap zaroori.
- Test: Lab — XAUUSD M1 par (1) $x00 / $x50 / $x10 ko chhoone par palat % vs random level (jaise $x37); paar hone ke 15 / 60 / 120 min baad ki chaal vs random level; (2) (a) cascade-freeze ON vs v1.13: max DD, net, sabse gehra level, 60 / 40 walk-forward; B36 shuffle par bhi (gol number ka asar nakli data me nahi hona chahiye).
- Score: ⭐⭐ (FX par asli order data + minute data) · Status: **GOLD KILLER par Lab FAIL (6 Dec 2026, Lab v0.9.20)** — (a) cascade-freeze mukhya ($x00/$x50, 0.5 ATR, 90 min): net $5,659 → **$5,318**, DD $3,772 → $3,772 (koi farak nahi); WF-2 DD $2,781 → $2,461 par net $2,092 → $1,789. Sensitivity (1.0 ATR, 60 / 120 min, sirf $x00) sab net kam. Placebo ($x13 / $x37, gol nahi) ka asar bhi utna hi bada (ek ka DD $2,781) = raaste ki kismat. Cross study: gold par gol number paar hone ke baad usi disha me jaana 51–54% (placebo 47–51%), Dukascopy 2021–26 har saal 47–53% → gold M1 par 'cascade' nahi dikha. 6 saal (Dukascopy) me B38 6 / 6 saal baseline se kam. Signal AI wala hissa (LIMIT gol number par) alag hai, test nahi hua.

**B39 · W / M / Head-Shoulders ko "smooth" karke pakdo (Lo-Mamaysky-Wang kernel regression) — B5 ka pakka, bina-andaaze niyam**
- Kahan se: Andrew Lo, Harry Mamaysky, Jiang Wang (MIT), "Foundations of Technical Analysis: Computational Algorithms, Statistical Inference, and Empirical Implementation" (J. of Finance 55(4), 2000; NBER w7613). Details: RESEARCH-NOTES §36.
- Kya: price ko pehle kernel regression se **smooth** karo (shor hatao), phir smooth line ke local high / low se pattern ki geometry se pehchano — 10 pattern (H&S / ulta H&S, broadening, triangle, rectangle, **double top / double bottom**). US stocks 1962–96 (har 5 saal me 50 stock): sabse zyada mile double top / bottom, phir H&S. Pattern ke baad ke return ka vitran aam return se alag → "kuch pattern sach me jaankari dete hain", Nasdaq par zyada. Lekhak khud: jaankari ≠ trading profit; Jegadeesh: akela trade system nahi, out-of-sample niyam chahiye.
- GOLD KILLER me: B5 (W / M) ka niyam **andaaze se nahi** — M15 close par chhota kernel smooth (jaise 5–8 bar) → do low ($ me ±0.3 ATR ke andar) + beech ka high (neckline) + neckline close = W. Use: (a) deep level (L8+) BUY sirf W confirm par, SELL sirf M par (B5 wala); (b) ulta: basket ki side ke khilaaf M / H&S top bana (BUY basket chalu, price M bana ke neckline toda) → BUY side freeze. Same code se B4 structure (HH-HL) bhi smooth swing par — ZigZag se kam jhoothe swing.
- Signal AI me: Analysis par "W bana (smooth swing), neckline $X" — bina AI, pakka niyam; W / M ke khilaaf LIMIT par chetavni.
- Dhyan: stocks, daily, 1962–96 — gold M15 par alag. Pura paper nahi padha (sirf abstract + CFA summary), isliye threshold / bandwidth ke number yahan nahi; apni setting Lab me — walk-forward zaroori (pattern niyam me bahut "knob" hain = curve-fit ka khatra). Kernel smooth "aage ka data" na dekhe (sirf pichhle bar — one-sided).
- Test: Lab — XAUUSD M15 par W / M detector (one-sided smooth) → (1) pattern ke baad 1 / 4 / 12 ghante ka return vs random time (B36 shuffle ke saath); (2) L8+ sirf W/M confirm par vs v1.13: max DD, net, sabse gehra level, 60 / 40 walk-forward.
- Score: ⭐ (bada academic saboot par stocks daily; gold par nahi) · Status: niyam likha (upar), test baaki

**B40 · "Triple penance" — strategy kab band karein: DD ki gehraai AUR paani ke neeche ka samay (Bailey & López de Prado)**
- Kahan se: D. H. Bailey, M. López de Prado, "Stop-outs under serial correlation and the triple penance rule", Journal of Risk 18(2), 2015. Details: RESEARCH-NOTES §37.
- Kya: strategy ke apne aankde (har din / hafte ka avg μ aur σ) se ganit: 95% bharose par sabse bada nuksan MaxQL = (Z·σ)² ÷ 4μ, aur paani ke neeche (peak se neeche) ka samay TuW = (Z·σ ÷ μ)². **Triple penance:** nuksan se wapas aane me usse **3 guna** samay lagta hai jitna nuksan banne me laga (Sharpe kuch bhi ho). Serial correlation (loss ke baad loss) ho to nuksan aur samay dono kaafi bade (unka hedge-fund udaharan: MaxQL 3.79% → 11.60%, TuW 21 → 74 mahine). **Stop-out niyam:** abhi ka nuksan + kitne din se → "isse wapas aane me kitna samay lagega" (implied TuW); wo strategy ke apne 95% TuW se zyada → strategy band / lot kam — DD had chhoone se pehle bhi.
- GOLD KILLER me: B37 ne dikhaya ki **basket** kaatna GK ka edge maar deta hai. B40 basket nahi, **poori strategy** ka switch hai: Lab ke din-wise P/L (v1.13) se μ, σ, lag-1 correlation → GK ka apna "95% DD" aur "95% paani ke neeche din". Live / demo me agar DD ya din is had ke paar → EA "PAPER" / lot ½ jab tak naya high na bane (B31 equity switch ka ganit wala, bina andaaze ka version). Saath hi **saboot ka naap**: Lab ka DD $3,772 (34%) GK ke apne μ / σ se "normal" hai ya poonch — agar ganit wala 95% DD isse bahut chhota aaye to path par gehri basket ka risk (B29 EVT) zyada.
- Signal AI me: paper record (AI sahmat) ka μ / σ → "is record ke hisaab se 95% bura daur = −$X ya Y din"; asli record is had ke paar → "signal record toota — lot ½ / ruko" chetavni.
- Dhyan: ganit normal (ya AR(1)) maanta hai — GK ka P/L moti poonch wala (chhote profit, kabhi bada floating) → asli had ganit se badi ho sakti hai; isliye sirf **upar wali seema** nahi, "kam se kam itna to hoga hi" ki tarah padhna. AR(1) ke formula paper me numerical, humne pure nahi padhe.
- Test: Lab — v1.13 ka din-wise P/L (101 din) → μ, σ, φ → MaxQL / TuW (IID + AR(1)); 60 / 40: pehle 60% se had banao, baaki 40% me kitni baar paar hua aur us waqt band karte to net / DD kya hota (B31 jaisa replay).
- Score: ⭐⭐ (peer-reviewed ganit; humare data par nahi) · Status: test baaki — Lab me aasaan (din-wise P/L se)

**B41 · Level kitni baar "bachaa" — jitne zyada bounce, utna aage bounce ka chance (Chung-Bellotti 2021) — high / low structure se naya indicator**
- Kahan se: K. Chung, A. Bellotti, "Evidence and Behaviour of Support and Resistance Levels in Financial Time Series" (arXiv 2101.07410, 2021). Saath me MQL5 blog 780740 (E. Lolang, 15 Nov 2026, XAUUSD H1 2004–2026 — promo, control nahi). Details: RESEARCH-NOTES §38.
- Kya: support / resistance = rolling khidki ka low / high ± ek chhoti patti (series ki avg chaal γ). Minute data (EURUSD, Brent, LLOY 2018): level par pichhle bounce jitne zyada, agle bounce ka chance utna zyada, aur ye asar **shuffle kiye nakli data me nahi** (permutation test) → asli price ki aadat. Asar samay ke saath ghatta (EURUSD par ~350 min me 50% ke paas). Gold H1 blog (promo): pehla test 56% tika, 1 baar bachne ke baad 62.5%, 5 baar ke baad 70% — par random point bhi "react" karte, profit nahi naapa.
- GOLD KILLER me (RSI / ADX se alag — sirf high / low): (a) **deep level / deep bounce (L8+) sirf mazboot level ke paas** — basket ki disha ka M15 level jisne 2+ baar bounce diya, uske ±γ me hi deep bounce trade; (b) **mazboot level toota** (2+ bounce wala level close se paar) → ulti side freeze 60–120 min (B38 gol number cascade jaisa, par level apne data se); (c) START tabhi jab price kisi 2+ bounce level ke beech range me ho (dono taraf diwaar) — ek-taraf trend me aise level nahi bante.
- Signal AI me: har LIMIT entry ke paas "level ne 3 baar bachaya (pichhle 4 ghante me)" ya "naya level, 0 bounce" → kam bounce wale level par LIMIT chetavni; mazboot level toota to ulta LIMIT mat lo.
- Dhyan: paper me gold nahi, sirf 2018, ek heuristic level (lekhak khud "simple"); high bounce-count ke sample chhote; asar khidki (minute) pe hai, ghante bhar me ghatta. Bounce ≠ profit. Gold blog vendor promo.
- Test: Lab — XAUUSD M1 / M15 par (1) bounce-count → agla bounce % vs **shuffle** data (B36 ka hi tareeka; nakli me asar na ho); (2) (a) / (b) ON vs v1.13: max DD, net, sabse gehra level, 60 / 40.
- Score: ⭐⭐ (paper + nakli-data control; gold par nahi) · Status: test baaki

**B42 · Trade-sequence entropy — "chaal me order aa gaya" = badi chaal aane wali (disha nahi, sirf size)**
- Kahan se: Mainak Singha (NASA Goddard / Catholic Univ. of America), "Hidden Order in Trades Predicts the Size of Price Moves" (arXiv 2512.15720, Nov 2025). Details: RESEARCH-NOTES §39. RSI / ADX se bilkul alag — information theory (entropy) se, price + volume ki "banawat" ka naap.
- Kya: har trade ko 15 haalat me daalo = price badla (−1 / 0 / +1) × volume quintile (1–5). Pichhle 120 second ke trade se 15×15 transition matrix → uski entropy (0–1, log 15 se bhaag). **Kam entropy = trade ek dhaanche me chal rahe (order / ek-taraf flow)** → agle 5 min ki chaal badi. SPY tick (36 din, 3.85 crore trade): sabse kam entropy wale 20% me avg |5-min chaal| 8.14 bps vs sabse zyada wale me 3.75 bps (2.17×); entropy 5th percentile se neeche → 15.3 bps (unconditional 5.29 ka 2.89×). Disha ka andaaza 45% (50% se behtar nahi) → **sirf size batata hai, disha nahi**. Label-shuffle placebo ratio 1.02 ± 0.08 (asli 2.17, z = 14.4); 5-fold walk-forward me ratio 1.89–2.41.
- GOLD KILLER me (grid ka khatra = badi chaal, disha kuch bhi): M1 bar (tick nahi) par adapt — haalat = M1 close badla (−/0/+) × tick-volume quintile, khidki 60–120 bar. (a) Entropy apne 5–10th percentile se neeche → **START ruko** (badi chaal aane wali); (b) chalti basket me entropy kam + chaal basket ke khilaaf → us side naye level 30–60 min ruko (A3 freeze ka "kab" trigger). B23 (vol) se farak: vol batata hai chaal **ho chuki**, entropy chaal **se pehle** ka "dhaancha" pakadne ka daawa karta hai.
- Signal AI me: Analysis par "🔸 Flow entropy: kam (P5) — badi chaal aa sakti hai" → LIMIT par chetavni / SL door; entropy oonchi = shaant, LIMIT theek.
- Dhyan: sirf 36 din, ek asset (SPY), shaant VIX 14–22; ek din (29 Oct) se 38.5% profit; walk-forward ke folds ka hisaab 36 din me fit nahi baithta (paper ne samjhaya nahi). Tick + asli volume chahiye — MT5 gold me sirf **tick volume** (broker ka), M1 par adapt karna = alag cheez → apna naap zaroori.
- Test: Lab — XAUUSD M1 (tick volume) se rolling entropy → (1) entropy quintile vs agle 5 / 15 / 60 min ki |chaal| (B36 shuffle control ke saath — nakli me ratio ~1 hona chahiye); (2) "kam entropy par START ruko" ON vs v1.13: max DD, net, sabse gehra level, 60 / 40 walk-forward.
- Score: ⭐ (ek paper, shuffle control ke saath, par stocks / 36 din; gold par nahi) · Status: test baaki

**B43 · Risk-constrained Kelly (Busseti-Ryu-Boyd 2016) — lot aisa chuno ki "equity kabhi α se neeche" ka chance ≤ β (ganit se, andaaze se nahi)**
- Kahan se: E. Busseti, E. K. Ryu, S. Boyd (Stanford), "Risk-Constrained Kelly Gambling", Journal of Investing 25(3), 2016 (arXiv 1603.06183). Details: RESEARCH-NOTES §40.
- Kya: Kelly = lambi kamaai (E log) sabse zyada, par DD bahut — unke udaharan me Kelly ke saath "equity kabhi 70% se neeche" ka chance **39.7%** (doosre me 56.9%). Niyam: λ = log β ÷ log α; agar **E[(1 + r)^(−λ)] ≤ 1** (r = ek daur ka return lot ke saath) to P(equity kabhi α se neeche) < β — saabit (stopping-time). Convex hai → seedha hal. Unke number (α = 0.7, β = 0.1): RCK growth 0.043 vs Kelly 0.062, Monte Carlo DD-chance **7.3%** vs 39.7%; utna hi risk fractional Kelly se → growth sirf ~0.035 (RCK behtar). Bound thoda dheela (asli risk ~30% kam).
- GOLD KILLER me: har **cycle** = ek daur. Lab ki v1.13 cycle list se har cycle ka return (equity ke % me, L1 lot 0.01 par) → lot ka guna k (L1 = 0.01 × k, seedhi wahi 1.3×) aisa chuno ki E[(1 + k·r)^(−λ)] ≤ 1, jaise α = 0.85 (15% DD), β = 0.05. Ye "$10k par kitna L1 lot" ka data + ganit wala jawab (B37 measuring run ka agla kadam). B14 (floor sizing — chalte-chalte) aur B17 (vol lot) se farak: B43 **ek baar, saari cycle ki poonch dekh ke** base lot tay karta hai; teeno saath chal sakte hain. B29 EVT ki poonch daal ke (jo 101 din me nahi dikhi) aur surakshit.
- Signal AI me: paper record ke har trade ka R → "sujhaya risk % per trade" jisme 95% bharose se balance 15% se zyada na gire.
- Dhyan: ganit maanta hai har daur **alag-alag (IID)** — GK ki cycles me loss ke baad loss (B31 / B40 serial correlation) ho to asli risk zyada. Sirf jo cycles dekhi wahi poonch → 101 din me 18 Nov jaisi badi basket ek-do baar hi → B29 / B36 bootstrap ke saath. Lot chhota = net bhi chhota (ye risk / kamaai ka sauda hai, edge nahi).
- Test: Lab — v1.13 cycle list → λ (α 0.85 / 0.90, β 0.05 / 0.10) se k nikaalo (pehle 60% data par) → baaki 40% par k-lot ke saath v1.13 chalao: max DD, net, Ulcer / Martin vs lot 0.01; bootstrap 1,000 raaste me "equity < α" kitni baar (≤ β?).
- Score: ⭐⭐ (peer-reviewed ganit + Monte Carlo; humare data par nahi) · Status: test baaki — Lab me aasaan (cycle list pehle se)

**B44 · Mean-reversion "half-life" (Ornstein-Uhlenbeck) — gold kitni der me wapas aata hai → START gate + basket ki umar ki had + gap ka paimana**
- Kahan se: T. Leung & X. Li, "Optimal Mean Reversion Trading with Transaction Costs and Stop-Loss Exit" (arXiv 1411.5062, 2015); W. K. Bertram, "Analytic solutions for optimal statistical arbitrage trading", Physica A 389(11), 2010; Ernest Chan (§9 me "half-life ke liye OU" wali baat). Details: RESEARCH-NOTES §42.
- Kya: price ko OU process maano: dX = μ(θ − X)dt + σdB (θ = beech ka star, μ = wapas aane ki raftaar). **Half-life = ln2 ÷ μ** = beech se door gayi chaal ka aadha wapas aane me kitna samay. Barabar-wala phailaav σ_eq = σ ÷ √(2μ). Leung-Li ka saabit nateeja: (1) stop-loss jitna paas, **sabse achha take-profit utna chhota** (b* stop-loss L ke saath ghat-ta hai); (2) entry ka sahi ilaaka ek seemit patti hai jo stop se **upar** rehti hai (stop ke bahut paas entry = galat); (3) cost badhe to TP door, entry gehri. Bertram: trade ki lambai aur return ka mean / variance ka seedha formula. Unka udaharan (GLD-GDX): μ ≈ 16.7 / saal → half-life ≈ 10.6 trading din.
- GOLD KILLER me (B15 Hurst batata hai MR **hai ya nahi**, B44 batata hai **kitni jaldi**): rolling M15 (jaise 500 candle) par AR(1) fit: ΔX = a + b·X → μ = −ln(1 + b) ÷ Δt. (a) **b ≥ 0 (koi wapsi nahi) ya half-life apne P80 se upar → START mana**; (b) chalti basket ki umar > 3 × (START ke samay ka half-life) → wapsi "late" = trend ka shak → us side naye level freeze (basket kaatna NAHI — B37 FAIL ka sabak); (c) grid gap ko σ_eq ke guna me (jaise 0.5 × σ_eq) — ATR (B2) ka MR-wala vikalp. Leung-Li (1) GK ke A4 (gehri basket me TP chhota) ke saath mel khata hai.
- Signal AI me: Analysis par "⏳ Half-life (M15): ~X ghante" → LIMIT trade ka andaazan intezaar; trade X ke 2–3 guna se zyada khula = chetavni ("wapsi nahi aa rahi"); b ≥ 0 par LIMIT (wapas aane wala) trade na lo.
- Dhyan: gold seedha stationary nahi — chhoti window par AR(1) ka andaaza **nakli mean reversion ki taraf jhukta hai** (chhote sample ka bias) aur shor wala hai → window lambi, M15+ / mid-price. Papers pair-spread (stationary) ke liye hain, akele asset ke liye nahi; Leung-Li ke aage ke number (optimal levels) humne poore verify nahi kiye. Theory hai — gold grid par koi test nahi.
- Test: Lab — XAUUSD M1 → M15 rolling half-life; (1) har START par half-life vs cycle kitna gehra gaya (rank correlation + B36 shuffle control); (2) gate (a) + freeze (b) ON vs v1.13: max DD, net, sabse gehra level, 60 / 40 walk-forward.
- Score: ⭐ (peer-reviewed ganit, gold grid par saboot nahi) · Status: test baaki

**B45 · London gold "fix" khidki (LBMA Gold Price, 10:30 aur 15:00 London) — roz ka tay samay jab volume / volatility uchhalta hai**
- Kahan se: Caminschi & Heaney, "Fixing a Leaky Fixing" (Journal of Futures Markets 34(11), 2014) + UWA press note; Aspris, Foley, Grattan, O'Neill, "Towards a New Fix" (working paper 2015, COMEX 1-min data Feb 2012 – Apr 2015); Abrantes-Metz & Metz draft (2014) + LBMA Alchemist 73 jawab. Details: RESEARCH-NOTES §43.
- Kya: PM fix (15:00 London) shuru hote hi gold futures / GLD me volume + volatility tez; volume 1 min ke andar pichhle 20 min ke avg se ~50% upar; pehle ~4 min me jaankar traders ko fayda; shuru ke minute ki trade fix ki disha batati thi (kuch case me 90% se zyada); result publish hone ke baad koi khaas asar nahi. Aspris: gold PM fix ke pehle 5 min me ~10 bps chaal (AM ~4 bps), run-up publish se ~10 min pehle shuru; March 2015 ke electronic auction ke baad bhi gold me badlaav nahi dikha (sirf ~1 mahina data). Abrantes-Metz: 2004–2013 PM fix ke dauran badi chaal zyadatar neeche (kai saal ⅔+, 2010 me 92%) — LBMA ka jawab: 15:00 London = 10:00 New York (US data + NY liquidity), ye manipulation ka saboot nahi.
- GOLD KILLER me: **bina news calendar** ka roz ka tay khatra (B30 ko calendar CSV chahiye, ye nahi): 15:00 London ke −10 / +15 min (IST me sardi 20:30, garmi / BST 19:30) aur 10:30 London ke ±10 min → START mana; chalti basket me naye level 15 min ruko. 10:00 New York ke US data (ISM, consumer confidence, JOLTS) bhi isi khidki me aate hain — B30 ke saath ek hi gate.
- Signal AI me: "⏰ London PM fix 10 min me" → LIMIT entry fix ke baad tak ruko; khidki me SL thoda door ya lot ½.
- Dhyan: data purana (2001–2015) aur futures / ETF ka — Exness spot CFD par apna naap zaroori; disha (neeche) wala daava vivaadit, sirf **volatility / volume** wali baat lo. 10 bps = price ka 0.10% — GK gap ke muqable chhota ho sakta hai → pehle naapo ki asar hai bhi ya nahi. Exness server time → London time badalna (DST dhyan).
- Test: Lab — M1 data se minute-of-day avg |return| / range (London time) → 14:50–15:15 aur 10:20–10:45 vs din ke baaki minute (har din ka median, alag din ke same minute = control); asar mile tabhi gate ON vs v1.13: max DD, net, sabse gehra level, 60 / 40 walk-forward.
- Score: ⭐⭐ (peer-reviewed + gold minute data par 2 study; purana data, spot par nahi) · Status: test baaki — sirf timestamp, aasaan

**B46 · Inventory "reservation price" (Avellaneda-Stoikov 2008, Guéant-Lehalle-Fernandez-Tapia 2013) — basket jitni bhaari, utna dono side ka "beech" khisko; had Q par us side band**
- Kahan se: M. Avellaneda & S. Stoikov, "High-frequency trading in a limit order book", Quantitative Finance 8(3) 217–224 (2008); O. Guéant, C.-A. Lehalle, J. Fernandez-Tapia, "Dealing with the Inventory Risk. A solution to the market making problem" (arXiv 1105.3115, Mathematics and Financial Economics 2013, DOI 10.1007/s11579-012-0087-0). Details: RESEARCH-NOTES §44.
- Kya: market maker (jo dono taraf order rakhta hai — GK jaisa) ke liye ganit. Jitna maal (inventory q) jama, utna apna "sahi beech" (reservation price) r = s − q·γσ²·(T−t) khisakta hai: lambi (buy) inventory par dono quote neeche → naya buy door, bechna (unwind) paas. Kul spread = γσ²(T−t) + (2/γ)·ln(1 + γ/k). Guéant: inventory ki had ±Q — Q par us side ka quote **band** (sirf ulti side chalu); lambe samay ka seedha formula: bid / ask ki doori me (2q ± 1)/2 × √(γσ²/(2kA) × (1+γ/k)^(1+k/γ)) — yaani skew **q ke saath seedha** aur **σ ke saath** badhta hai. A-S simulation (1000 raaste): γ = 0.1 par inventory-wali strategy profit 65.0 / std 6.6 vs seedhi (symmetric) 68.4 / std 12.7 → **utaar-chadhaav ~aadha, profit ~5% kam**; γ = 0.01: 68.6 / 8.7 vs 68.8 / 12.8; γ = 1: 31.4 / 5.0 vs 44.0 / 11.0 (zyada γ = profit bahut kam).
- GOLD KILLER me (B22 se alag: B22 = level ginti par seedhi seedhi; B46 = net lot × σ² se lagataar): net inventory q = buy lot − sell lot (lot ki unit me), σ = M15 volatility (B23 YZ). (a) **bhaari side ka agla level** gap + κ·|q|·σ² door; (b) **halki side** ka agla level / TP utna hi paas → net inventory jaldi ghate (A1 unwind jaisa asar, bina loss kaate); (c) Guéant had: |q| ≥ Q → bhaari side naye level band (A3 freeze ka ganit-wala roop; Q = B24 MAE ke P95 se). κ (γ jaisa) 3 maan (chhota / beech / bada) — γ = 1 jaisa bada skew profit kha jaata hai.
- Signal AI me: khule manual trade ka net lot dikhao → "⚖ net long 0.30 — naya BUY LIMIT X$ door rakho, SELL / TP paas"; volatility do guna = skew chaar guna (σ²) chetavni.
- Dhyan: model me price **bina trend** (Brownian, drift 0) aur order aane ka chance exponential — gold me trend hai (GK ka asli khatra), to skew trend me DD poora nahi rokega, sirf inventory ka jhoola kam karega. Paper ke number simulation ke hain, gold ke nahi. B22a jaisa "net kam" ho sakta hai — κ chhota se shuru.
- Test: Lab — v1.13 vs B46 (κ 3 maan, Q = MAE P95 / P99): max DD, net, sabse gehra level, Ulcer / Martin, 60 / 40 walk-forward; B22a se bhi tulna.
- Score: ⭐⭐ (peer-reviewed + simulation me DD / std ~aadha, gold par test nahi) · Status: test baaki

**B47 · Ghante-ghante ka volatility "mausam" (intraday seasonality) — gold ki chaal har ghante alag; gap / filter ko us ghante ke hisaab se naapo**
- Kahan se: Cai, Cheung & Wong, "What moves the gold market?", J. Futures Markets 21(3) 257–278 (2001); Batten & Lucey, "Volatility in the Gold Futures Market" (IIIS DP 225, TCD 2007); Smales, O'Grady & Yang (Curtin, VAR-GARCH, COMEX 30-sec data 2006–2012). Details: RESEARCH-NOTES §45.
- Kya: gold futures me din ke andar volatility ka **pakka roz ka pattern** hota hai (Cai: ye pattern volatility par bahut asar daalta hai; ise hata ke hi lambi yaad wala volatility dikhta hai). Batten-Lucey (1999–2005, 10-min): pit khulne par Garman-Klass volatility band hone se ~2.1× (humara hisaab), tick ginti ~135 → ~81. Cai: 23 US news me employment, GDP, CPI, personal income sabse bade. Smales: 8:30 ET news par halchal ~3 min me normal, ~10 min pehle chhota uchhaal; achhi US khabar = gold neeche.
- GOLD KILLER me: abhi gap $0.80 har ghante ek jaisa — Asia ke shaant ghante me $0.80 = kai σ, NY khulne par = 1 σ se kam. Lab me apne M1 data se **har 15-min slot ka median |range| (diurnal factor f_h)** banao → (a) gap_h = gap × clamp(f_h, 0.7, 1.5) — tez ghante me basket utni jaldi gehri na ho; (b) B2 ATR / B23 YZ / B18 ADR / B13 CHOP jaise filter pehle f_h se **deseasonalize** karo (warna Asia me hamesha "shaant" aur NY me hamesha "tez" padhte hain → galat gate); (c) B30 news khidki chhoti: −10 / +5 min (Smales: 3 min me normal) — lambi khidki se START ke mauke bekaar na jaayein.
- Signal AI me: "🕐 Is ghante gold ki aam chaal ~$X (din ka 1.4×)" → SL / LIMIT doori us ghante ke hisaab se; Asia me tight LIMIT NY khulte hi aasaani se lag jaata hai — chetavni.
- Dhyan: papers futures + purane (1999–2012) + pit ke ghante; aaj 24-ghante spot CFD (Exness) par pattern alag ho sakta hai → apna naap pehle. Seasonality trend nahi batati — ye GK ka asli khatra (ek-taraf trend) seedha nahi rokti, sirf gap ko "ghante ki chaal" ke barabar rakhti hai.
- Test: Lab — (1) M1 se 96 slot (15 min, London / NY time) ka f_h table + hafte-dar-hafte kitna sthir (rank corr); (2) v1.13 vs gap_h (a): max DD, net, sabse gehra level, 60 / 40 walk-forward (f_h sirf pehle 60% se).
- Score: ⭐⭐ (3 study gold futures par pattern dikhati hain; GK par asar test nahi) · Status: test baaki — sirf timestamp + range, aasaan

**B48 · "Toota W / M" (busted pattern, Bulkowski) — pakka hua W neeche se toot jaaye = asli ek-taraf chaal ki ghanti**
- Kahan se: Thomas Bulkowski, thepatternsite.com "Busted Double Bottoms" + "Busted Patterns" (Encyclopedia of Chart Patterns, 3rd ed.). Details: RESEARCH-NOTES §46. Sirf High / Low structure — Ankush ki C2 maang (RSI / ADX se alag), B5 (W / M) ka agla hissa.
- Kya: W (double bottom) neckline ke upar close se pakka → price ≤10% upar ja kar palte aur **W ke sabse neeche low ke neeche close** = "busted". Bulkowski (stocks, bull market, single bust): busted pattern 3 / 4 double-bottom type aur teeno triangle me normal breakout se **zyada** chalte hain (jaise symmetrical triangle 34% vs busted 52%, descending 38% vs 54%); busted double bottom ke baad girawat average sirf ~15% (~200 trade) — isliye wo ise short ke liye kamzor maante hain. Double / triple bust (baar-baar palat) bhi hote hain.
- GOLD KILLER me: B5 / B39 W / M detector (M15) ke saath — (a) **basket ke khilaaf bust** (BUY basket khuli, M15 W pakka hua tha aur ab W-low ke neeche close) → BUY side naye level 2 ghante freeze + us side START mana (jisne "W = bottom" maana tha wo galat, trapped buyers ka stop chalega); M ka bust upar → SELL side. (b) Bust ke baad price wapas W ke andar aaye (double bust) → freeze hatao. Ye B38 jaisa "khaas level" nahi, balki **fail hua pattern** — bazaar ki apni galti.
- Signal AI me: Analysis par "⚠ W toot gaya (busted) — BUY LIMIT mat lo"; W / M wale signal ke saath "bust line = $X" (us ke neeche close = signal radd).
- Dhyan: data stocks ka (din ke chart, % chaal), gold M15 nahi; bust ki ginti / kitne % aage jaate — page par nahi mila; triangle wale number type ke hisaab se alag. B38 se seekh: **pehle cross study + placebo** (bust ke baad 1–2 ghante ki chaal vs random W-low ke neeche close), tabhi freeze test.
- Test: Lab — M15 W / M detector (B39 kernel ya simple 2-pivot ±0.3 ATR) Exness + Dukascopy 6 saal; bust ke baad 60 / 120 min chaal (ATR) vs placebo; phir freeze ON vs v1.13: net, DD, sabse gehra level, WF + `--dk`.
- Score: ⭐ (stocks par busted pattern ka farak, gold par kuch nahi) · Status: test baaki — sirf OHLC

**B49 · Tez trend-following "beema" (fast time-series momentum hedge) — GK ka ulta bhai jo ek-taraf saal me kamaaye**
- Kahan se: Harvey, Hoyle, Rattray, Sargaison, Taylor, Van Hemert, "The Best of Strategies for the Worst of Times: Can Portfolios Be Crisis Proofed?", J. Portfolio Management 2019 (Man Group + Duke; 1985–2018). Details: RESEARCH-NOTES §47.
- Kya: bade girawat ke daur me futures time-series momentum (TSMOM) ke **1 aur 3 mahine** wale signal 100% baar plus (8 drawdown + 3 recession), 12 mahine wala kam (recession 67%); 3-mahine signal ka kharcha ~0.6–0.8% / saal. Matlab: lambi chaal me **tez** trend-follow ek "beema" hai jo khud zyada nahi khaata.
- GOLD KILLER me (naya — basket nahi kaatna, saath me alag leg): GK = range me kamaane wala, ek-taraf saal me haarne wala (Lab v0.9.20: 2023–25 gold +13% / +27% / +65% saal me GK minus). Ek chhota alag **trend leg** (jaise D1 / H4 par 20-din breakout ya 1–3 mahine momentum ki disha me 0.01–0.03 lot, ATR trailing) — trend saal me plus, range saal me thoda minus. Dono ka saath: "GK + beema" ka saal-dar-saal net / DD. B20 (mom250 se ulti side chhoti) se farak: yahan GK ko nahi chhedna, alag leg.
- Signal AI me: Analysis par "📈 1M / 3M trend: upar / neeche" — 1M aur 3M dono ek disha me ho to ulti disha ka LIMIT chhota lot.
- Dhyan: study equity girawat + bahut se futures ki portfolio ki hai, gold grid ki nahi; summary hi padha (part-1 page nahi khula — put / bond ke number nahi). Trend leg range saal me chhota minus deta hai (beema ka premium). Gold me 2026 jaisa ulta-pulta saal dono ko maar sakta hai.
- Test: Lab — Dukascopy 2021–2026 par (1) 1M / 3M TSMOM gold (D1 close, vol-target) ka saal-dar-saal P/L vs GK v1.13 saal-dar-saal (correlation ulti hai?); (2) GK + trend leg (lot 3 maan, pehle se tay) ka 6-saal net / max DD vs GK akela. Exness 101 din par bhi (WF 60/40).
- Score: ⭐⭐ (35 saal futures data par drawdown me hedge saabit; gold grid ke saath test nahi) · Status: test baaki — D1 data se aasaan

**B50 · "Jump ke baad jump" — Lee-Mykland real-time jump flag (M15) + jump clustering → basket ke khilaaf jhatke ke baad 3 ghante us side freeze**
- Kahan se: Lee & Mykland, "Jumps in Financial Markets", Review of Financial Studies 2008 (jump test); Chen, Clements & Urquhart, J. Financial Econometrics 2023 (marked Hawkes — jump clustering); Christensen, Oomen & Podolskij "Fact or friction" (jump ya volatility burst). Details: RESEARCH-NOTES §48.
- Kya: har bar ka return ÷ pichhle K bar ki **bipower volatility** (|r_j|·|r_j−1| ka ausat — jhatke se kam bigadta) = L. Bina jump L lagbhag normal; |L| ek tay had (Gumbel / extreme-value se, 1% par β* = 4.6) paar = "jump". Paper ka K: 15-min = 156, 5-min = 270, 1-ghanta = 78. Simulation me 15-min par 1σ jump 99.6% pakda, galat ghanti ~0. Chen-Clements-Urquhart: jump **khud aur jump laate hain** (self-exciting), clustering ausatan **2.5–6 ghante** chalti. Christensen et al.: 5 / 15-min par "jump" ka bada hissa asal me **volatility burst** hai (tick par jump sirf ~1% variation, 5–15 min par 7–12%) — par GK ke liye burst bhi utna hi khatarnaak, to farak nahi padta.
- GOLD KILLER me: M15 (K ≈ 150, B47 se ghante ka asar pehle hatao) par L naapo. (a) **Basket ke khilaaf jump** (BUY basket khuli, L < −had) → BUY side naye level 3 ghante freeze (clustering 2.5–6 h ka neeche wala hissa), START mana 3 ghante; (b) basket ki side me jump → kuch nahi (TP jaldi aa sakta). (c) Agle 3 ghante me doosra jump → freeze 6 ghante. B30 (calendar news khidki) se farak: ye **bina calendar** — achanak khabar / Fed bayan / geopolitical jhatka bhi pakdega. B28 (bada FVG) se farak: yahan volatility se normalize aur ganit wali had, andaze ka "bada" nahi.
- Signal AI me: Analysis par "⚡ abhi jump (L = −5.1) — agle ~3 ghante jhatke ka khatra: LIMIT mat lo / SL door"; Scan me jump wale pair neeche.
- Dhyan: clustering ke number stocks / index ke (gold ke nahi); 24/5 gold me khulne ka samay (Asia open, London, NY 8:30 news) volatility ko U-shape deta hai — deseasonalize na kiya to har din usi samay galat ghanti. Threshold ke liye n (kitne bar test) chunna hoga. B38 / B48 ka sabak: **pehle cross study + placebo**.
- Test: Lab — Exness 101 din + Dukascopy 6 saal M15 par (1) jump flag ke baad agle 3 / 6 ghante ka range (ATR me) vs placebo bar (same ghanta, bina jump) — clustering hai ya nahi; (2) hai to freeze ON vs v1.13: net, DD, sabse gehra level, WF + `--dk`.
- Score: ⭐⭐ (RFS ka test + JFEC me clustering saabit; gold par nahi naapa) · Status: test baaki — sirf M1 / M15 close

**B51 · PBO (Probability of Backtest Overfitting, CSCV) — Lab ka imaandari naap: jo variant "best" chuna, wo naye data par median se neeche kitni baar?**
- Kahan se: Bailey, Borwein, López de Prado, Zhu, "The Probability of Backtest Overfitting", J. Computational Finance 20(4) (SSRN 2326253). Details: RESEARCH-NOTES §49.
- Kya: N variant (jaise ek idea ki 8–16 setting) ka din-wise P/L matrix (T din × N) → S = 16 tukde (samay ke hisaab se) → har 8-8 ka jod (C(16,8) = 12,870) — aadha "in-sample", aadha "test". Har jod me IS-best variant ka test me rank → logit λ. **PBO = kitne % jod me IS-best test me median se neeche.** Saath me: performance degradation (IS vs OOS ki dhalaan), test me loss ka chance. Paper ka udaharan: overfit strategy — IS Sharpe 1–3, phir bhi test me ~78% Sharpe minus, PBO 74%. Aam had: PBO > 0.05 = shak.
- GOLD KILLER me: koi naya EA feature nahi — **Lab ka scorecard**. Ab tak har idea ki setting 101-din Exness par chuni ja rahi thi, aur 6-saal check (Lab v0.9.20) me v1.13 khud 4 / 6 saal minus nikla → "best setting" chunne ka khatra saaf. `shield.mjs` me `--pbo`: Dukascopy 6 saal (≈1,500 din) par har idea ke saare variant + baseline ka din-wise P/L → PBO, P(OOS loss), degradation. ⭐⭐⭐ / ⭐⭐⭐⭐ dene se pehle PBO bhi report me.
- Signal AI me: paper record par jo bhi threshold / filter aazmaaya (score had, AI sahmat, Smart Order …) — sab ko columns bana ke PBO; "best filter" ka PBO 0.5 ke paas = kismat, final mat karo.
- Dhyan: CSCV cost / spread / look-ahead galti nahi pakadta; din ke P/L me GK ki khuli basket ka floating bhi gino (warna DD chhupega); bahut milte-julte variant par PBO bina wajah uncha aa sakta; "PBO kam karne" ko hi lakshya mat banao. Kitne variant aazmaaye — sab gino, chhupao nahi.
- Test: Lab — pehle maujooda variant (B22a / b, B37 3 / 4 / 5%, B38, baseline) par `--pbo --dk` chala ke dekho; phir README "BANA SAKTE HAIN" shart me "PBO ≤ X" jodna ho to Ankush decide kare.
- Score: process (Lab ka naap, trading idea nahi) · Status: baaki — din-wise P/L matrix se aasaan

**B52 · "52-hafte High ke paas" (George-Hwang nearness, PTH = close ÷ 52-hafte ka sabse uncha) — gold high ke paas ho to SELL basket gehri mat hone do (high / low structure, RSI / ADX se alag)**
- Kahan se: George & Hwang (JF 2004) ka 52-week-high momentum; commodity futures me Zhang & Urquhart (Review of Behavioural Finance 2020, 29 GSCI futures 1979–2017), Bianchi, Drew & Fan (J. Banking & Finance 2016), Laubsch, Smales & Vo (J. Behavioral Finance 2025); gold ka SentimenTrader note (2024). Details: RESEARCH-NOTES §50.
- Kya: **PTH = aaj ka close ÷ pichhle 252 din (ya 52 hafte) ka sabse uncha high** (0–1). 1 ke paas = high ke bilkul paas. Saath me **PTL = close ÷ 52-hafte low**. Zhang-Urquhart: 29 commodity me 52-hafte-high momentum (GH) aur aam momentum dono significant, aur palat (reversal) sirf lambe samay (30+ mahine) par — chhote samay me nahi. Bianchi et al.: 52-hafte high wala niyam cost ke baad bhi profit, aur aam momentum se **behtar** batata hai. Wajah (behavioral): log purane high ko "anchor" maan ke high ke paas kam khareedte (Laubsch et al.: COT me high par trading dheemi) → khabar dheere-dheere price me aati → high ke paas trend chalta rehta. Gold: SentimenTrader (Oct 2024) — 252 din me 37 baar naya 52-hafte high wale daur ke baad aam taur par aur tezi (1-mahine ke top tak median +4.3%, 3-mahine ke top tak +18.5%), sirf Feb 2003 jaisa kabhi-kabhi top.
- GOLD KILLER me (ulta istemaal — grid ka khatra): 6-saal check me v1.13 ne 2023–25 (gold baar-baar naya high) me haara. Niyam: **PTH ≥ 0.97** (aur pichhle 252 din me ≥ N naye high) → SELL side: START mana + L5+ freeze (BUY side normal); **PTL ≤ 1.03** → BUY side ke liye ulta. B20 (mom250) se farak: mom250 = saal bhar ki doori; PTH = **high se doori** — saal bhar flat par naya high toda (breakout) to PTH pakad lega, mom250 nahi. D1 data se, ek line ka hisaab.
- Signal AI me: Analysis par "📈 gold 52-hafte high se 1.2% neeche (PTH 0.988) — SELL LIMIT par chetavni, BUY LIMIT theek"; Scan me PTH ≥ 0.97 wale pair par ulta-trend LIMIT neeche.
- Dhyan: saboot **mahine-mahine** ke data ka (monthly rebalance) — intraday grid par asar alag ho sakta; 52-hafte LOW wali baat kamzor (Laubsch: low par trading tez, palat zyada); SentimenTrader promo-wala page, cases ki ginti nahi. Agar gold saalon flat rahe to PTH filter kabhi-kabhi hi chalega (accha — tab GK normal).
- Test: Lab — Dukascopy 6 saal: (1) har GK SELL / BUY basket ke START par PTH / PTL likho → PTH ≥ 0.97 par SELL basket ka sabse gehra level / loss vs baaki (placebo: random 0.97 jaisa hissa din); (2) farak ho to freeze ON vs v1.13: net, DD, sabse gehra level, har saal alag (2023–25 khaas), WF + Exness 101 din.
- Score: ⭐⭐ (commodity papers + gold ka chhota note; humare gold intraday par nahi naapa) · Status: test baaki — sirf D1 High / Close

**B53 · "Soft martingale" — lot ki seedhi 1.3× guna (geometric) ki jagah seedhi-line (linear) badhe: L16 par 51× nahi, ~8× (ML grid paper, Algorithms 2026)**
- Kahan se: Cheevirot, Smanchat, Nuchitprasitchai, "ML-Augmented High-Frequency Grid Trading … Soft Martingale Execution, and Drawdown Dichotomy Quantification", Algorithms 19(6) 442, 1 Jun 2026. Details: RESEARCH-NOTES §51.
- Kya: paper me grid ke 10 level ka lot = 1 se 5 tak seedhi line (`linspace(1, 5, 10)`), 2× doubling nahi; side (BUY ya SELL grid) har H1 bar CatBoost chunta. EURUSD H1, out-of-sample 20 Nov 2024 – 19 Nov 2025, 1 pip cost: 444 trade, jeet 65.8%, PF 2.85 — **par balance DD 13.98% aur equity DD 79.97%** (lekhak khud: ML se tabahi wala DD khatam nahi hota, equity kill-switch chahiye). Matlab paper ka asli kaam ka hissa: (1) narm seedhi, (2) **"DD dichotomy" naap = equity DD ÷ balance DD (yahan 5.7)** — grid ka chhupa khatra.
- GOLD KILLER me: abhi 1.3× seedhi (barabar gap maan kar, 0.01 base): L8 = 6.3×, L10 = 10.6×, L16 = 51.2×; kul lot L10 tak 42.6×, L16 tak 218.5×. Linear (har level +0.44, L10 = 5×): L8 = 4.1×, L10 = 5.0×, L16 = 7.7×; kul L10 tak 30.0×, L16 tak **69.3× (~⅓)**. Keemat: breakeven door — sabse gehre level se wapas chaahiye L10 par 2.55 → 3.28 gap, L16 par 3.09 → 5.32 gap (isliye basket der se band, chhota TP). Variant: (a) poori seedhi linear; (b) L1–L6 1.3×, L7+ linear (shuruaat tez, poonch narm); (c) linear + B46 / B22 jaisa gap chauda. B22a (L11+ lot ½) ne net −6.9% kiya tha — B53 poori seedhi ka **aakar** badalta hai, sirf poonch nahi.
- Signal AI me: manual "average down" LIMIT ki seedhi me sujhav: har naya LIMIT lot **+ barabar** (1, 1.4, 1.9 …), guna nahi; Analysis me "is seedhi ka kul lot L5 tak = X, breakeven $Y" dikhao.
- Dhyan: paper EURUSD ka, ek saal, gold nahi; uska 442% saalana return / Sharpe ko saboot mat maano (ek pair, ek saal, 1:500 leverage). Linear me TP door hone se basket zyada der khuli → raat ka swap + news ka khatra (B30 / B50 saath).
- Test: Lab — `shield.mjs` me lot-seedhi option: v1.13 vs (a) / (b) / (c): net, max DD, **equity DD ÷ balance DD**, sabse gehra level, basket ki umar, Exness 101 din + Dukascopy 6 saal (har saal), WF. Saath me B51 PBO (variant chunne ka overfit).
- Score: ⭐⭐ (paper me narm seedhi + DD naap; gold par nahi) · Status: **Tested (Lab v0.9.21, 9 Dec 17:13): FAIL (⭐⭐⭐ nahi)** — Exness 101 din: (a) linear net $5,659 → $5,720, DD $3,772 → $3,516, WF dono hisse pass; par Dukascopy 6 saal: kul −$30,876 → −$34,439 ($0.26 spread: −$8,448 → −$19,530), 3 saal behtar / 3 bura (2023, 2025, 2026 bura). (b) L7+ linear = baseline same (GK L8 se aage jaata hi nahi). (c) linear + gap 6 saal −$36,071. Seekh: sabse bura loss deep bounce (0.20 × 2) + $4k hard se — seedhi ka aakar nahi. DD dichotomy GK me ~200× (balance DD $19 vs equity DD $3,772). Report: Lab `research/gold-killer/SHIELD.md` Test 4.

**B54 · Realized skewness / kurtosis (5-min return se) — "chaal ek taraf jhatko me aa rahi hai ya barabar?" (Amaya-Christoffersen-Jacobs-Vasquez JFE 2015)**
- Kahan se: Amaya, Christoffersen, Jacobs, Vasquez, "Does realized skewness predict the cross-section of equity returns?", J. Financial Economics 118(1) 2015; Finta & Ornelas (SMU / Banco Central do Brasil) commodity futures 2008–16. Details: RESEARCH-NOTES §52.
- Kya: har din ke 5-min return se RSK = √N·Σr³ ÷ RV^1.5 aur RKU = N·Σr⁴ ÷ RV² (RV = Σr²). US stocks 1993–2008: kam RSK wale minus zyada RSK wale agle hafte +19 bps (t 3.70), kurtosis kamzor, volatility kuch nahi batati. **Gold par saboot kamzor:** Finta-Ornelas me gold ka realized skewness → agla mahina t = 1.68 (1% par significant nahi), implied skew t ≈ 1.9–2.2.
- GOLD KILLER me (disha nahi, khatra naap): RSK(pichhle 1 din, M5) bahut ulta (jaise abs(RSK) > P90 6-saal ka) → chaal chhote barabar ghumaav nahi, ek-taraf jhatke hain → START mana; khuli basket ke khilaaf skew (BUY basket + RSK bahut minus) → us side L5+ freeze. RKU > P90 = "moti poonch" din → gap × 1.5. B50 (ek jump pakadna) se alag: ye poore din ka aakar hai, jump na bhi ho to.
- Signal AI me: Analysis me "📐 aaj ki chaal ka aakar: skew −1.8 (neeche jhatke)" — neeche jhatke wale din BUY LIMIT par chetavni; RKU zyada par SL door / lot chhota.
- Dhyan: equity ka cross-section result (kaunsa stock), gold ek hi instrument — time-series me sign ulta bhi ho sakta hai. Pehle sirf naap, filter baad me.
- Test: Lab — Dukascopy 6 saal: din ka RSK / RKU quintile vs agle din GK ki sabse gehri basket level + hard ginti (BUY / SELL alag); shuffle (din ki tareekh ulat-pulat) control. Phir hi `shield.mjs` me gate.
- Score: ⭐ (gold par t 1.68 — kamzor) · Status: test baaki — sirf M5 return, aasaan

**B55 · Swing High / Low par "palat ya paar" — base rate pehle naapo (Sokolovsky-Arnaboldi 2020/21: 30+ feature ka ML bhi base rate se sirf 0.01 aage)**
- Kahan se: Sokolovsky & Arnaboldi, "Machine learning classification of price extrema based on market microstructure and price action features: a case study of S&P500 E-mini futures" (arXiv 2009.09993). Details: RESEARCH-NOTES §53.
- Kya: tick data me peak-detection se local High / Low (swing) nikale, phir label: wahan se palat (rebound) ya paar (crossing). ES futures 11 contract 2017–19. CatBoost + 24 price-level + 10 order-flow feature: precision 0.19 vs "hamesha palat bolo" baseline 0.18 (7 tick), 0.17 vs 0.16 (15 tick); koi effect size significant nahi. Matlab: swing point par palat ka andaaza lagana bahut mushkil — **base rate hi asli number hai.**
- GOLD KILLER me: (1) Lab naap — gold M15 swing High / Low (fractal 2-2 ya ZigZag 1 ATR) par price aaye to kitni baar 1 ATR palat vs 1 ATR paar (BUY / SELL, session wise); (2) deep bounce (L8, 0.20 lot) **sirf jab basket ka L8 kisi pakke swing Low / High ke 0.3 ATR andar ho** aur us swing type ka palat-rate base se upar ho — warna deep bounce mat lagao (Test 4 me sabse bura loss deep bounce + hard se aaya). B4 / B5 / B41 ke liye bhi yahi base-rate table.
- Signal AI me: "🎯 swing Low $X — gold ka is tarah ke swing par palat 1 ATR: Y% (base)" — LIMIT tabhi jab Y base se saaf upar; "structure level par LIMIT" ka bharosa number se.
- Dhyan: paper ES futures + tick, gold nahi; paper ka trading result sirf chart me, koi shuffle / placebo nahi. Humare test me shuffle zaroori.
- Test: Lab — Exness 101 din + Dukascopy 6 saal: swing table (palat % / paar %, placebo = random bar par same doori); phir `shield.mjs` me "deep bounce sirf swing par" vs v1.13 vs deep OFF.
- Score: ⭐ (structure ka imaandar base-rate naap; gold par nahi) · Status: test baaki — agla 17:13 ka sujhaav (deep bounce khatre se juda)

**B56 · Conditional Parameter Optimization (CPO, Ernest Chan / PredictNow 2021) — setting fix nahi: har din "aaj ke mausam" ke hisaab se ML setting chune (gold GLD par hi aazmaaya)**
- Kahan se: Ernest Chan, "Conditional Parameter Optimization: Adapting Parameters to Changing Market Regimes" (blog, 1 Apr 2021; PredictNow.ai). Details: RESEARCH-NOTES §54.
- Kya: aam optimization (fix / badhta / rolling walk-forward) ek hi setting deta hai jo regime badalne par der se badalti hai. CPO me ML model (random forest + boosting) ko input: bazaar ke features + strategy ki setting; output: us setting ka agle din ka return. Har din saari setting combinations model me daalo → jiska andaaza sabse achha, wahi aaj chalao. Retrain tabhi jab naya data purane ka 10% se zyada. **Test GLD (gold ETF) Bollinger mean-reversion par:** saalana return 17.29% → 19.77%, Sharpe 1.947 → 2.325, Calmar 0.984 → 1.454. Max DD, tareekh, cost, trade ginti post me nahi; vendor (apni company ka) post.
- GOLD KILLER me: GK ki ek fix setting 2023–25 trend saal me haarti hai (6-saal test). CPO = har din subah setting chuno: gap × {0.8, 1.0, 1.3}, deep bounce {ON, OFF}, START {ON, sirf ek side, OFF}. Features pehle se idea bank me: ER (B9), CHOP (B13), ATR / ADR (B18), mom250 (B20), PTH (B52), RSK (B54), kal ka range. Target = Lab sim me us setting ka agle din ka GK P/L (aur us din ka sabse gehra level). B52 / B20 jaise "ek gate" ki jagah ek model jo sab milake setting chune.
- Signal AI me: paper record se — har din LIMIT ki doori / SL multiple features se chuno (record bada hone par; abhi chhota).
- Dhyan: 6 saal = ~1,500 din, setting × features bahut → overfit ka bada khatra. Isliye B51 PBO zaroori, aur ek-ek feature wale gate (B52, B20) se pehle tulna. Chan ka test ek hi instrument, ek table; DD nahi diya.
- Test: Lab — Dukascopy 6 saal: har din × har setting GK sim chalao (din-wise P/L table), random forest (ya simple decision tree pehle) train 2021–23, test 2024–26; tulna: v1.13 fix vs "best fix setting" vs CPO — net, max DD, hard ginti, WF; PBO. Pehle 3–4 setting hi.
- Score: ⭐ (gold par hi aazmaaya par vendor ka 1 table, DD / OOS details nahi) · Status: test baaki — din-wise setting table pehle (B51 PBO ke saath ek hi kaam)

**B57 · ε-drawdown "run" (Johansen-Sornette, Filimonov-Sornette 2014) — chhote ulte jhatke ko shor maan kar poori ek-taraf chaal ko σ me naapo; sabse badi chaalein "dragon-king" (kayi return ka jhund, ek bada return nahi)**
- Kahan se: Filimonov & Sornette, "Power law scaling and 'Dragon-Kings' in distributions of intraday financial drawdowns" (arXiv 1407.5037). Details: RESEARCH-NOTES §55.
- Kya: run (drawdown / drawup) tab tak chalta hai jab tak ulti chaal running extreme se ε = ε₀·σ se kam rahe (σ = pichhle din ke 30-sec return ka RMS, ε₀ = 1; nateeja ε₀ ke 2× farak tak same). 20 index futures 2005–11: normalized run ki poonch power law, α ≈ 4–5 (drawdown aggregate ~4.64), return ki poonch (~3.5–4.5) se patli — **par sabse bade run "dragon-king"**: power law se bhi bahar, ek jhatke se nahi balki lagatar ek-taraf return ke jhund se bante (flash crash 6 May 2010 ES / DJ / NQ me pakda gaya).
- GOLD KILLER me: GK ki basket ka dushman ek jump nahi, ek lamba ek-taraf "run" hai (18 Nov L16). (1) Lab naap: gold ka ε-run table (M1, ε = kal ka σ): run size σ me, P90 / P95 / P99, α; GK ke hard / deep din kis run size par aaye. (2) Live gauge: basket ke khilaaf chal raha run (σ me) > P95 → us side naye level / deep bounce band; START sirf jab chalta run P80 se chhota. (3) Max level / deep bounce ki jagah run ke percentile se (L8 kitne σ = kitna % run is had tak pahunchte). Power law se: run x par pahunch gaya to 2x tak jaane ka chance ~2^(−α) ≈ 4–6% — par dragon-king isse zyada aate, isliye niyam percentile (data) se, formula se nahi.
- B21 (DC: fix δ%, event) aur B29 (EVT: ek return ki poonch) se alag: yahan had kal ki volatility se badalti hai aur naap poori chaal ka hai — return-EVT lambi ek-taraf chaal ko kam aankta hai. B50 (ek jump) ka ulta: jump ke bina dheemi lambi chaal bhi pakdi jaati.
- Signal AI me: "📉 abhi ka run: neeche 9σ (P93) — BUY LIMIT par chetavni"; run chhota (< P50) ho to LIMIT theek.
- Dhyan: paper index futures (gold nahi), 30-sec data; run ka ant pehle se pata nahi chalta (non-causal) — live me sirf "ab tak ka run" naapo. Dragon-king ginti wala hissa poora nahi padha.
- Test: Lab — Dukascopy 6 saal + Exness 101 din: ε-run table (ε₀ = 0.5 / 1 / 2); phir `shield.mjs` me "run > P95 to us side freeze" vs v1.13, placebo = same lambai ka random-samay freeze; 6 saal + WF.
- Score: ⭐ (mazboot paper, par gold par nahi) · Status: test baaki — sirf M1 close, aasaan; deep bounce khatre se juda

## C. Ankush ke apne ideas (baaki)
- C1 · GOLD KILLER "Strategy 2" — ~$1,000 DD ke baad recovery mode (25 Nov, final nahi).
- C2 · RSI / ADX se alag naye indicators (2 Dec): high-low pattern, M / W → B4, B5.
- C3 · Trend Score (B11) SAMUSIGNAL AI me bhi (2 Dec): manual LIMIT trade (PERSONAL FX) ke liye. App me pehle se: decide.html ka 🏔 Structure + 🧭 Alignment agent (Gemini), deciderules `structure()` / `alignment()` / `effRatio`. Naya: bina AI ka pakka 0–100 score har Analysis / Scan par; pehle sirf dikhana + paper record me 'trend ke saath / ulta' likhna; 100 trade ke baad tulna. Ek hi niyam JS (app) + MQL5 (GOLD KILLER) dono me.
