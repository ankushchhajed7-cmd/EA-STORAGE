# RESEARCH NOTES — researchers / developers se seekh

## 1. Aaron Taranto — Bi-directional grid ka ganit (PhD, USQ 2022)
Source: Taranto, A., *Bi-Directional Grid Constrained Stochastic Processes and Their Applications in Mathematical Finance*, University of Southern Queensland, 2022 — https://research.usq.edu.au/item/q7q62 · MQL5 article: https://www.mql5.com/en/articles/21833
- Bi-directional grid ka loss n(n+1)/2 ki tarah badhta hai, martingale ke 2^n jaisa nahi — dheere badhta hai, isliye beech me roka ja sakta hai.
- Ek cycle hamesha chalta rahe to jeetne ka chance ant me zero.
- Volatility (σ) aur drift (μ) sabse zyada asar karte hain; gap aur lot kam. Range + volatile = achha; kam volatility wala ek-taraf trend = sabse bura.
- Profit par basket band karke **restart** karna variance ko reset karta hai. Example EA: cycle 3% target, 72 ghante max umar.
- Kill switch: cycle-shuru equity se DD % har tick; threshold bahut sensitive (25.0% vs 25.1% se ek backtest ka nateeja palat gaya).
- Gap = ATR(D1) × 0.12 (daily range ka 10–15%), cycle shuru par ek baar.
- σ/μ gate: H4 ATR = σ, MA ke bar-to-bar badlaav ka average = μ; ratio < 5 → naya cycle ruke.
- **GOLD KILLER ke liye:** START window + max TP = finite cycle (pehle se) ✔. Jodna: cycle umar, equity kill %, σ/μ gate.

## 2. Thomas Bulkowski — chart pattern ke aankde
Source: https://thepatternsite.com (Encyclopedia of Chart Patterns)
- Double bottom tabhi pakka jab price beech wale peak (neckline) ke upar close kare.
- Adam (patla, nukila) aur Eve (chauda, gol) bottom — 4 tarah ke double bottom.
- Adam & Eve double bottom (bull market): break-even failure 12%, price target 69% — lekin **stocks, daily chart**. Gold M5 par apna test zaroori.

## 3. Marcos López de Prado — triple barrier + meta-labeling
Source: *Advances in Financial Machine Learning* (Wiley, 2018), ch. 3.
- Triple barrier: har trade ke 3 raste — TP, SL, ya samay khatam. Jo pehle aaye wahi nateeja.
- Meta-labeling: disha ek model, "lo ya na lo / kitna" doosra model. False signal kam karta hai.
- Ye method khud edge nahi banata — sirf trade ko sahi tarah naapta hai.

## 4. Kevin Davey / Robert Pardo — robust banane ka tareeka
Source: Kevin Davey, *Building Winning Algorithmic Trading Systems* (Wiley 2014); walk-forward analysis — Robert E. Pardo (1992).
- Pehle lakshya tay (jaise return ÷ drawdown).
- Walk-forward: ek hisse par setting chuno, agle hisse par jaancho, aage badhte jao. Pichhle data par setting dobara mat chhedo.
- Monte Carlo, phir live "incubation" (demo) — tab asli paisa.

## 5. Gold EA developers (MQL5, 2025–26) — common baatein
Sources: https://www.mql5.com/en/blogs/post/781474 · https://www.mql5.com/en/blogs/post/766905 · https://www.mql5.com/en/blogs/post/766132
- Entry signal aur "kya abhi trade karne ka mahaul hai" (session, spread, volatility, news) alag layer rakho.
- Volatility ratio (chhota ATR ÷ lamba ATR) 1.5x se upar → risk aadha.
- Gold grid jo FOMC me bacha: gap ATR se badhta, aage ke level aur door, step aur kul lot ki hard limit.
- Forum ki aam raay: martingale / grid ka backtest sundar dikhta hai, trend badalte hi toot-ta hai — isliye regime filter + hard limit zaroori.

## 6. Lo & MacKinlay — Variance Ratio test (1988) + 2025–26 lekh
Sources: Lo & MacKinlay (1988), "Stock Market Prices Do Not Follow Random Walks" · MQL5 article https://www.mql5.com/en/articles/24572 (K. M. Oyetunde, 4 Nov 2026) · https://firoozye.github.io/2025/07/14/mean_rev_1.html (N. Firoozye, 2025)
- VR(k) = Var(k-candle log return) ÷ (k × Var(1-candle return)). 1 = random walk, < 1 = mean reversion, > 1 = trend.
- MQL5 article: window 200 return, lag 2 / 5 / 10 / 20, n ≥ 4k chahiye; robust Z* (heteroskedasticity ke liye). EA filter: VR(k) < 1 aur Z* < −1.96. Kai lag ek saath dekho to Bonferroni ke baad had ~±2.50.
- Article me backtest nahi — sirf jaanch tool. EURUSD H1 par koi lag significant nahi.
- Chhote timeframe (M1/M5) par VR < 1 aksar bid-ask bounce hai, asli reversal nahi.
- Firoozye: sab test "sirf guide", backtest zaroori; mean reversion samay ke saath toot-ta hai, lagatar naapte raho; ADF / KPSS ki power kam.

## 7. Grossman & Zhou — drawdown control (1993) + Hsieh (2026)
Sources: https://ideas.repec.org/a/bla/mathfi/v3y1993i3p241-276.html (Mathematical Finance 3(3), 241–276) · https://arxiv.org/pdf/2609.23272 (C.-H. Hsieh, "On Control of Drawdown: Robust Invariance and Optimality", Sep 2026)
- Shart: equity ≥ α × running max equity (α 0 aur 1 ke beech — jaise 0.9 = max 10% DD).
- Best risk = cushion (equity − α × max) ke anupaat me. CPPI jaisa, par floor peak ke saath upar chalta hai.
- Hsieh: Klass & Nowicki (2005) ke mutabik discrete time me ye niyam optimal nahi rehta; unka apna discrete-time version (floor = (1 − d_max) × V_max).
- Related: Chekhlov, Uryasev, Zabarankin (2003) — CDaR (sabse bure x% drawdown ka average) se portfolio optimisation (https://www.cis.upenn.edu/~mkearns/finread/drawdown.pdf).

## 8. E. W. Dreiss — Choppiness Index
Source: https://www.tradingview.com/support/solutions/43000501980-choppiness-index-chop/
- CHOP = 100 × log10(ΣATR(1), n ÷ (MaxHigh(n) − MinLow(n))) ÷ log10(n), default n = 14, 0–100.
- 61.8 upar = choppy / sideways, 38.2 neeche = trend (Fibonacci level, pakke niyam nahi). Disha nahi batata, bhavishya nahi batata.

## 9. Ernest Chan — Hurst exponent ka term structure
Source: https://epchan.blogspot.com/2016/04/mean-reversion-momentum-and-volatility.html (7 Apr 2016)
- Var(τ) ∝ τ^(2H): har lag τ par variance → log-log line ka dhalaan ÷ 2 = H. 0.5 random, < 0.5 mean reversion, > 0.5 momentum. Example AUDCAD H = 0.43.
- 2013–16 data: SPY intraday 0.494 / daily 0.469; USO intraday 0.515 / daily 0.56 (har jagah momentum); **GLD intraday 0.505 / daily 0.469, badlaav ~16–32 din par** — wahan se momentum ki jagah mean reversion.
- Ek trading din ≈ 10 ghante jaisa fit hua (6.5 ya 24 nahi) — raat ka gap alag tarah ginna padta hai.
- Transition time half-life nahi hai; half-life ke liye Ornstein-Uhlenbeck. Comments (poore nahi padhe): transition time ko holding period ki had maanna; consolidated close se nakli mean reversion — mid-price lo.

## 10. Toby Crabel — NR4 / NR7 / inside bar
Sources: Crabel, *Day Trading with Short Term Price Patterns and Opening Range Breakout* (1990, baad me lekhak ne wapas le li) · https://www.luxalgo.com/library/concept/nr4-nr7-narrow-range-bars/
- NR4 / NR7 = pichhle 4 / 7 me sabse chhota High−Low range; inside bar = pura range pichhli candle ke andar; ID/NR4 = dono.
- Mool baat: sikudan aur phailaav baari-baari aate hain — chhoti candle ke baad aksar badi, par disha nahi batata, aur hamesha nahi.
- Aam niyam: NR candle ke High ke upar buy-stop, Low ke neeche sell-stop; ATR ki minimum had (marey hue market ko chhodo); bade timeframe ka trend side chune.
- Page par koi aankde nahi; Crabel ke purane tables "chhota par asli edge" (us zamane ke futures).

## 11. Robert Carver — volatility targeting (Systematic Trading)
Source: https://the7circles.uk/systematic-trading-4-volatility-targeting-and-position-sizing/ (M. Rawson ka saar, 2020)
- Saal ka cash target ÷ 16 = roz ka target. Lot = roz ka target ÷ (1 unit ka roz ka $ volatility).
- σ: 25 din ka lookback ya EMA-36. Roz update; 10% se kam farak ho to trade mat karo (inertia).
- Target ≈ system ka Sharpe (0.25 → 25%); half-Kelly se upar kabhi nahi; **negative-skew strategy ka target aadha**; backtest SR 2+ par bharosa nahi — ¼ se ⅓ ghatao.
- Bahut kam volatility wale instrument se bacho (bahut zyada unit lene padte hain).

## 12. Yuki Nakayama — gold ka din, sessions aur ADR
Sources: https://www.mql5.com/en/blogs/post/772224 (4 Jul 2026) · https://www.mql5.com/en/blogs/post/777564 (13 Oct 2026)
- ADR(20) = 20 din ke High−Low ka average; 2026 me XAUUSD ka ~110–150 point bataya. Aaj ka range ÷ ADR20 = ADR%.
- Zone: NY se pehle < ~40% = jagah baaki; ~90–130% = din lagbhag kharch; > ~130% = naye news chahiye. Bade news din par 200% tak. 100% na chhat hai na reversal signal.
- Session (server time, GMT+2/+3): Tokyo ~01/02–09/11, London ~09/10–18 (tez hissa ~09–12), NY 15/15:30 se; US data 15:30 / 17:00; ~20:00 ke baad din lagbhag khatam. Tokyo ke breakout patle.
- Koi backtest / frequency nahi. Lekhak apna panel bechta hai.

## 13. Hidden Markov / Semi-Markov regime (MQL5 articles)
Sources: https://www.mql5.com/en/articles/24460 (A. B. Gbadebo, 28 Sep 2026) · https://www.mql5.com/en/articles/16830 (Zhuo Kai Chen, 16 Jan 2025)
- HSMM: 4 haalat (TrendUp, TrendDown, Range, HighVolChop); features = 20-candle realized vol badlaav, Kaufman ER, return skew; har haalat ki umar negative-binomial (M5 par max 60 candle); Python EM se fit, MQL5 class me chalta hai; palatne ke liye 3 candle + 0.55 bharosa.
- HSMM ka seedha trade backtest XAUUSD M5, 1 Jan – 24 Aug 2026: net −$672.75 ($10,000 se), PF 0.99, DD 32.26%, 2,336 trade — lekhak ne loss maana; ablation nahi.
- HMM (2 haalat, 50-candle volatility) MA-cross ke filter ke roop me, XAUUSD H1: train 2020–23, test 2024: PF 1.48 → 1.73, ~70% trade kam; rolling (4 saal train / 1 saal test, 2004 se) PF 1.10, win 32.56%. Lekhak: haalat aur naap aapas me jude hain, simple filter bhi ho sakta hai; overfit khatra.
- Seekh: ML regime ko **gate** banao, entry nahi; aur pehle simple filter (B9 / B13) se tulna karo.

## 14. Pavel Polikarpov — lamba momentum regime + hysteresis
Source: https://www.mql5.com/en/blogs/post/780470 (14 Nov 2026)
- mom250 = close ÷ close[250 din] − 1, din me ek baar. ON jab |mom250| ≥ 0.20, OFF jab < 0.15.
- XAUUSD H1, real ticks, 2024 – 12 Nov 2026: gate ON net $4,724.76 / PF 3.54 / DD 9.31% / 331 trade; gate OFF net $4,653.40 / PF 2.97 / DD 10.91% / 378 trade. 2020–23 (gate ON): net $503.75, PF 1.48, DD 38.21%.
- Vendor blog (EA bechta hai); "forecast nahi"; broker / spread se number badlenge.

## 15. Jo kaam ka NAHI nikla (dobara mat dhoondhna)
- ICT "Power of Three" / Judas swing — D. Karakanchev, https://www.mql5.com/en/blogs/post/778873 (31 Oct 2026): XAUUSD H1, 2008–2026, 4,844 din. London ne Asia high toda aur NY gira: 48.9%; Asia low toda aur NY chadha: 50.0%; Judas swing: 50.0%. Matlab akele pattern me **sikke jaisa 50/50** — koi edge nahi (filter test nahi kiye).
- Asia range London breakout — S. Pinjori, https://www.mql5.com/en/blogs/post/777540 (13 Oct 2026): XAUUSD Jan 2023 – Sep 2026, 1% risk: PF 1.38, DD 17.3%, 715 trade, ~49% jeet; 0.5% risk: PF 1.32, DD 11.2%. Chhota edge, DD bada — GOLD KILLER (grid) ke liye seedha kaam ka nahi; sirf ye seekh ki **London khulne ke baad tez ek-taraf chaal aam hai** (B18 ke saath).
- Structural break tests (SADF / Chow / CUSUM, López de Prado ch. 17) — MQL5 article 23158 (P. M. Njoroge, Jul 2026): sirf Python code, synthetic data, koi backtest nahi; MQL5 port agle part me. Aage dekhna.
- Turtle Soup / Turtle Soup Plus One — Raschke & Connors, *Street Smarts* (1995); https://oxfordstrat.com/?p=5614 · https://oxfordstrat.com/?p=5513 · https://technical.traders.com/tradersonline/display.asp?art=2414: 20-din ka naya low/high toot kar wapas (false breakout), purana extreme 3–4 din pehle. Oxford (42 futures, 1980–2011) ne isse **D rating** di, number sirf chart image me; Traders.com: "mechanical system nahi", jeet kam, DD bada (bina aankde). B6 (PDH/PDL sweep) me ye baat pehle se — alag idea nahi banaya.
- FVG "gap bharega" par LIMIT entry — Forex Tester 264,541-gap study (§23): jeet 24.6–30.9% vs break-even 33.3%, control level gap se zyada chhua gaya → **entry signal ke roop me edge nahi**. (Sirf bada gap = displacement wali baat B28 me li.) FXNX broker blog "FVG fill rate" (https://fxnx.com/en/blog/fair-value-gap-fill-rate-measured-across-thousands-gaps, 23 Aug 2026): promo, number aapas me mel nahi khate, method nahi — **bharose layak nahi**.
- Linda Raschke "Capturing Trend Days" (Scribd 352375982): sirf page ka dhaancha mila, PDF ka text nahi — padh nahi paaye; trend-din niyam B33 / B18 me alag source se.
- "Trading Gold Around News: Spreads, Slippage and Why Our EA Pauses" — M. Z. Asghar, https://www.mql5.com/en/blogs/post/781931 (24 Nov 2026): apne EA ka promo; spread "kuch dollar tak" (bina naap), pause kitne minute nahi, DD / profit par asar ka koi number nahi → **sirf event list kaam ki** (NFP, CPI, FOMC + press conf., retail sales, GDP). Saboot B30 me Sobti paper + MT5 API article se.
- Gold ki **realized volatility ka forecast** macro se (Gupta / Pierdzioch: uncertainty index, risk aversion, geopolitical risk; MDPI MCA 2021 quarterly 1996–2020 — h = 4 quarter par RMSFE ratio 1.0684; Econometrics 2024 GARCH-MIDAS monthly) — sab **quarter / mahine** ke, intraday grid ke kaam ka nahi. **GVZ (CBOE gold implied vol)** par khula paper nahi mila (SSRN / ResearchGate page nahi khule) — aage dekhna, abhi idea nahi. Sources: https://www.mdpi.com/2297-8747/26/3/49 · https://www.mdpi.com/2225-1146/12/4/38 · https://repository.up.ac.za/handle/2263/71428
- "Why a stuck grid basket gets more expensive every night: swap, margin and time" — P. Petruschke, https://www.mql5.com/en/blogs/post/780900 (17 Nov 2026): swap poore basket volume par, hafte me teen guna, margin phansta, samay ke saath news / weekend gap ka khatra — par **koi number nahi**, koi time-stop niyam nahi; aakhir me apne "Drawdown Minimizer" (purani loss trade ko bachaye profit se tukdon me kaatna = humara A1) ka promo. Naya idea nahi.
- Kalman filter trend / regime — MQL5 article 17273 (Zhuo Kai Chen, Feb 2025): Bollinger mean-reversion par Kalman filter vs EMA-500 filter — lekhak khud: **Kalman EMA se behtar nahi** (most pair PF 0.85–1.2). Article 24567 (S. J. H. Naqvi, Oct 2026): fast / slow Kalman cross, bina SL; 4 me se 2 symbol loss, number poore verify nahi hue. B9 / B10 jaisa hi — alag idea nahi.
- Market Meanness Index (MMI, J. C. Lotter ka banaya — TradingView "Market Meanness Index [CC]", StockSharp docs): sources aapas me ulte — StockSharp: lagatar teen close me disha palti (sign change) ka % , default 20, 50 ke neeche = trend; TradingView [CC] apni smoothing + "MMI ghate = trend khatam" (ulta matlab). Koi backtest number nahi, Lotter / Financial Hacker ka asli lekh nahi mila. Ganit me ye lag-1 autocorrelation jaisa → B12 Variance Ratio / B13 CHOP me pehle se. Naya idea nahi banaya.

- VPIN / "flow toxicity" (Easley, López de Prado, O'Hara, RFS 25(5) 2012) — daawa: volume-time me buy / sell imbalance chhoti avadhi ki volatility batata hai. Par Andersen & Bondarenko (Review of Finance 2015, E-mini S&P): BVC (bulk volume classification) tick rule se bhi kharab, aur "VPIN volatility tabhi batata hai kyunki badhti volatility BVC me galti badhati hai" → sirf volatility ka parchhai. MT5 gold me asli buy / sell volume bhi nahi. Idea nahi banaya (B23 vol / B42 entropy kaafi). Sources: https://ideas.repec.org/a/oup/rfinst/v25y2012i5p1457-1493.html · https://www.kellogg.northwestern.edu/academics-research/research/detail/2015/assessing-measures-of-toxic-order-flow-and-early-warning
- Polikarpov "7 Years of Real XAUUSD Ticks (2020–2026)" (MQL5 blog 782284, 26 Nov 2026): Golden Sniper XAU promo; chop / trend ka koi formula nahi (sirf "badge"), with / without tulna nahi, cost / spread nahi. 2020–23: $600 par +$300, PF 1.22, DD 22.69% — yaani chop saal me lagbhag kuch nahi (§29 jaisi baat). Naya idea nahi. https://www.mql5.com/en/blogs/post/782284
- Asghar "Martingale and Grid on XAUUSD: Why the Drawdown Maths Does Not Work" (MQL5 blog 781928, 24 Nov 2026): sirf doubling ki seedhi (0.01 → 1.28; "8 loss ke baad 128×" galat — 7 ke baad), $ / % DD ka koi hisaab nahi, apne EA ka promo. Chetavni ke sanket kaam ke (jeet 85–90%+ par chhota avg profit / bada avg loss; equity DD ≫ balance DD) — B26 / B40 me pehle se. https://www.mql5.com/en/blogs/post/781928

- Wyckoff Spring / Upthrust ko mechanical niyam bana ke — M. K. Kadir, MQL5 blog 782618 (30 Nov 2026): XAUUSD 2010–2026, H1 / H4 / D1, 324 variant (range 20 / 40 / 80 bar, poke ≤ 0.5–1 ATR aur close wapas andar, stop poke ke paar, target range ki doosri side ya 2R, spread ke saath), setting 2010–17 par chuni, 2018–26 par jaanch: H1 / H4 ka median out-of-sample **−0.07R** per trade, 161 me se sirf 50 positive; sabse achhi H4 setting in-sample +0.23R → out-of-sample −0.27R; volume filter se aur kharab; D1 par saal me ~3 trade (kuch saabit nahi). Aakhir me apne indicator ka promo. **Seekh: gold par "range ke neeche poke karke wapas" (spring / sweep) akela entry signal ke roop me edge nahi** — B6 / B41 ko sirf filter / freeze me lo, entry me nahi. https://www.mql5.com/en/blogs/post/782618
- "M-Alpha-Wyckoff Check" (TradingView script roYPJeLT, MAlphaCore): spring ke baad range top pehle chhuna vs sirf doori ka hisaab — 1h par 19.8% vs 18.2% (19 crypto coin, ~14 mahine); lekhak khud: doori ke odds se khaas behtar nahi. Promo link. https://www.tradingview.com/script/roYPJeLT/
- Backtrex "Liquidity Sweep Strategy: 5-Year Backtest" (3 Oct 2026): EURUSD + XAUUSD H1 2019–24, equal high / low sweep + displacement + FVG retest, sirf kill zone: 1,247 trade, jeet 53.2%, PF 1.68, DD −14.3%; saare session: PF 1.21, DD −26.7%. **Spread / commission ka zikr nahi**, "equal" ki paribhasha nahi, 12 variant usi sample par, platform ka promo → bharose layak nahi. https://backtrex.com/en/blog/liquidity-sweep-strategy-backtest-results
- Kase DevStop (Cynthia Kase — 2-bar true range ka std dev + skew sudhaar se stop): search me sirf indicator docs / code (CQG help, TradingView, ProRealCode, MQL5 forum) mile — koi test, DD / profit tulna ya paper nahi. Abhi chhoda (B24 MAE / B29 EVT stop ka data-wala raasta behtar).

- Aroon (Tushar Chande — "kitne bar pehle N-din ka high / low") ka saboot kamzor: Shah 2024 (HKUST student project, FX H1 2022–24, regression channel + "Aroon Up > 70 aur Down < 30" filter; EURUSD return 21.8% / MDD −4.0% — bina Aroon ka nateeja sirf box plot me, gold nahi, cost saaf nahi); Lu 2022 (arXiv 2202.11309, China ETF daily, N = 25 cross: SR 0.61, MDD 30.7%, lekhak: "promising nahi"). Ganit me B4 structure / B52 PTH jaisa — alag idea nahi. https://cse.hkust.edu.hk/~rossiter/independent_studies_projects/channels_aroon_fx/COMP4971C_channels_aroon_arya.pdf · https://arxiv.org/pdf/2202.11309
- MQL5 gold blog (Dec 2026 search): D. Arribas "DoIt Gold 10" (783271, 6 Dec 2026) — 2011–15 gold girawat Dukascopy, 20-point spread: buy-only −52.6%, sell-only +45.9%, sab 10 milake −6.7% (seekh: **ek side pakka rakhna khatarnaak — side trend ke hisaab se badalni chahiye**, B52 / B20); baaki product promo. K. Sakamoto "43 gold EA, 2015–2026" (773167): 19% account udaa gaye (DD 60–102%), har EA ka number bahar ki site par; 774959 sirf essay + promo. "Gold long-only grid" (766264, post Deleted): 2 mahine demo, PF 2.00, DD 0.43% — bahut chhota sample. Grid re-anchoring dev.to log (J. Molina, Mar 2026): 2 level door jaane par grid ka beech badlo, 4 ghante cooldown — koi backtest nahi, lekhak khud: trend me nuksaan ki jad nahi jaati.
- Kurth, Eisler, Rej, Bouchaud "Is Trend Still Your Friend?" (arXiv 2607.01550, Jul 2026; sirf abstract padha): ~100 futures 1995–2025 me **chhoti avadhi ka trend-following ~2009 ke baad lagbhag khatam**, sirf "large-tick" contract me bacha (gold kis taraf — paper ki list nahi padhi; small-tick nikla to) → B32 (intraday momentum) / B49 (tez trend beema) ke liye chetavni: B49 me 1M / 3M (lamba) hi lo, din-ke-andar wala trend leg nahi. https://arxiv.org/abs/2607.01550
- Harmonic pattern (Gartley / Bat / Butterfly / Crab) — Mo Ka Lok, HKUST COMP 4971C (Fall 2021-22), https://cse.hkust.edu.hk/~rossiter/independent_studies_projects/trading_harmonic_patterns/trading_harmonic_patterns.pdf: ZigZag + ratio galti ≤ T, H1 Dukascopy Sep 2017 – Sep 2021, commission 0. Gartley SPY 64 trade, jeet 70.3% par CAGR −1.57% (B&H 16.29%); EURUSD 19 trade 63.2%, CAGR 0.27%; BTC 43 trade 74.4%, CAGR 8.15% (B&H 77.7%). Lekhak: ek instrument par Gartley bekaar — pattern kam aur anirantar. (Ucchi jeet % par kamaai nahi — "win % akela safalta nahi" ka udaharan.) Random baseline nahi. **Idea nahi banaya.**
- Bayesian online change-point (BOCPD, Adams-MacKay) ke naye roop — Tsaknaki-Lillo-Mazzarisi: arXiv 2307.02375 (NASDAQ TSLA Dec 2021 / MSFT Mar 2020 order flow, 3-min one-step MSE: TSLA ARMA 0.908 / BOCPD 0.907 / MBOC 0.890; MSFT 0.860 / 0.878 / 0.831; regime ausat sirf 4–10 bar) + arXiv 2407.16376 (AR-BOCPD time-varying). Sirf order-flow forecast ka chhota sudhaar, trading / DD ka koi number nahi; gold par nahi. B19 HMM / B67 CUSUM pehle se. Abhi chhoda — gold par trading saboot mile to dobara.

- Gold COT (managed money net % OI) extreme (Bullion Trading LLC blog, 7 Nov 2026 — sikke / bar bechne wali dukaan): 2006–26 me sabse bearish 24 mahine ke 1 saal baad 22/24 (92%) upar, median +15.1%; par khud maante: sirf 10 daur, us samay ke data se 77%, 1988–2001 me sirf 43%, koi significance / cost / out-of-sample nahi — weekly / saal ka signal, GK ke liye kaam ka nahi. https://bulliontradingllc.com/blog/gold-cot-report-hedge-fund-positioning/
- Forex Tester "Does the Opening Range Breakout (ORB) Work on Gold?" (XAUUSD Jan 2024 – Oct 2026, 20-min range 08:45 NY, M5): 208 trade, jeet 35.1%, avg jeet 2.4× avg loss, PF 1.295, **5% risk har trade**, closed-trade DD 49.9%; spread / commission ka number nahi, OOS nahi; product ka sales page (discount code ke saath). GK ke kaam ka nahi (DD bahut bada, ek setting). https://forextester.com/gold-orb-research/
- S. Chapoothong "How Grid Distance Affects Your Trading Results: Too Close or Too Far?" (MQL5 blog 782519, 1 Dec 2026): koi backtest / number nahi, AIYARA EA ka promo. (MQL5 blog 777728 "288 versions of gold breakout, 18 saal" aur 773609 "breakout forced to wait" fetch me blog index khula — padh nahi paaye; agli baar dusre raaste se.) https://www.mql5.com/en/blogs/post/782519

- Gold realized volatility ka HAR model (Corsi jaisa) — Huang & Wang, BCP Business & Management 26 (2022) "Gold future forecasting based on HAR model 2019–2021" (HAR-RV + volume / VIX — sirf abstract, koi number nahi); Bonato-Gkillas-Gupta-Pierdzioch, Finance Research Letters 39 (2021) 101614 (investor happiness → gold RV forecast behtar — abstract me sirf "significantly", h / coefficient nahi; postprint PDF ka link nahi khula). Number nahi mile → idea nahi banaya (B23 / B47 / B63 pehle se volatility had dete). https://ouci.dntb.gov.ua/works/42bKWbe4 · https://repository.up.ac.za/items/5567d1ed-e4ac-4de3-a6e8-c80606a394c3/full
- Bulkowski outside day / key reversal / one-day reversal (stock daily, thepatternsite) — naam palat ka, par outside day 63% continuation, key reversal uptrend 51% upar hi; ETF / crypto me edge nahi → GK me "palat aa gaya" signal NAHI (§69). MQL5 23043 keemat-CUSUM (structural break) — sirf ek chart, number nahi (§68).
- Batten-Lucey-McGroarty-Peat-Urquhart, "Does intraday technical trading have predictive power in precious metal markets?" (JIFMIM 52, 2018): gold / silver intraday 3 moving-average niyam — standard (kitaabi) setting par koi predictive power nahi; bahut saari setting me se kuch gold me significant, silver me koi nahi → MA crossover gate GK me mat jodo; "kuch setting chali" = data-mining khatra (B51 PBO). Source: https://eprints.soton.ac.uk/411993/
- Zone Recovery / hedge martingale EA (MQL5 15067, 17001, forum 227775): zone todne par ulti side lot × 2, koi backtest number nahi, forum: TP khisakta + ~$50k chahiye + "1:1 martingale" → GK me jodna = wahi poonch ka khatra (§75).
- Gold ↔ silver intraday lead-lag (11 Dec 2026 23:13 dhoondha): Batten et al. PLoS ONE 2017 (5-min, 2000–15 — dhaatuon ke beech lead-lag nahi, sirf har dhaatu me return ↔ volatility Granger), Caminschi 2014 (sirf silver fixing: 10–12 bps neeche jhukaav, pehle 2 min), Sehgal-Sobti-Diesting JFM 2021 (gold spot / futures / ETF — futures aage; silver nahi). Minute-lead ka koi saboot nahi mila → B62 (dollar) jaisa silver-confirm idea nahi banaya. https://eprints.soton.ac.uk/406980 · https://www.stern.nyu.edu/sites/default/files/assets/documents/Any%20Silver%20Linings%20-%20WORKING%20PAPER%20-%2020140707%20-%20Merged.pdf · https://ideas.repec.org/a/wly/jfutmk/v41y2021i7p1092-1123.html
- S. Chapoothong (AegisGrid vendor) MQL5 blogs 779643 (9 Nov 2026) + 782573 (4 Dec 2026) — grid DD / risk plan: sirf aam salah + product features (ADX / CHOP filter, DD Grid Pause), koi number / test nahi. https://www.mql5.com/en/blogs/post/779643 · https://www.mql5.com/en/blogs/post/782573
- Gold ka multifractal / Hurst "regime" (12 Dec 2026 05:13 dhoondha): Masoudi-Shahbazi-Sharifi arXiv 2507.23414 (2025, daily, 3,730 din): gold DFA Hurst 0.48 ± 0.1, spectrum width 0.44 — sirf varnan, koi trading niyam nahi; Xue-Wan-Zhang Research Square rs-7994054 (preprint): gold Hurst 0.758 (pura), 0.531 (2008–09) — sample size / test nahi, upar wale se ulta → fractal dimension / MF-DFA gate ka saboot nahi (B15 Hurst me hi). MQL5 Dec 2026 gold grid blogs (Apex Drawdown Zero, NAGABAS) — product promo, khole nahi.
- X. J. Jiang "Single Position vs Grid: Why Fixed Risk Beats Averaging Down" (MQL5 blog 781141, 18 Nov 2026, Chinese): gold martingale grid 23 mahine, 13,208 order, lot 0.01 → 0.4+, balance 1,000 → 27 (−97%); wahi EA multiplier 1.0 + level cap = −18%; 500-level grid −83%. Sirf kisse (PF / DD % / spread nahi), aakhir me tool ka promo — B53 narm seedhi ka halka ishaara, saboot nahi (B53 Lab 6 saal me FAIL tha). https://www.mql5.com/zh/blogs/post/781141
- MQL5 grid blog (12 Dec 2026 11:13 dhoondha) — koi naap nahi: S. Chapoothong 782568 (4 Dec 2026, AIYARA promo, DD / margin features), M. Glink 772225 (4 Jul 2026, "undercapitalisation" lekh, koi backtest nahi), M. Faghanimakrani 770720 (28 May 2026, demo sirf 3 din: PF 9.69, 26 trade, DD 3.65% — cost / baseline nahi, product promo). https://www.mql5.com/en/blogs/post/782568 · https://www.mql5.com/en/blogs/post/772225 · https://www.mql5.com/en/blogs/post/770720
- Vlasiuk-Smirnov "Push-response anomalies in high-frequency S&P 500" (arXiv 2511.06177, Nov 2025): SPY TAQ 2018–23, bade neeche "push" ke baad upar response zyada — par hit rate / P&L / cost nahi, run / streak ka naap bhi nahi. Abhi kaam ka nahi.
- Ichimoku Kinko Hyo (9 / 26 / 52 — high / low ke beech ke maan, 13 Dec 2026 05:13 dhoondha): Deng-Yu-Wei-Yang-Tatsuro, Int. J. Finance & Economics 26(4) 2021 (4 index 1995–2018 + 4 FX pair 2003–18): pehle hisse me profit, dusre hisse me "lagaataar value nahi", parameter sweep me **currency ke liye koi profitable setting nahi** (abstract; full text paywall) — https://ideas.repec.org/a/wly/ijfiec/v26y2021i4p5321-5336.html. Baaki sirf kamzor: Byun HKUST 2021 crypto (buy-and-hold se kam, DD thoda kam, cost 0), Almeida Innovar 2022 index (cost / DD nahi, aankde aapas me ulte), Che-Ngoc Comp. Econ. 2023 Vietnam COVID (abstract). → GK / Signal AI me Ichimoku NAHI.
- Adam Grimes (pullback / failure test ke aankde): search me sirf podcast / broker blog mile, koi test table nahi — dobara tabhi jab primary data mile.

## 16. Glattfelder / Dupuis / Olsen — Directional Change aur overshoot ke niyam
Sources: https://arxiv.org/pdf/0809.1040 (Quantitative Finance 11(4), 2011) · https://arxiv.org/pdf/2406.07354 (Glattfelder & Olsen, "The Theory of Intrinsic Time: A Primer", Jun 2024)
- Data: 13 FX pair, tick data Dec 2002 – Dec 2007 (EURUSD ~1.3 crore tick); random walk se tulna.
- DC = aakhri extreme se δ ki chaal; overshoot = DC ke baad aage ki chaal. Average overshoot ≈ δ, kul chaal ≈ 2δ; overshoot ~2× samay aur ~2× tick.
- DC ki ginti δ ke saath power-law me ghatti hai (EURUSD exponent −1.908, currencies ka average −2.03).
- Primer: "average" hi — zyada overshoot chhote, kuch bahut bade. Trading / risk par koi number nahi, sirf Alpha Engine ka hawala. Gold / commodities par kuch nahi.

## 17. Alpha Engine (Golub, Glattfelder, Olsen 2017) + MQL5 article 23814
Sources: SSRN abstract 2951348 (paper khud nahi padha) · https://www.mql5.com/en/articles/23814 (M. M. Qamar, 1 Oct 2026) · https://quantpedia.com/an-example-of-trading-model-design-by-richard-olsen-founder-of-oanda/ (19 May 2017, sirf saar)
- Counter-trend: overshoot ke ulta position, har δ par cascade (jodo), wapas aane par de-cascade (ghatao).
- Inventory had: 15 unit se upar ulti (jodne wali) had 2×, 30 se upar 4×; jodne ka unit ½, phir ¼.
- Liquidity L = 1 − Φ(√K × (surprise − H1) ÷ √H2), K = 50; L 1 = normal, L → 0 = ek-taraf market → unit chhota.
- Article ka EA (EURUSD, real tick, 10,000, LotPerUnit 0.02, MaxUnits 30, δ 0.25 / 0.5 / 1 / 1.5%): 6 mahine +10.68%, PF 2.21, DD 10.10%, 318 trade; swap −620.38; aakhir me 24 khuli position band −823.55. Random walk (200 seed): realised profit 200/200 positive, khuli milake 123/200.
- Article ke mutabik paper: 8 saal, 23 pair, 21.34%, DD 0.71% (article ka quote, humne verify nahi kiya).
- Lekhak ki chetavni: ek pair / ek samay = edge saabit nahi; poori position ka exit nahi = sabse bada khatra; lambi cascade me swap kha jaata hai.
- Article me gold (XAUUSD) ka koi test nahi.

## 18. Range-based volatility (OHLC se σ)
Sources: https://ocw.mit.edu/courses/18-642-topics-in-mathematics-with-applications-in-finance-fall-2024/mit18_642_f24_lec17_2.pdf (P. Kempthorne, MIT, 2024) · https://arxiv.org/pdf/2603.02898 (B. Andrée, World Bank, Jan 2026)
- Parkinson: sirf ln(H/L); drift zero maanta hai — tez trend me bias.
- Garman-Klass: H/L + O/C; MIT: close-to-close se 7.4× efficient; drift zero aur gap nahi maanta.
- Rogers-Satchell: drift (trend) ke saath bhi theek, gap nahi sambhalta.
- Yang-Zhang: raat / open gap + RS ka mel (k = (α−1)/(α + (n+1)/(n−1)), α = 1.34) — drift aur gap dono se azaad.
- Andrée: YZ volatility khaane ke daam (mahine ka data) me stress RSI se pehle pakadta dikha (5 case study, event timeline se milaan, out-of-sample nahi).

## 19. John Sweeney — Maximum Adverse Excursion (MAE / MFE)
Sources: https://www.wiley-vch.de/en/areas-interest/finance-economics-law/maximum-adverse-excursion-978-0-471-14152-5 (Wiley, Jan 1997, 176 pp) · https://store.traders.com/-v05-c04-usingma-pdf.html (S&C lekh) · https://nexusfi.com/wiki/trading-wiki/Maximum-Adverse-Excursion · https://www.luxalgo.com/library/concept/mae-mfe-distributions.md
- MAE = trade ke dauraan sabse zyada ulti chaal; MFE = sabse zyada sahi chaal. Pehla lekh S&C Oct 1985; book ke adhyay me Martingales aur Runs effects bhi.
- Mool baat: jeetne aur haarne wali trades MAE me jaldi alag ho jaati hain — jeetne wali kam ulta jaati hain. Jahan ye farak dikhe, wahan stop.
- NexusFi (community niyam, book se verify nahi): chauda stop rakh ke 200+ trade, jeetne walon ke MAE ka 95th percentile + 1–2 tick = stop. 30 trade = curve-fit.
- Chetavni: volatility / regime (jaise FOMC hafta) badle to MAE badalta hai — alag naapo; candle data me candle ke andar ka raasta andaaza; instrument ke hisaab se alag.

## 20. Tom DeMark — TD Sequential (Setup 9 / Countdown 13)
Sources: https://oxfordstrat.com/indicators/td-sequential-2/ (original, DeMark 1994) · https://oxfordstrat.com/indicators/td-sequential-3/ (adjusted, Perl 2008)
- Setup (BUY): kam se kam 9 lagatar close < 4 candle pehle ka close; beech me barabar / ulta close = ginti phir se (SELL ulta).
- Countdown (original): close < 2 candle pehle ka low, lagatar zaroori nahi, 13 tak. Adjusted: ≤, aur 13vi candle ka low ≤ 8vi ka close.
- Oxford backtest: 42 futures, 1980 – 31 May 2013, MATLAB, 1% fixed fractional, ATR(20)×6 stop, time exit 1–40 candle. Number sirf chart image me (text me nahi); CFTC 4.41 hypothetical disclaimer.
- Perfection aur TDST level in pages par nahi — Perl ki book me hain (padha nahi).

## 21. Peter Martin — Ulcer Index + Martin ratio
Sources: https://en.wikipedia.org/wiki/Ulcer_index · https://chartschool.stockcharts.com/table-of-contents/technical-indicators-and-overlays/technical-indicators/ulcer-index
- R_i = peak se % giraavat har samay-bindu par; UI = √(ΣR_i² ÷ n). Peter Martin & Byron McCann (1987), book *The Investor's Guide to Fidelity Funds* (1989).
- Martin ratio / Ulcer Performance Index = (return − risk-free) ÷ UI. Sirf neeche ki chaal ko risk maanta hai (Sharpe upar ki chaal ko bhi risk ginta hai).
- Gehraai (square) aur lambai (har bindu) dono ginta hai — max DD sirf ek pal.

## 22. John Ehlers — Trend mode vs Cycle mode (Hilbert transform)
Sources: https://www.traders.com/Documentation/FEEDbk_docs/2000/05/Abstracts_new/Ehlers/Ehlers.html ("Adaptive Trends and Oscillators", S&C May 2000, sirf excerpt) · https://community.tradestation.com/discussions/data/20039160112_measure.htm ("Cycle Measurements", MESA paper, tareekh nahi) · https://ta-lib.org/functions/ht_trendmode (TA-Lib, *Rocket Science for Traders* ka hawala)
- Dominant cycle Hilbert transform se; instantaneous trendline = ek lehar ka average, lag = aadhi lehar.
- Trend niyam (2000 lekh): price trendline ke ek taraf lehar ki aadhi se zyada candle tak rahe = trend.
- Phase test: cycle mode me phase ki raftaar = lehar ki lambai; trend me phase lagbhag ruk jaata hai → jaldi sanket, par disha nahi.
- Sine / LeadSine (phase + 45°) ke cross = lehar ke mod; trend me shayad hi cross.
- Ehlers: tradable lehar ~15% samay. Pages me koi backtest number nahi, aur poore thresholds nahi — TA-Lib source `ta_HT_TRENDMODE.c` me milenge (abhi nahi padha).

## 23. Fair Value Gap (FVG) — bada imaandar study
Sources: https://forextester.com/blog/fair-value-gap-backtest/ (Andy Beren, Forex Tester, 24 Nov 2026) · https://vn.tradingview.com/script/KDRll5dY/ (MAlphaCore indicator, sirf tool)
- Study 1: EURUSD 1H, 3,703 gap, minute data: 94.9% mahine bhar me bhar gaye; par gap 81.9% vs same doori ka control level 86.4% → gap koi khaas jagah nahi. Edge se palatna 60.7%.
- Study 2: 260,838 gap — EURUSD, GBPUSD, USDJPY, gold, US tech index; 3 saal; 5M / 1H / 4H. Edge par LIMIT: jeet 24.6–30.9% vs 1:2 break-even 33.3%. Confluence se har timeframe par jeet kam. Sirf 4H counter-trend 42.4% (192 trade) — lekhak khud "shayad sanyog".
- Size: < 2 pip gap 65.3% ek chaal me paar; > 10 pip sirf 12.7% → bada gap = momentum / displacement.
- Pre-registered, control group; spread ke bina (gross); vendor page. Gold ka alag number nahi.

## 24. Extreme Value Theory — gold ki moti poonch
Sources: https://uvic.ca/socialsciences/economics/_assets/docs/econometrics/EWP1704.pdf (Chen & Giles, Univ. of Victoria EWP1704, 2017) · https://core.ac.uk/download/268107946.pdf (Chinhamu, Huang, Huang, Chikobvu, IBER 14(1), 2015) · https://econpapers.repec.org/RePEc:gam:jcommo:v:4:y:2025:i:4:p:24-:d:1772353 (Bloss, Ernst, Geisinger, Commodities 4(4), 2025 — sirf abstract)
- Chen & Giles: LBMA gold roz ka fix, 1 Apr 1968 – 8 Jan 2014 (11,495 return), POT / GPD, upar-neeche alag. ξ upar 0.1848 (u = 3.0%), neeche 0.1689 (u = 2.2%). 1% VaR / ES: upar 4.72% / 6.61%, neeche −4.68% / −6.45%; normal ~3.0% / 4.5% aur −2.95% / −4.41%. Threshold: mean-excess plot bekaar, stability plot + AIC. Backtest nahi.
- Chinhamu et al.: mahine ka data 1969 – Oct 2012 (514 return), threshold ±2.5% (mean-excess plot). ξ upar 0.22, neeche 0.43. 99% VaR / ES GPD: upar 7.94% / 11.43%, neeche 5.94% / 10.25% (normal 6.16% / 8.76%, 5.50% / 8.36%). Kupiec + Christoffersen: GPD pass, normal / Student-t kuch me fail. GARCH se tulna nahi.
- Bloss et al. (abstract): 1975–2025 roz ka data, block maxima + POT; normal model badi chaal kam aankta hai. Poora text nahi padha.
- Teeno me intraday nahi — GK ke liye khud Lab me 6 / 24 ghante ki max ulti chaal par fit karna padega.

## 25. Neharika Sobti — gold ke intraday jump aur macro news (2025)
Sources: https://ideas.repec.org/a/eee/finana/v105y2025ics1057521925004673.html (IRFA 105, 104380, 2025, DOI 10.1016/j.irfa.2025.104380) · https://mdi.ac.in/research/what-triggers-intraday-price-jumps-and-co-jumps-in-gold · https://iima.ac.in/sites/default/files/2024-11/14%20what%20causes.pdf (2 page saar)
- Data: COMEX gold futures + SPDR gold ETF, 2010–2018, high-frequency (interval nahi likha). Intraday event study + penalized regression. Jump test ka naam page par nahi.
- Abstract: intraday jump chance 0.43% (upar 0.22%, neeche 0.20%), roz ka 32%; size neeche −1.78%, upar 1.59%. US macro news ~34% intraday jump predict karta hai — sabse bada FOMC rate surprise. Futures me ETF se zyada jump. Liquidity (trading activity, cost, order imbalance), FX volatility, stock uncertainty bhi. News attention → neeche ke jump, social media attention → upar ke.
- Kami: sirf abstract (poora paper paywall); 34% ka aadhaar saaf nahi; minute / NFP / CPI ka alag number nahi; IIMA saar kehta neeche ke jump zyada — abstract ke count se mel nahi.

## 26. Michael Harty — equity-curve switch sirf "mausami" loss par kaam karta (MQL5, Dec 2026)
Sources: https://www.mql5.com/en/blogs/post/782705 (1 Dec 2026, vendor: Virtual Risk Desk) · https://strategyquant.com/blog/better-results-with-equity-control/ (Mark Fric, StrategyQuant)
- Monte Carlo: 10,000 raaste × 1,000 trade, +1.5R / −1R, 1% risk. Filter = parchhai equity ≥ uska MA20 tabhi trade.
- EA A (random, 45% jeet): net median +125R → +81R; median DD 20R → 18R; 95% DD 34.5R → 31R; 35% trade chhoote, chhode trade ka avg = liye trade jaisa (+0.125R).
- EA B (daur 55% / 35%, badalne ka chance 2% har trade): net +125R → +127R; median DD 34.5R → 18R; 95% DD 67.5R → 32R (−53%); chhode trade −0.008R, liye +0.205R.
- Pehchaan: lag-1 autocorrelation kamzor (mausami me bhi sirf 11.1% baar saaf). Replay test (liye − chhode avg R) 300 trade par: +0.15R se upar — random 12.5%, mausami 51.1%; 600 trade par mausami ka 10th percentile bhi +0.03R.
- Fric (StrategyQuant): basic filter "lagbhag hamesha profit kam, galat lagao to DD zyada"; chop me kharab; number nahi diye. Grid / martingale par dono ne kuch nahi naapa.

## 27. Intraday momentum — pehla aadha ghanta aakhri ko batata hai? (futures me haan, spot gold London par nahi)
- **Gao, Han, Li, Zhou (JFE 2018)** — SPY 1999–2012: pehle aadhe ghante ka return aakhri aadhe ghante ka andaaza deta hai; R² ~2% (poora samay), ~4.3% (2008 crisis). Asar zyada: high volatility din, recession, kuch macro news din. Saadhi strategy ~6.34% saal (Alpha Architect saar; paper khud nahi padha).
- **Jin, Kearney, Li, Yang (J. Futures Markets; China)** — copper, rebar, soybean, soymeal: pehla aadha ghanta aakhri ko **positive** predict karta hai (R² 0.9–3.3%), metals me sabse zyada; high volume / volatility wale session me aur zyada. Gold is paper me nahi.
- **Bouri, Ma, Xu, Zhou ("Night trading momentum", SHFE metals incl. gold, M1 2008–2021)** — night trading ke baad (2013+) din ke pehle aadhe ghante ki taakat gayi, **raat ka pehla aadha ghanta** predictor bana; high volatility / illiquidity me momentum zyada. Gold-specific coefficients humne sirf saar se padhe (poora text nahi mila) — pakka nahi maana.
- **R. Fukushima, MQL5 blog 780305 (13 Nov 2026)** — HFM XAUUSD M5, 14 Jun 2018 – 6 Nov 2026, 2,158 din, London 08:00–09:00 pehla ghanta: 13:00 tak usi disha me aage sirf **49.1%** din (up ghante ke baad buy 51.0% vs har din buy 52.0%; down ke baad sell 46.8% vs 48.0%). Bada pehla ghanta (≥ 1.16× 20-din avg): **46.6%** → halka palat. Saal-wise 48.7% / 49.4% (dono aadhe). Spread shamil nahi, significance test nahi; aakhir me "KIZAMI" product promo.
- Humare liye: momentum ka saboot futures / China se, spot XAUUSD London par **ulta (halka palat)** → GK ke START se pehle ke move ko Lab me khud naapna (B32). Akela signal nahi.
Sources: https://alphaarchitect.com/2014/08/attention-prop-traders-the-first-half-hour-of-trading-predicts-the-last-half-hour/ · https://econpapers.repec.org/RePEc:eee:jfinec:v:129:y:2018:i:2:p:394-414 · https://hull-repository.worktribe.com/OutputFile/3303156 · https://acfr.aut.ac.nz/__data/assets/pdf_file/0008/686816/4a-Z-Ivy-Zhou.pdf · https://www.mql5.com/en/blogs/post/780305

## 28. Larry Williams — volatility breakout (1982)
- Niyam: buy stop = open + k × kal ka range (High − Low), sell stop = open − k × range; kuch log kal ke range ki jagah n-din ka average / true range lete hain (gap wale market me). k aam taur par 1 se kam — har market par test karke.
- Din me jaldi line paar = "trend din ka tell". Williams ne khud baad me likha ki recent saalon me ye pehle jaisa kaam nahi karta. Page par continuation / trend-din ka **koi aankda nahi**.
- Humare liye: disha ke saath trend-din ghanti — GK ki kaunsi side khatre me (B33). Number sirf Lab se.
Sources: https://www.luxalgo.com/library/concept/volatility-breakout/ · Larry Williams, *Long-Term Secrets to Short-Term Trading* (1999)

## 29. Pavel Polikarpov — gold 2020–2026: trend kuch hi mahino me, aur 2026 me range ~4×
- MQL5 blog 782240 (26 Nov 2026), XAUUSD M5, 2 Jan 2020 – 19 Nov 2026 (2,138 din). 7 saal ka net move ka **80.6% sirf 4 mahino** se (Jan 2026, Sep 2025, Aug 2026, Feb 2026); sabse bura mahina Mar 2026 (−11.4%).
- Din ka average range: 2020–2024 me 20.7–28.6, 2025 me 52.9, **2026 me 104.3** (points = $). Saal ki "efficiency" (net ÷ din ke range ka jod) 0.001–0.103 — yaani gold zyadatar din ghoomta hai, trend kuch hi daur me.
- Humare liye: (1) GK ka fixed $0.80 gap / $30 TP 2020 ke gold ke liye bana tha — 2026 ka range ~4× hai → B2 (ATR gap) / B17 (vol lot) ka seedha sahara. (2) Trend "jhatke" me aata hai → regime / pause (B20, B31) sahi disha. Blog me apne indicators + paid EA ka promo; method patla (efficiency formula poora nahi) — sirf ye facts liye.
Source: https://www.mql5.com/en/blogs/post/782240

## 30. Andrea Unger — Weekly Factor, Daily Factor, Day Drop (OHLC pattern filter)
- **Weekly Factor** (TASC Aug 2023; Traders' Tips Sep 2023): |Open 5 session pehle − kal ka Close| < f × (5 session ka Highest High − Lowest Low) → sach = sikudan / anirnay, jhooth = phailaav. f alag-alag code me 0.4 / 0.5 / 0.7 / 0.8 / 1.0 (1 = filter band). Unger ka namoona: filter sach ho to kal ke High par buy stop / Low par sell stop, din ke ant me band. Examples crude, Brent, EURUSD, gold CFD / GC — **kisi par number nahi**, sirf "equity curve behtar" chart.
- **Daily Factor** (Unger Academy video, 25 Jul 2023): kal ki body ÷ kal ka range (disha se farak nahi); crude oil 15m, 2010 se: bina filter 3,000+ trade, avg ~$4–5 → filter ke saath ~1,800 trade, avg ~$50; 2023 se bura daur ab bhi. Net / DD nahi diya.
- **Day Drop** (Benzinga, Nov 2023, Nasdaq future 15m, 2008+): kal ka close kal ke range ke neeche 20% me → sirf tab long. Day-of-week filter par "max DD aadhe se kam, avg trade $168 → $541" — baaki number sirf chart me.
- Humare liye: sirf OHLC, saaf formula, MQL5 code pehle se (MetaQuotes) → B34. Edge ka saboot kamzor (bina DD) — Lab me khud naapna.
Sources: https://www.traders.com/Documentation/FEEDbk_docs/2023/09/TradersTips.html · https://www.tradingview.com/script/X4mjqjeE-TASC-2023-09-The-Weekly-Factor/ · https://ungeracademy.com/?p=6853 · https://benzinga.com/trading-ideas/23/11/35701496/trading-the-nasdaq-improving-a-strategy-with-the-day-drop-pattern-as-a-downtrend-filter

## 31. Initial Balance (Market Profile) — NQ par pehle ghante ki statistics
- IB = RTH ka pehla ghanta (NQ 9:30–10:30 ET). Market Profile ka purana vichar (Steidlmayer / Dalton): IB ke bahar "extension" se din ka type (normal / trend) pata chalta hai.
- "Initial Balance Statistical Mapping" (NQ M1, 2013–2025, 3,000+ session): IB High ke upar extension P25 +0.14%, median +0.31%, P75 +0.60%, P90 +1.00%; IB Low ke neeche P25 −0.16%, median −0.38%, P75 −0.79%, P90 −1.37%. Example: "bullish IB + Low pehle bana + close mid ke upar" → 76.7% din bullish close (1,281 baar). IB High tootne ke baad mid retest 44.9% (1,134 baar).
- "NQ IB Odds" (NQ M1, Jun 2019 – Oct 2026, 1,814 session): IB close upar aadhe → High pehle 77% / Low 20% / koi nahi 3%; neeche aadhe → Low pehle 74% / High 21% / 5%. Neeche ke breakout har size class me zyada door. Feb 2025 ke baad extension ~10–15% chhota. IB size class: pichhle 20 session ke baaki-din range ke 0.58× / 0.81× se.
- Dhyan: dono vendor TradingView script (ek protected — method jaanch nahi sakte), sirf NQ; narrow IB → trend din ka seedha aankda kisi me nahi. Gold par khud naapna → B35.
Sources: https://www.tradingview.com/script/2iuvi66N-Initial-Balance-Statistical-Mapping/ · https://www.tradingview.com/script/SCdiy4ty-NQ-IB-Odds/

## 32. Goldberg & Mahmoud — Conditional Expected Drawdown (CED)
- "Drawdown: From Practice to Theory and Back Again" (L. Goldberg, UC Berkeley · O. Mahmoud, St. Gallen; arXiv 1404.7493, Mathematics and Financial Economics). CED = ek tay khidki (unka example 6 mahine) ke **max drawdown** ke vitran ka bura α% (jaise 10%) ka average. Ganit me achha: convex, weight ke saath seedha badhta hai → risk ko strategy / hisson me baant sakte hain. CDaR (Chekhlov, Uryasev, Zabarankin 2005) sab drawdown ginta hai, CED sirf max DD.
- Paper me trading sizing ka niyam nahi ("scope ke bahar"); jo hissa padha usme number nahi.
- Humare liye: Lab scorecard me max DD + UI (B26) ke saath "CED 90%" (cycle bootstrap se) — ek backtest ka max DD kismat se chhota / bada ho sakta hai. B26 me joda, alag idea nahi.
Source: https://ar5iv.arxiv.org/html/1404.7493

## 33. Chen, Chen, Jang — "Dynamic Grid Trading" aur seedhe grid ki zero expectation (arXiv 2025)
- Kai-Yuan Chen, Kai-Hsin Chen, Jyh-Shing Roger Jang (National Taiwan University), arXiv 2506.11921 (13 Jun 2025, q-fin.TR). Code: github.com/colachenkc/Dynamic-Grid-Trading (nahi dekha).
- Seedha (static) grid: price range ke bahar gaya to ruk jaata. Ganit: 50/50 ± k chaal, fees ke bina → grid ki expected kamaai **0**; seedhi chaal wale model me negative. (Do alag model jode gaye, fees ka hissa maana hua — proof kamzor.)
- DGT: range ke upar / neeche nikle to abhi ki price naya centre, grid reset; upar par capital wapas + dobara lagao, neeche par crypto rakho aur grid profit se naya grid. Khuli position zabardasti band nahi.
- Data: BTC / ETH spot, Binance M1, Jan 2021 – Jul 2024, fee 0.0008. Text me number: DGT IRR hamesha positive, "60–70% tak"; ETH 80% gira to DGT DD ~50%. Sharpe, BTC DD, buy & hold ke number text me nahi (sirf chart image). Out-of-sample nahi. Lekhak: nateeja zyada tar crypto ke upar jaane se; DGT ka ganit abhi baaki.
- Humare liye: grid khud edge nahi → **null-model test** (nakli / shuffle gold par GK) → B36.
Sources: https://arxiv.org/abs/2506.11921v1 · https://arxiv.org/pdf/2506.11921v1

## 34. Pitt Petruschke — sabse buri basket se capital (MQL5 blog, Nov 2026)
- "How much capital does a grid EA need? Sizing from the worst basket, not the average month" (13 Nov 2026). Vendor (Snapback Pro, Fairway).
- Tareeka: (1) real tick, broker data, 2+ saal; (2) hard stop na ho to "measuring run" (fixed lot, bahut bada balance) → sabse bada DD $ me; (3) kitna % neeche sweekar; (4) DD ÷ wo % ; (5) aage ke liye margin; (6) sabse gehri basket par margin / stop-out jaancho; (7) demo → chhota lot live. Thumb rule: max DD ≤ ~35% account. Example: $818 DD ÷ 35% ≈ $2,340; 20% par ≈ $4,100.
- Apne backtest (live nahi): Snapback Pro (RoboForex, Jan 2025 – Oct 2026, 0.01): 3 pair DD $818 / sujhaya $2,500 (~33%) … 9 pair $1,620 / $10,000 (~16%); 20 pair $3,000 par March 2026 me stop-out. Fairway (AUDCAD M5, $3,300, Jan 2024 – Oct 2026): basket stop ke saath net +$226.54, DD 9.0%, PF 1.16, 6 stop; bina stop net −$539.02, DD 57.8%. Stop = $150 har $3,500 balance.
- Gold ka koi number nahi. → B37.
Source: https://www.mql5.com/en/blogs/post/780312

## 35. Carol Osler (NY Fed) — gol number par order, palat aur "price cascade"
- SR 125 (Mar 2001, J. of Finance 2003): ek badi dealing bank (SR 150 me Royal Bank of Scotland) ke ~9,600 take-profit / stop-loss order, Aug/Sep 1999 – 11 Apr 2000; USD/JPY 43%, EUR/USD 33%, GBP/USD 24%; median order $3M.
- Order gol number (…00) par jama; TP zyada (value ke hisaab se ~9.9% vs stop-loss 3.8%). Stop-loss BUY gol number ke thoda upar (01–10: 14.3% vs 90–99: 6.9%), SELL thoda neeche.
- Do bhavishyavani: (1) gol number par trend palatta (TP ki deewar), (2) gol number paar → trend tez (stop-loss ka dher).
- SR 150 (Jun 2002) "Stop-Loss Orders and Price Cascades": Reuters minute quotes 9am–4pm NY, Jan 1996 – Apr 1998, USD/DEM, USD/JPY, GBP/USD. USD/DEM: gol number par palat 59.3% vs mamooli level 54.8% (58 me se 46 dus-din khand me zyada); paar hone ke 15 min baad chaal 0.061% vs 0.054% (58 me se 51). Palat ka asar < 30 min, paar ka asar ~2 ghante tak (summary se). Palat USD/DEM + USD/JPY par saaf, GBP par nahi.
- Stop-loss ka jawab TP se bada aur lamba → cascade, moti poonch (fat tail) ka ek kaaran. Lekhak: order data "kaaran par chup" — sirf saath hona.
- Humare liye: gold ke gol number par level / stop / TP kahan rakho + paar hone par ulti side freeze → B38.
Sources: https://www.newyorkfed.org/medialibrary/media/research/staff_reports/sr125.html · https://www.newyorkfed.org/medialibrary/media/research/staff_reports/sr150.html · https://ideas.repec.org/a/bla/jfinan/v58y2003i5p1791-1819.html

## 36. Lo, Mamaysky, Wang — pattern ko computer se pakadna (kernel regression, 2000)
- J. of Finance 55(4) 1705–1765 (2000), NBER w7613. Tareeka: (1) pattern ki geometry local high / low se likho, (2) price ka kernel regression se smooth roop, (3) smooth line me pattern dhoondho. 10 pattern (5 jodi): H&S, broadening, triangle, rectangle, double top / bottom.
- Data: NYSE/AMEX aur Nasdaq stocks, daily, 1962–96, 7 khand × 50 stock (5 size group × 10). Sabse aam: double top / bottom, phir H&S.
- Pattern ke baad ka return vitran aam se alag → kuch pattern jaankari dete (Nasdaq par zyada); purane H&S jaise "shayad sabse achhe nahi". Jaankari ≠ profit (lekhak). Jegadeesh (discussion): akela trade tareeka nahi; aage trading niyam + out-of-sample test chahiye.
- Pura paper nahi padha (abstract + CFA Digest summary) — threshold / bandwidth number nahi likhe.
- Humare liye: W / M (B5) aur structure (B4) ka andaaza-mukt niyam → B39.
Sources: https://web.mit.edu/Alo/www/Papers/techanal.html · https://www.nber.org/papers/w7613 · https://rpc.cfainstitute.org/-/media/documents/article/cfa-digest/2001/dig-v31-n1-811-pdf.pdf

## 37. Bailey & López de Prado — "Triple penance" aur drawdown stop-out (Journal of Risk 2015)
- Paper: "Stop-outs under serial correlation and the triple penance rule", J. of Risk 18(2), Dec 2015 (manuscript 2012 / 2014).
- IID normal P/L (avg μ > 0, σ): 95% (α) par sabse bada quantile-nuksan MaxQL = (Z·σ)² / (4μ), jo t* = (Z·σ / 2μ)² samay par aata; paani ke neeche ka samay TuW = (Z·σ / μ)². Isse TuW / t* − 1 = **3** — "nuksan banne se 3 guna samay wapas aane me" — Sharpe par nirbhar nahi.
- AR(1) (loss ke baad loss): MaxQL, t*, TuW sab bade; penance 3 se kam (1.6–3). HFRI index udaharan: MaxQL 3.79% (IID) vs 11.60% (AR(1)); TuW 21.28 vs 74.42 mahine → IID maan ke had banao to "5% galat alarm" asal me ~16.9%.
- Stop-out: abhi ka nuksan + samay se "implied TuW"; wo 95% TuW se zyada → band (MaxQL chhoone se pehle bhi). Udaharan: μ = σ = $10m / saal → had −$6.76m ya 2.7 saal paani ke neeche; 2 saal baad −$5m = implied 3.1 saal → band. Zyada Sharpe = dheeli had.
- Humare liye: B37 (basket stop) fail ke baad strategy-level switch → B40. AR(1) formula humne pure nahi padhe (numerical appendix).
Sources: https://escholarship.org/content/qt758637dr/qt758637dr.pdf · https://ideas.repec.org/a/rsk/journ4/2435335.html

## 38. Chung & Bellotti — support / resistance ka saboot (arXiv 2101.07410, 2021) + gold H1 blog
- Level = rolling khidki ka min / max ± γ (series ki avg absolute chaal). Bounce = patti ki seema se wapas. Bayesian Beta model se p(bounce | pichhle bounce).
- Minute data 2018: EURUSD, Brent crude, LLOY. Pichhle bounce badhe → agla bounce chance badha (teeno me). Asli vs 1,000 shuffle: zyaadatar case me asli aage (Λ > 0.95); LLOY 5+ bounce par kamzor. Asar khidki lambi hone par ghatta (EURUSD 1-bounce level ~350 min par ~0.5). AR(1) simulation ye asar nahi banati. Lekhak: heuristic, ek level jodi, high-bounce sample chhote, asset par nirbhar. Exact % humare padhe hisse me nahi the.
- MQL5 blog 780740 (Effiong Lolang, 15 Nov 2026): XAUUSD H1 2004–2026, 17,074 swing level, 19,302 test — pehla test 56% tika, 1 baar bachne ke baad 62.5%, 5 ke baad 70%; purane level 60% vs 54%. Khud maana: reaction rate, profit nahi; random point bhi react karte. Control / significance nahi; aakhir me apne indicator ka promo → sirf disha ka ishaara, saboot paper se.
- Humare liye: B41 (bounce-count level, sirf high / low).
Sources: https://arxiv.org/abs/2101.07410v1 · https://www.mql5.com/en/blogs/post/780740

## 39. Mainak Singha — trade-sequence entropy badi chaal se pehle (arXiv 2512.15720, Nov 2025)
- Indicator: 15 haalat (price change ka sign −1 / 0 / +1 × volume quintile 1–5) ka Markov transition matrix, har second, pichhle 120 second ke trade se; entropy = stationary-weighted row entropy ÷ log 15. Khaali row = uniform.
- Data: SPY tick, 1 Oct – 19 Nov 2025 (36 din, 38,509,593 trade).
- Nateeja: sabse kam entropy quintile me avg |5-min return| 8.14 bps vs sabse zyada me 3.75 bps (2.17×); entropy < P5 → 15.3 bps (2.89× of 5.29, t = 12.41). Disha 45.0% (108/240), significant nahi → sirf size.
- Control: label-permutation 1,000 baar ratio 1.02 ± 0.08 (z = 14.4); temporal scramble z = 10.7; random entry z = 4.9; parameter ±50% par sab 20 profitable (worst −40%).
- Lekhak ki seema: 36 din, ek instrument, 29 Oct akela 38.5% profit, VIX 14–22 (tez market ka pata nahi), turant fill maana. Humari nazar: 5-fold walk-forward (10 din train + 5 test) ka hisaab 36 din me nahi baithta — paper me saaf nahi; trading niyam pichhle 5-min ki disha me entry leta hai (to P/L poori tarah disha-mukt nahi).
- Humare liye: B42 (M1 + tick volume par adapt, sirf START / freeze gate).
Sources: https://arxiv.org/html/2512.15720v1

## 40. Busseti, Ryu, Boyd — Risk-Constrained Kelly Gambling (J. of Investing 2016, arXiv 1603.06183)
- DD risk = P(Wmin < α) (wealth kabhi bhi α guna se neeche). Seedha hal mushkil → bound: λ = log β ÷ log α; agar E[(rᵀb)^(−λ)] ≤ 1 to P(Wmin < α) < α^λ = β. Problem: max E log(rᵀb), 1ᵀb = 1, b ≥ 0, E(rᵀb)^(−λ) ≤ 1 — convex (CVXPY / ECOS; general return par stochastic gradient).
- Udaharan 1 (n = 20 bet, K = 100 nateeje, α = 0.7, β = 0.1, λ = 6.456): Kelly growth 0.062, DD-chance (Monte Carlo) 0.397; RCK λ 6.456: 0.043 / 0.073 (bound 0.100); λ 5.5: 0.047 / 0.099. Utne risk par fractional Kelly ~0.035.
- Udaharan 2 (lognormal mixture): Kelly 0.077 / 0.569; RCK λ 6.456: 0.039 / 0.080; λ 5.7: 0.043 / 0.101. Bound conservative (asli risk ~30% kam).
- Humare liye: B43 — GK cycle list se base lot ka guna. Seema: IID maanta hai.
Sources: https://web.stanford.edu/~boyd/papers/kelly.html · https://arxiv.org/pdf/1603.06183

## 41. Sotirios Karkalakos — "I built three gold grid EAs and measured them honestly" (MQL5 blog 776032, 18 Sep 2026) — GK ke liye chetavni wala saboot
- System 1: volatility-sized recovery grid + poore sequence par hard equity stop, ~1,000 sequence, 2 out-of-sample khidki, 4 saal → **−$2,456** (costs $128).
- System 2: 3,840-combination search, 47 me se 44 dono OOS me positive (lekhak ka "25% kismat se" baseline — saaf nahi), par 2013–2026 ek lagatar account: 844 trade, **98.5% jeet, aakhir −23.2%**; sabse bura loss $4,425 (16 Apr 2025), doosra sabse bura sirf $132. **Equity stop 5% se 35% — sab loss me.**
- System 3 (monitoring tool, "realistic gold grid"): 92.3% jeet, account −86.2%.
- Lekhak ka nateeja: averaging chhod ke channel breakout (har trade stop) — +298% 2013–2026, DD 9.3% (self-reported, method / cost nahi; apna product ka halka link).
- Humare liye (idea nahi, saboot): (1) **B37 ka FAIL dusre gold grid par bhi** — basket / equity stop har had par loss; (2) Ankush ka niyam "win % akela safalta nahi" ka seedha udaharan — 98.5% jeet par ek din ne sab kha liya; (3) GK me asli kaam **gehri basket banne se pehle rokna** (B11 / B13 / B38 / B41 / B42 gate) + B36 null test + B43 lot; aur 18 Nov jaisa ek din poore record ka faisla kar sakta hai → Lab ka 101 din kaafi nahi, lamba data chahiye.
Sources: https://www.mql5.com/en/blogs/post/776032

## 42. Leung & Li (2015) + Bertram (2010) — Ornstein-Uhlenbeck: half-life, optimal entry / TP / stop-loss
- Leung-Li model: dX = μ(θ − X)dt + σdB; entry level d, take-profit b, stop-loss L (pehli baar chhuna), entry / exit cost ĉ / c, discount r. Half-life = ln2 ÷ μ (μ = raftaar).
- Saabit baatein: optimal take-profit b*_L stop-loss L ke saath **sakhti se ghat-ta** (Prop. 5.3) — stop paas = jaldi, chhote TP par nikalna; entry ka ilaaka L se upar ek **seemit patti** (delay region do hisson me bant jaata); L ek had (L*) se upar ho to turant nikalna hi sahi; exit cost c badhe → b* upar, entry cost ĉ badhe → entry d* neeche.
- Udaharan: GLD-GDX MLE (200 din): θ = 0.5388, μ = 16.67, σ = 0.1599 → half-life ≈ 0.042 saal ≈ 10.6 trading din (humara hisaab ln2 ÷ μ se). Aage ke optimal levels (d*, b*, L) humne verbatim verify nahi kiye — number nahi likh rahe.
- Bertram (Physica A 389(11) 2234–2243, 2010): trade ki lambai aur return ke mean / variance ka seedha formula + return per samay ko maximize karne ka exact hal (sirf abstract padha; bands ke number verify nahi).
- Humari nazar: chhoti window par AR(1) / OU fit nakli mean reversion ki taraf jhukta hai (small-sample bias) — gold jaise non-stationary asset par lambi window + control (B36 shuffle) zaroori.
- Humare liye: B44 (START gate, basket umar ki had, gap σ_eq me).
Sources: https://arxiv.org/pdf/1411.5062.pdf · https://econpapers.repec.org/RePEc:eee:phsmap:v:389:y:2010:i:11:p:2234-2243

## 43. London gold fix (LBMA) — Caminschi & Heaney 2014, Aspris et al. 2015, Abrantes-Metz & Metz
- Caminschi & Heaney, J. Futures Markets 34(11) 1003–1039 (2014), GC futures + GLD: PM fix shuru hote hi volume + volatility kaafi upar, result publish se bahut pehle; pehle 4 min me jaankar traders ko return ka fayda; shuru ke minute ki trade fix ki disha batati — "kuch case me 90% se zyada"; publish ke baad koi significant asar nahi. UWA press note (6 Oct 2014): 1 min ke andar volume pichhle 20 min ke avg se ~50% upar. (Poora paper paywall — sirf abstract + press note.)
- Aspris, Foley, Grattan, O'Neill (working paper 23 Apr 2015), COMEX 1-min, 14 Feb 2012 – 30 Apr 2015: gold PM fix ke pehle 5 min me ~10 bps chaal, AM ~4 bps; PM run-up publish se ~10 min pehle; naya gold auction 20 Mar 2015 se — sirf 32 din ka data, gold me return / volatility / volume me badlaav nahi (silver me leakage ghati: ~8 → ~3 bps). (PDF ka ~60% verbatim padha.)
- Abrantes-Metz & Metz (2014 draft, Bloomberg ke zariye; LBMA Alchemist 73 me P. Fertig ka jawab): 2001–2013 intraday, 2004 se PM fix (AM nahi) ke dauran asaamaanya pattern, badi chaal zyadatar neeche (kai saal ⅔+, 2010 me 92%). Fertig (LBMA ke liye likha — paksh wala): 15:00 London = NY khulne ke baad, 10:00 NY data release, central bank / miner selling → pattern manipulation ka saboot nahi.
- Humare liye: B45 — sirf volatility / volume khidki (disha wala daava vivaadit), Exness spot par apna naap.
Sources: https://ideas.repec.org/a/wly/jfutmk/v34y2014i11p1003-1039.html · https://www.news.uwa.edu.au/201410067021/research/uwa-research-finds-gold-and-silver-price-setting-open-exploitation · https://acfr.aut.ac.nz/__data/assets/pdf_file/0011/29792/A-Aspris-Towards-a-New-Fix-Version-005-Submit.pdf · https://www.lbma.org.uk/alchemist/issue-73/has-there-been-a-decade-of-london-pm-gold-fixing-manipulation

## 44. Avellaneda & Stoikov (2008) + Guéant, Lehalle, Fernandez-Tapia (2013) — market maker ki inventory ka ganit
- Avellaneda-Stoikov (Quantitative Finance 8(3) 217–224): price bina drift (Brownian), order aane ka chance doori ke saath exponential (A·e^(−kδ)), CARA utility (γ). Reservation price r = s − q·γσ²(T−t) — jitna maal, utna "sahi beech" khisakta hai; kul spread = γσ²(T−t) + (2/γ)·ln(1 + γ/k).
- Simulation (s = 100, σ = 2, T = 1, k = 1.5, A = 140, 1000 raaste) — inventory vs symmetric: γ = 0.1: profit 65.0 / std 6.6 / final q std 2.9 vs 68.4 / 12.7 / 8.4; γ = 0.01: 68.6 / 8.7 / 5.1 vs 68.8 / 12.8 / 8.7; γ = 1: 31.4 / 5.0 / 1.7 vs 44.0 / 11.0 / 5.1. Matlab: thoda profit chhod ke utaar-chadhaav ~aadha; bahut bada γ = profit bahut kam.
- Guéant-Lehalle-Fernandez-Tapia (arXiv 1105.3115, DOI 10.1007/s11579-012-0087-0): wahi model + inventory had ±Q (Q par us side quote band). Exact hal linear ODE system se; lambe samay ka seedha formula: bid / ask doori = (1/γ)ln(1+γ/k) ± ((2q ± 1)/2)·√(γσ²/(2kA)·(1+γ/k)^(1+k/γ)) → skew q ke saath seedha, σ ke saath badhta.
- Humari nazar: GK = do-taraf grid = market maker jaisa; par model trend nahi maanta — trend me ye sirf inventory jhoola kam karega, DD poora nahi rokega. Number simulation ke hain, gold ke nahi.
- Humare liye: B46.
Sources: https://math.nyu.edu/%7Eavellane/HighFrequencyTrading.pdf · https://arxiv.org/abs/1105.3115v5

## 45. Gold ki intraday volatility seasonality — Cai-Cheung-Wong 2001, Batten-Lucey 2007, Smales-O'Grady-Yang
- Cai, Cheung, Wong (J. Futures Markets 21(3) 257–278, 2001), COMEX gold futures: intraday pattern volatility par bada asar; use hata ke high-frequency return me lambi yaad (long memory) wali volatility; 23 US news me employment report, GDP, CPI, personal income sabse bade (sirf abstract padha; sample / frequency abstract me nahi).
- Batten & Lucey (IIIS DP 225, TCD, Jun 2007): gold futures Jan 1999 – Dec 2005, 8:20–15:30, 10-min bin (56,814 quote): tick ginti ~135 (8:20) → ~81 (13:20); Garman-Klass volatility khulne par 0.0000743 → pit band par 0.0000358 (~2.1×, humara hisaab); ARMA-GARCH ARCH 0.346 / GARCH 0.460. Paper "U-shape" kehta hai par number zyadatar girta hua + GLOBEX khulne par uchhaal.
- Smales, O'Grady, Yang (Curtin, VAR-GARCH; saal paper me nahi mila): COMEX tick data 24 Nov 2006 – 31 Dec 2012 (1,532 din), 30-sec bin, 8:30 ET news ke −15 / +45 min: halchal release par uchhalti, ~3 min me normal (return / volatility ~2.5 min); ~10 min pehle chhota uchhaal (Chicago pit khulna); achhi US khabar = gold return minus; zyada volatility = spread chauda, volume kam.
- Humari nazar: sab futures + purana + pit-ghante wala data; aaj 24-ghante spot CFD par apna naap zaroori.
- Humare liye: B47 (+ B30 news khidki chhoti karne ka saboot).
Sources: https://ideas.repec.org/a/wly/jfutmk/v21y2001i3p257-278.html · https://www.tcd.ie/triss/assets/PDFs/iiis/iiisdp225.pdf · https://espace.curtin.edu.au/bitstream/handle/20.500.11937/28039/227202_227202.pdf?sequence=2

## 46. Thomas Bulkowski — "busted" pattern (toota hua W / triangle)
- Paribhasha: pattern apni disha me breakout (close) kare, ≤10% hi chale, phir palat kar doosri taraf ke had ke paar close kare = bust (10% Bulkowski ka apna chuna hua). Doosri taraf 10% se zyada chal jaaye to single bust pakka; beech me phir palte to double / triple bust.
- Bull market, single bust, average chaal (normal vs busted): Adam & Adam double bottom 39% vs 37%; Adam & Eve 43% vs 52%; Eve & Adam 42% vs 51%; Eve & Eve 50% vs 54%; ascending triangle 43% vs 51%; descending 38% vs 54%; symmetrical 34% vs 52% → busted zyada tar behtar chalte hain.
- Busted double bottom ke baad girawat average sirf ~15% (~200 trade) — wo bull market me iska short "shayad samajhdaari nahi" maante hain; short sirf pattern-low ke neeche close ke baad.
- Humari nazar: stocks, din ka chart, % chaal; bust kitni baar hota hai / kitne aage jaate hain — page ke fetched text me nahi. Gold M15 par khud naap + placebo zaroori (B38 ka sabak).
- Humare liye: B48 (B5 / B39 ka agla hissa).
Sources: https://www.thepatternsite.com/BustDoubleBots.html · https://thepatternsite.com/BustedPatterns.html

## 47. Harvey, Hoyle, Rattray, Sargaison, Taylor, Van Hemert — "The Best of Strategies for the Worst of Times" (JPM 2019)
- Sample 1985–2018: US ke 8 sabse bade share girawat + 3 recession. Puts sabse bharosemand par sabse mehenge; bonds positive carry par bharosa kam; gold aur credit protection beech me.
- Time-series momentum (futures, 1 / 3 / 12 mahine, ~10% vol): 1M aur 3M signal girawat me 100% hit rate, 12M kaafi kam (recession me 67%); 3M signal ka kharcha ~0.6–0.8% / saal. Long / short quality bhi 100%.
- Recession me gold sabse kamzor hedge (~13% market girawat ke saamne ~1.1% / saal).
- Humari nazar: share-portfolio ka hedge, gold grid ka nahi; maine sirf Alpha Architect ka part-2 summary padha (part-1 page nahi khula). Idea ka saar: ek-taraf lambi chaal me **tez** trend-follow sasta beema.
- Humare liye: B49 (GK + chhota trend leg). Lab v0.9.20 ke 6-saal naap ne dikhaya ki GK ka asli dushman trend saal hai.
Sources: https://alphaarchitect.com/crisis-proof-your-portfolio-part-2-2/ · https://people.duke.edu/~charvey/Research/Published_Papers/P140_The_best_of.pdf

## 48. Lee & Mykland (RFS 2008) + Chen-Clements-Urquhart (JFEC 2023) + Christensen-Oomen-Podolskij — jump pakadna aur jump ka jhund
- **Lee-Mykland test:** L(i) = bar ka log return ÷ σ̂, jahan σ̂² = pichhle K−1 return ka bipower variation (lagataar do |return| ka guna, ausat). Bina jump L ≈ N(0, 1/c²), c = √(2/π) ≈ 0.798. Had: (max|L| − C_n) ÷ S_n ka Gumbel jaisa vitran; C_n = √(2 log n)/c − (log π + log log n) ÷ (2c √(2 log n)), S_n = 1 ÷ (c √(2 log n)); 1% par β* = −log(−log 0.99) = 4.6001. Sujhaya K: 1 hafta 7, 1 din 16, 1 ghanta 78, 30-min 110, 15-min 156, 5-min 270 (sabse chhota valid K).
- Simulation (5% level, 1,000 baar): 15-min par galat ghanti 3.5e-6 (const vol) / 8.9e-5 (stoch vol); pakad: 1σ jump 99.6%, 0.1σ jump 98.2%; din ke data par 0.1σ jump sirf 2.6% → **intraday data zaroori**.
- Empirical (NYSE 3 stock + S&P 500, Sep–Nov 2005): stock me jump zyada aur bade, zyadatar bina-tay khabar par; index ke jump FOMC / macro report par.
- **Chen, Clements, Urquhart (J. Financial Econometrics 22(3), 2023, marked Hawkes):** stock aur index dono me jump self-exciting; positive / negative price jump aur variance jump ek doosre ko alag-alag badhate; clustering ausatan **2.5–6 ghante** (high-frequency). (Branching ratio / half-life page par nahi mila; Reading wala PDF bot-block.)
- **Christensen, Oomen, Podolskij ("Fact or friction", arXiv 2602.10925, 2014 working paper):** tick data + pre-averaging par jump kul variation ka sirf ~1%; 5-min par aam paper 4–15% batate (unke apne table: DJIA stock 1.3% tick / 7.3% 5-min / 11.9% 15-min; currency 0.4% / 8.3% / 9.2% — ye hissa summary se). Matlab: 5 / 15-min ka "jump" aksar **volatility ka jhonka / liquidity jhatka** hota hai.
- **Kanniainen & Yue (arXiv 1901.02691):** SPY 15-min (2001–13) par 0.12 jump / din; 89% pehle aadhe ghante me (raat ki khabar) → jump khabar ke saath aate, par har khabar jump nahi deti.
- Humari nazar: GK ke liye asli jump aur volatility burst dono khatarnaak — isliye 15-min wala "kachcha" flag bhi kaam ka ho sakta; par clustering ke number gold ke nahi. Bacry-Mastromatteo-Muzy survey (arXiv 1502.04592): exponential Hawkes λ(t) = μ + Σ φ(t − t_i), φ = αβ·e^(−βt) → branching ratio = α (< 1 zaroori), half-life = ln2 / β — gold par khud fit karke "kitni der" naap sakte.
- Humare liye: B50.
Sources: https://www.scheller.gatech.edu/directory/research/finance/lee/pdf/leemykland08.pdf · https://www.inet.ox.ac.uk/publications/modeling-price-and-variance-jump-clustering-using-the-marked-hawkes-process · https://arxiv.org/pdf/2602.10925 · https://arxiv.org/pdf/1901.02691 · https://arxiv.org/pdf/1502.04592 · https://orca.cardiff.ac.uk/id/eprint/107374/1/QF-SI-HP-004-Full.pdf (Khashanah-Chen-Hawkes, QF 2018: 1–2 min jump detector Med9RV, subah jump zyada — number kam)

## 49. Bailey, Borwein, López de Prado, Zhu — "The Probability of Backtest Overfitting" (J. Computational Finance)
- **CSCV (combinatorially symmetric cross-validation):** matrix M = T observation × N configuration ka P/L; S (sam, jaise 16) tukde; har S/2 ka jod in-sample, baaki test (C(16,8) = 12,870 jod); IS-best config ka test me relative rank ω = rank ÷ (N+1), logit λ = ln(ω ÷ (1−ω)); **PBO = λ ≤ 0 wale jod ka hissa** (IS-best test me median se neeche). Har aadha ek baar train, ek baar test (symmetric).
- Aur naap: performance degradation (IS vs OOS scatter, dhalaan aam taur par minus), P(OOS loss), stochastic dominance (IS-chuna vs sab config).
- Udaharan (paper ka text): overfit strategy — IS Sharpe 1 se 3, 100% IS Sharpe plus, par ~78% OOS Sharpe minus, **PBO 74%**. Aam had: PBO > 0.05 = reject. Asli strategy ke udaharan me OOS loss ka chance ~3% (PBO ka figure text me aapas me ulta — 4% / 0.04% — isliye nahi likha).
- Seemaayein (summary se, pakka nahi): cost / look-ahead galti nahi pakadta; sample ke bahar structural break nahi; bahut milte-julte achhe config par bhi PBO uncha; saare trial dikhane zaroori; PBO ko objective mat banao. Hold-out (ek baar 60/40) chhote sample me kamzor — Weiss-Kulikowski: 1,000 observation se kam par hold-out nahi.
- Humari nazar: Lab ka walk-forward 60/40 = ek hi hold-out; 101 din = ~70 trading din → bahut chhota. Dukascopy 6 saal (~1,500 din) par CSCV chal sakta. MinBTL / Deflated Sharpe ka formula is paper ke padhe hisse me nahi mila (companion paper — aage).
- Humare liye: B51.
Sources: https://escholarship.org/content/qt4w1110bb/qt4w1110bb.pdf · https://papers.ssrn.com/abstract=2326253

## 50. 52-hafte High "anchor" — George-Hwang momentum commodity aur gold me
- **Zhang & Urquhart**, "Do momentum and reversal strategies work in commodity futures? A comprehensive study", Review of Behavioural Finance 12(4) 2020: 29 S&P GSCI futures (6 energy, 10 metal, 13 krishi / pashu), mahine-wise, Jan 1979 – Oct 2017, 189 formation / holding khidki (1–60 mahine). Abstract: momentum profit "statistically aur economically significant", holding badhne ke saath badhta; 189 khidki me **koi significant reversal profit nahi**. Strategy: JT momentum, **GH = price ÷ pichhle J-mahine ka high**, aur pairs. Palat sirf bahut lambe (30+ mahine) holding par. Gold ka alag strategy nateeja nahi. (Table ke return / t-stat number sirf summary se mile — PDF me verify ke bina yahan nahi likhe.)
- **Bianchi, Drew & Fan**, "Commodities momentum: A behavioral perspective", J. Banking & Finance 72 (2016): abstract — 52-hafte high / low proxy wala niyam cost ke baad bhi significant profit, aur aam momentum se **behtar predictor**; term structure / hedging pressure se sirf aadha-adhura samjhaaya.
- **Laubsch, Smales & Vo**, J. Behavioral Finance 26(3) 2025 (12 commodity futures, CFTC COT): 52-hafte **high par trading dheemi** (anchor), **low par tez**; commercial ulta (contrarian), non-commercial momentum; market timing kam. **Smales**, Commodities 1(1) 2022 (makka / soya / gehu): high par wahi dheemapan, non-commercial ki short positions me zyada.
- **SentimenTrader (J. Goepfert, 2 Oct 2024)** — gold: 252 din me 37 naye 52-hafte high (2020 jaisa daur). Purane aise daur ke baad aam taur par tezi jaari: 1-mahine ke top tak median 16 din / +4.3%, 3-mahine ke top tak 58 din / +18.5%; top ke paas sirf "kuch baar" (Feb 2003). Table image me (padhi nahi), cases ki ginti nahi, page par subscription promo → sirf ishaara.
- Humare liye: B52 (PTH ≥ 0.97 par SELL side freeze; 2023–25 trend saal ka ilaaj B20 / B49 ke saath).
Sources: https://core.ac.uk/download/266983436.pdf · https://econpapers.repec.org/RePEc:eee:jbfina:v:72:y:2016:i:c:p:133-150 · https://econpapers.repec.org/RePEc:taf:hbhfxx:v:26:y:2025:i:3:p:391-405 · https://ideas.repec.org/a/gam/jcommo/v1y2022i1p2-17d844212.html · https://sentimentrader.com/blog/golds-historic-run-of-new-highs

## 51. Cheevirot, Smanchat, Nuchitprasitchai — ML grid + "soft martingale" + DD dichotomy (Algorithms 19(6) 442, 1 Jun 2026)
- CatBoost har H1 bar grid ki side chunta (prob < 0.5 = BUY grid, warna SELL); label = grid ko 15 bar aage simulate karke. Lot seedhi **linspace(1, 5, 10)** — 2× doubling ki jagah narm. Ulti chaal par na-bhare order cancel. Trend filter / re-centering / stop **nahi**.
- Data: EURUSD H1, in-sample Jan 2018 – Jun 2024, out-of-sample 20 Nov 2024 – 19 Nov 2025 (~38M tick, 99% quality), 1.0 pip cost, 1:500, $1,000. OOS: 444 trade, jeet 65.77%, PF 2.85, abstract me 442.6% saalana; **max balance DD 13.98%, max equity DD 79.97%, DDR 5.72**. Lekhak: "methodological demonstration", ML catastrophic DD nahi hatata, equity kill-switch sujhaate.
- Seekh: (1) narm (linear) seedhi = B53; (2) **equity DD ÷ balance DD** grid ka chhupa khatra naapta — Lab scorecard (B26) me jodna; (3) side chunne ka ML = B7 meta-labeling jaisa (pehle se).
- Humare liye: B53.
Source: https://www.mdpi.com/1999-4893/19/6/442/htm

## 52. Amaya, Christoffersen, Jacobs, Vasquez — realized skewness (JFE 118(1) 2015) + Finta & Ornelas — commodity moments
- Har din 5-min log return (78 / din, US stocks): RSK = √N·Σr³ ÷ RV^1.5, RKU = N·Σr⁴ ÷ RV²; hafta = Wed–Tue ka average. Jan 1993 – Sep 2008, TAQ, ~2.05M firm-week.
- Published abstract: kam-skew minus zyada-skew portfolio agle hafte **19 bps (t 3.70)**, Fama-French / Carhart se nahi samjhaya jaata; kurtosis plus "par hamesha significant nahi"; volatility ka koi asar nahi. (2013 working paper: 24 bps, t 3.65.)
- Finta & Ornelas (SMU + Banco Central do Brasil, 2008–16, 8 futures incl. gold, 21-din ke 5-min realized moments + 1-mahine options ke implied moments): implied skew sabse mazboot (cross-section 17.2% / saal, vol 28%); **gold: realized skew coefficient 0.001, t 1.68 (kamzor); implied skew t 1.93 / controls ke saath 2.18;** 2–3 mahine par nahi. Realized-skew portfolio −9.4% (significant nahi).
- Humare liye: B54 — disha ke liye nahi, "chaal ka aakar" (ek-taraf jhatke / moti poonch) naap ke liye; gold par pehle khud naapna.
Source: https://econpapers.repec.org/RePEc:eee:jfinec:v:118:y:2015:i:1:p:135-167 · https://repec.econ.au.dk/repec/creates/rp/13/rp13_41.pdf · https://skbi.smu.edu.sg/sites/skbi.smu.edu.sg/files/Research/Commodity%20Return%20Predictability%20FULL%202022..pdf

## 53. Sokolovsky & Arnaboldi — swing extrema par palat ya paar (arXiv 2009.09993, v2 May 2021)
- S&P 500 E-mini tick data (ESH2017–ESM2019, 11 contract, active ghante), 500-tick window peak detection → har local High / Low ko "rebound" ya "crossing" label. CatBoost, 24 price-level + 10 market-shift (order flow) feature + RSI / MACD, contract N par train, N+1 par test, Wilcoxon + Bonferroni.
- Nateeja: precision 0.19 vs baseline 0.18 (7 tick, p < .001), 0.18 vs 0.17 (11 tick, p .053), 0.17 vs 0.16 (15 tick); **koi effect size significant nahi**; order-flow + price feature milane se bhi farak nahi. Lekhak: "ready-to-trade strategy" nahi; kabhi profit, lagatar nahi. Placebo / shuffle test nahi.
- Seekh: swing / structure level par palat ka andaaza feature jodne se bahut kam sudharta — asli kaam ka number **base rate** hai; har structure filter (B4 / B5 / B41 / B48) ko base rate + placebo se tolna.
- Humare liye: B55 (deep bounce sirf pakke swing par + swing base-rate table).
Source: https://arxiv.org/pdf/2009.09993v2

## 54. Ernest Chan — Conditional Parameter Optimization (CPO), blog 1 Apr 2021 (PredictNow.ai)
- Aam (unconditional) optimization: fix / badhta train set ya rolling walk-forward — regime badalne par der se jawab. CPO: random forest + boosting; input = bazaar ke bahut se features + strategy ki setting; target = us setting se agle din ka return. Roz latest features ke saath saari setting combinations → sabse achhe andaaze wali setting kal ke liye. Feature selection cMDA (cross-validation me); minute features din me sum / mean / max / min se jode; retrain tab jab naya data purane ka 10% se zyada.
- Test: **GLD (gold ETF), Bollinger mean-reversion** — saalana return 17.29% → 19.77%, Sharpe 1.947 → 2.325, Calmar 0.984 → 1.454 (unconditional vs conditional). Post me tareekh, train / test bantwaara, cost, trade ginti, max DD nahi (paper alag form se milta hai — nahi padha). Vendor post (lekhak ki company ka product).
- Humare liye: B56 — GK ki setting roz badalna (gap / deep bounce / START) features se; B51 PBO ke bina bharosa nahi.
Source: https://epchan.blogspot.com/2021/04/conditional-parameter-optimization.html

## 55. Filimonov & Sornette — intraday ε-drawdown aur "Dragon-Kings" (arXiv 1407.5037)
- ε-drawdown (Johansen-Sornette 2010): drawdown tab tak jab tak running extreme se ulti chaal δ ≤ ε = ε₀·σ; σ = pichhle trading din ke 30-sec log return ka RMS (khulne ka shor bachane ko); ε₀ = 1 chuna, nateeja "kam se kam 2× ke farak tak" same. Run non-causal (ant baad me pata).
- Data: 20 liquid index futures (ES, NQ, DJ, DAX, CAC, FTSE, NIKKEI, HSI …), tick → 30-sec, Jan 2005 – Dec 2011, sirf active ghante. Null model: din ke andar return shuffle.
- Nateeja: normalized drawup / drawdown ki poonch α ≈ 4–5 (aggregate drawdown ~4.64, drawup ~5.01), log-return 3.5–4.5 — run ki poonch return se patli (lekhak: "paradox", samjhaaya transient correlation + dragon-king se). Sabse bade run power law se bhi upar ("dragon-king") — ek bade return se nahi, lagatar return ke jhund se; DK-test (p₀ = 0.1, top 200 run) me ~11 drawdown + 4 drawup (6 May 2010 flash crash ES / DJ / NQ; CAC 27 Dec 2010) — ye ginti section maine poora nahi padha (summary se).
- Humare liye: B57 — GK basket ka khatra = lamba ek-taraf run; volatility-normalized run gauge + percentile se freeze / max level.
Source: https://arxiv.org/pdf/1407.5037 · https://ar5iv.arxiv.org/html/1407.5037

## 56. Market Profile "80% rule" (Value Area) — dava 80%, naap kam (idea NAHI banaya)
- Niyam: kal ka Value Area (~70% volume / TPO); din VA ke bahar khule, phir andar aaye aur do 30-min period andar tike → VA ke doosre kinare tak jaane ka "80%" chance. 80% kisi naap se nahi, Dalton ki reports / forum dava.
- Asli naap (ES, RTH, ~1,000 din, forum backtest 2012): neeche se andar aaye: 20/23 = 87% (dheela niyam); sakht niyam pichhle 4 saal 5/8 = 62%; upar se andar aaye: 6/12 = 50%. Sample bahut chhote; ek anaam TradeStation test ~62%. Gold par koi naap nahi.
- Faisla: B35 (Initial Balance) jaisa hi Market Profile — alag idea nahi; agar kabhi Lab me B35 chale to VA re-entry ek extra column (sample chhota, placebo zaroori).
Source: https://nexusfi.com/a/concepts/80-percent-rule · https://nexusfi.com/showthread.php?p=910061

## 57. Explosive / bubble test gold par — BIS (Dec 2025), Figuerola-Ferretti & McCrorie (JoEF), Skrobotov review (arXiv 2207.08249)
- BIS Quarterly Review box "Bubble conditions in US equities and gold?" (8 Dec 2025): BSADF (Phillips-Shi 2020 ka tareeka — endpoint fix, shuru-bindu peechhe khisakta, right-tailed ADF ki sequence). S&P 500 aur gold dono "haal ke mahino me explosive territory me"; kam se kam 50 saal me pehli baar dono saath. Oonchi test value ke baad aksar kamzor / minus return; par test phootne ka samay nahi batata. Gold ETF 2025 ki shuruaat se NAV par premium. Window / frequency text me nahi (graph padh nahi paaye).
- Figuerola-Ferretti & McCrorie, "The shine of precious metals around the global financial crisis" (J. Empirical Finance; accepted Mar 2016): PSY GSADF / BSADF, weekly COMEX spot + front futures, gold / silver / platinum / palladium, 2000–2013 (729 hafte). Chaaron me "chhote, significant mildly explosive daur"; gold ke daur (summary se): 2006 basant, Dec 2007 – Apr 2008, 2011 (Apr–Jun, Jul–Dec); 13-hafte min had par 2 daur, 26-hafte par koi nahi. Constant volatility maanna galat → wild-bootstrap cv (2.069 / 2.282 / 2.664 at 10 / 5 / 1%). Lekhak: crisis ke aas-paas bubble ka saboot kamzor. Pehle ke gold papers (Zhao 2015, Long 2016) lambe daur bataate (2007–08, 2010–12/13).
- Skrobotov review (May 2022): min window τ₀ = 0.01 + 1.8/√T (PSY 2015); PSY sequential testing me size control nahi; leverage effect me nakli bubble (Monschang-Wilfling 2020); shuru ki tareekh der se (Harvey et al. 2020a); volatility break par SADF oversized (Harvey et al. 2016) → ilaaj wild bootstrap (e* = w·Δy, w ~ N(0,1), k = 0), sieve bootstrap, WLS-SBZ, time-transformed ADF (bina bootstrap).
- Humare liye: B58 — GK ka 2025 ka bada loss BIS ke "gold explosive" daur se mel khata; D1 BSADF + bootstrap cv se ulti side freeze.
Source: https://www.bis.org/publ/qtrpdf/r_qt2512t.htm · https://research-repository.st-andrews.ac.uk/bitstream/10023/11634/1/McCrorie_PreciousMetals_JoEF_AM_updated.pdf · https://arxiv.org/pdf/2207.08249

## 58. Robert Carver — "Clustering trading rule p&l" (qoppac, 12 May 2023)
- Apne saare trading rule variations ka portfolio P&L (instrument weight ke saath, cost se pehle) correlation se cluster kiya, N = 2 … 11 group. Mukhya baat: **tez momentum rule doosre tez rule se zyada milte, apne hi dheeme version se kam** — cluster "speed" se bante, rule family se nahi. Final hierarchy: divergent rule ke 6 speed group + convergent (mean reversion, skew, carry). Production weight heuristic, performance nahi dekhta. In-sample, bina cost; correlation / Sharpe ke number page par nahi.
- Humare liye: B59 — GK ki ek "best" setting ki jagah alag raftaar (gap) ke 2–3 grid chhote lot me; pehle naapo ki bure dino me unka correlation kam hai ya nahi.
Source: https://qoppac.blogspot.com/2023/05/clustering-trading-rule-p.html

## 59. Yeh, Hsieh, Huang — "Flexible Grid Trading Model" ANN + SSO (arXiv 2211.12839, ~2022) — B22 / B46 ka halka saathi
- Upar aur neeche ke grid ka spacing ratio aur ginti alag-alag (flexible grid), SSO se tune, FNN / LSTM se andaaza. 5 index (S&P 500, Nasdaq, Dow, Euro Stoxx 50, Shanghai) 2011–2022. Fix parameter table: S&P flexible ROI 31.69% / 43.73% vs equal-distance 27.93% / 39.56% vs equal-ratio 22.23% / 30.17%; Shanghai par flexible bhi −33.9% / −13.0%. Fee rate ka sirf constraint (step > fee), asli cost number nahi; LSTM wala Nasdaq par DD 49% (summary se, verify nahi). Gold / forex nahi.
- Humare liye: naya idea nahi — "upar-neeche alag gap" pehle se B22 (Alpha Engine) / B46 (inventory skew) me; ye sirf ek aur ishaara ki symmetric grid zaroori nahi. Number index aur bina cost — kamzor.
Source: https://www.arxiv.org/pdf/2211.12839

## 60. Safari & Schmidhuber — "Trends and Reversion in Financial Markets on Time Scales from Minutes to Decades" (arXiv 2501.16772v1, 28 Jan 2025)
- Trend strength φ = normalized excess return ka weighted jod (weights ka square-sum 1 → φ t-stat jaisa, ±2.5 clip; weight n·e^(−2n/T)). Model: R(t+1) = a + b·φ + c·φ³ (+ intraday d·φ⁵ + e·sign(φ)). Bootstrap error (5000 sample).
- Daily (Table 3, 24 futures, 1990–2020, ~20 lakh pair): b = 1.29% ±0.43 (t 3.0), c = −0.62% ±0.23 (t 2.7); OOS adj. R² 1.03 bp (aggregate 3.98 bp). Trend sirf kuch din se 1–2 saal tak chalta; b ka peak 3–12 mahine; b dashkon me kamzor hua.
- Intraday (Table 5, minute futures 2010–23, Table 4 me gold / crude / natgas / soybeans + index / bond / FX; horizon 2–16 min): b = −0.912% ±0.067 (t −13.6), c = +0.259% (t 4.6), e = −0.282% (t −12.5) → minute scale par palat, tez chaal me palat kamzor. Ghante+ (Table 6 — sirf summary se, verify nahi): b = +0.132%, c = −0.039%.
- Abstract: trend regime kuch ghante → kuch saal; usse chhote aur bade paimane par reversion. Gold ka alag number nahi mila.
- Humare liye: B60 — GK ka minute-scale edge saboot ke saath; ghante ka "madhyam" trend sabse khatarnaak, bahut tez trend palat zone.
Source: https://arxiv.org/html/2501.16772v1

## 61. Acar, Lequeux, Ritz — "Timing the highs and lows of the day" (BNP, LIFFE Equity Products Review Q2 1996) + onlyvix blog (2015)
- FTSE-100 future tick data Jul 1992 – Sep 1995, 38-min bar. Random walk me High / Low ka samay arcsine law (Feller) — U shape. Data me extreme shuru / aakhir me random se zyada: pehle bar me High ~32%, Low ~33%. High-Low ka faasla: random walk peak ~266 min, data peak aakhri bin 456 min, poonch moti. Volume / volatility ka din ka pattern ek wajah (cause saaf nahi). Koi trading niyam / cost nahi.
- onlyvix (25 Mar 2015): S&P lows / highs U-shape; farak uneven activity se; comment: DAX me Low aksar High se pehle; ETF 10 saal: sabse zyada extreme 9:30 / 10:00 bin. Numbers sirf chart me.
- Humare liye: B61 — gold ke 24-ghante din par "extreme kis ghante" + conditional P table = naya high / low structure gauge (samay se).
Source: https://www.financnik.cz/forum/uploads/monthly_2010_11/acar-emmanuel-timing-the-highs-and-lows-of-the-day.pdf · https://onlyvix.blogspot.com/2015/03/high-low-timing-patterns.html

## 62. Gold price discovery — COMEX futures vs London spot (Hauptfleisch-Putniņš-Lucey JFM 2016; Sehgal-Sobti-Diesting JFM 2021) + Batten et al. "Stylized facts of intraday precious metals" (PLoS ONE 2017) — idea NAHI, sirf seekh
- Hauptfleisch et al. (1-second midquote, 1997–2014, 3,872 din): COMEX futures aage — Information Leadership Share 1997 ~66%, 2002–07 80%+, baad me ~66%; har saal > 50%. 2007 (Globex) ke baad ghante-wise koi saaf pattern nahi. NFP futures me shor badhata; AM fix ke aas-paas London tez. Lead seconds ke paimane ka → retail MT5 grid ke liye pakadna mumkin nahi (futures feed + latency).
- Sehgal-Sobti-Diesting (2010–18, abstract): futures global leader, 2016–18 me ETF / spot ne NY / Shanghai me chunauti di; leadership liquidity, jump, attention se badalti.
- Batten et al. (gold 5-min, 2000–2015): kurtosis 85.4, skew −0.6; volume n-shape 11–17 GMT; volatility ~12–14 GMT tak halka upar phir neeche; return aur volatility ulta judte (girawat ke saath volatility) — B47 / B54 ka saathi. Gold-silver lead-lag ka koi paper nahi mila.
Source: https://opus.lib.uts.edu.au/bitstream/10453/41414/4/GoldILS%20JFutMkt%20Forthcoming.pdf · https://ideas.repec.org/a/wly/jfutmk/v41y2021i7p1092-1123.html · https://reading-clone.eprints-hosting.org/79175/1/BattenLuceyMcGroartyPeatUrquhart2017.pdf

## 63. Gold aur dollar — ek-saath ka rishta, lead nahi (Rahul S. P. 2026; Madani-Ftiti 2021; Beckmann-Czudaj-Pilbeam 2015)
- Rahul S. P., "Cross-Asset Lead-Lag Dynamics" (personal page, Mar 2026, peer-review nahi): MT5 M1 90 din, XAUUSD vs DX.f (DXY), XAGUSD, NAS100, USDJPY, VIX. Gold–DXY Pearson **−0.28** (Spearman −0.26), London −0.37, Asia −0.18; silver +0.77. DXY 1-min lag: in-sample R² +0.0003, **out-of-sample −0.005** → lekhak: lead nahi, "ek-saath price" hota. Rolling correlation khidki ke saath badalta. Trading niyam test nahi.
- Madani & Ftiti, "Is gold a hedge or safe haven against oil and currency market movements?" (Annals of OR 313(1) 2022, online Nov 2021): 5-min, 23 May 2017 – 12 Mar 2019, 35,608 obs; q-DMCA (q = 2 aam, q = 4 bade jhatke): gold vs USD/EUR har scale par ulta (summary: lagbhag −0.41 … −0.53 aam, bade jhatkon me bhi ulta) → abstract: currency ke bade jhatkon me gold "strong safe-haven". Lead-lag / news nahi dekha. (Beech ka text model-summary se — number verify karna baaki.)
- Beckmann, Czudaj & Pilbeam, "Causality and volatility patterns between gold prices and exchange rates" (NAJEF 34, 2015): daily 1979–2013, GARCH-in-mean SVAR — dollar girne ke **baad** dollar-gold chadhta (din ke lag par), cointegration nahi.
- Humare liye: B62 — lead ka sahara nahi; sirf "abhi ki gold chaal dollar ke saath hai ya akele" ka gate (hypothesis, Lab naap se pehle saboot nahi).
Source: https://rahulsp-research.pages.dev/papers/cross-asset-lead-lag · https://pmc.ncbi.nlm.nih.gov/articles/PMC8566682 · https://openaccess.city.ac.uk/id/eprint/12669/1/NAJFEaccepted.pdf
- Kaam ka nahi: Shi, "Gold and Dollar … Sentiment-Based GARCH-MIDAS" (Atlantis MIED 2025) — gold ka frequency saaf nahi, abstract 18.7% vs text 23.6% (aapas me ulte), DXY correlation nahi → bharosa nahi. https://www.atlantis-press.com/article/126016367.pdf

## 64. Conformal prediction se risk band — TCP (Aich-Aich-Jain, arXiv 2507.05470 v6, Jan 2026) + Canete (PMLR 204, COPA 2023)
- TCP: daily log-return, S&P 500 / BTC / gold, Nov 2017 – May 2025; rolling w = 252 (192 train / 60 calibration), gradient-boosted quantile model, score s = max(q_lo − r, r − q_hi, 0), had C = (1−α) quantile; TCP-RM = Robbins-Monro se C ko har miss / hit par sudhaar (γ_t = γ₀/(1+λt)^β). 95% target: S&P TCP **0.9523** (chaudaai 5.21) vs ACI 0.874, QR 0.832, GARCH 0.827; **gold TCP 0.9427** (4.74) vs GARCH / QR ~83%; 5% VaR exceedance 69 vs ~72 umeed (sirf TCP pass Kupiec / Christoffersen). 2020 crash (55 din): TCP / GARCH 0.80, ACI 0.56. Lekhak: sirf "local" guarantee, achanak regime badalne par der. (Section 5–6 ke number page ke summary se — table khud verify karni.)
- Canete (Chicago): SPY realized vol (Garman-Klass jaisa), VIX se forecast, ACI γ = 0.2, weighted quantile (k = 2/126); 90% target par coverage **89.85%** (BASE) / 89.87% (SKEW score), 2006–2023, 4,223 din; GARCH baseline nahi.
- Humare liye: B63 — GK ke START / deep bounce ke liye "agle 60 min ki 95% range" ki khud-sudharti had (B29 EVT ka adaptive saathi); Signal AI me SL / LIMIT doori ka imaandar band.
Source: https://arxiv.org/html/2507.05470v6 · https://proceedings.mlr.press/v204/canete23a/canete23a.pdf

## 65. Gold ke weekend gap — 509 Somvaar open (Polikarpov, MQL5 blog 781610, 21 Nov 2026) + Kondratev script (783399, 7 Dec 2026)
- Polikarpov: XAUUSD H1, FreshForex-MT5, 9 Jan 2017 – 16 Nov 2026, 509 open. Gap = 36+ ghante ruk ke pehla H1 open − aakhri close; fill = baad ka koi H1 bar us close ko chhue; ADR = 14 din. Median $1.03 (4.6% ADR), P90 $9.63 (21%), P95 $18.67 (40%), max −$80.63 (13 Apr 2026); 53% upar khule. Fill (1h / 24h / 5 din): < 0.05 ADR (272) 83 / 97 / 98%; 0.05–0.10 (107) 67 / 90 / 95%; 0.10–0.25 (85) 39 / 81 / 89%; > 0.25 (43) 2 / 42 / 70%; sab 65 / 88 / 94%. Saal median / P90 / 24h fill: 2017 $0.62 / $3.78 / 78% … 2024 $1.49 / $5.88 / 90%, 2025 $2.54 / $11.07 / 87%, 2026 $15.21 / $37.28 / 72%; $20+ ke 19 gap me 14 = 2026. Koi niyam backtest nahi, spread nahi; Golden Sniper XAU promo + 2 free indicator.
- Kondratev: sirf MQL5 script (gap ÷ 20-din range, 104 hafte, 24h fill) — koi number nahi; sujhav: Friday close se pehle pending hatao / weekend par lot chhota; LUXA EA promo.
- Humare liye: B64 — 2026 me weekend gap GK ke L8 doori (~$6.4) se bada; bada gap jaldi nahi bharta → Friday START band + Somvaar bada-gap freeze. Pehle Lab me naap.
Source: https://www.mql5.com/en/blogs/post/781610 · https://www.mql5.com/en/blogs/post/783399

## 66. Kaminski & Lo — "When Do Stop-Loss Rules Stop Losses?" (J. Financial Markets 18, 2014, 234–254)
- Niti S(γ, δ, J): J-avadhi ka cumulative return −γ se neeche → bahar (cash); ek-avadhi return ≥ δ → wapas. Stopping premium Δµ = p_o (r_f − E[r | bahar]).
- Prop. 1 random walk: Δµ = −p_o·π → hamesha ≤ 0. Prop. 2 AR(1): Δµ/p_o = −π + ρσ + η → kaafi shart ρ ≥ SR; ρ < 0 (palat) me pehle-order par nuksaan. Prop. 3 regime-switching: premium ≥ 0 tabhi jab bure daur ki pakad ki accuracy had se upar (do daur ke mean ka farak jitna bada, had utni neeche).
- Data: IMM S&P 500 + CBT 10Y futures, daily 5 Jan 1993 – 7 Nov 2011 (S&P Sharpe 0.37, max DD 26.62%). γ −1.5 … −0.5 SD, khidki daily (3,1) se quarterly (600,60) tak: chhoti avadhi par bade range me premium minus; 1 mahine se lambi par plus mumkin; exit had re-entry se zyada maayne. Intro ki ek calibration: return +1.5%, vol −5%, Sharpe ~20% tak. Cost nahi (κ = 0). (Pre-review copy Jun 2013 padhi.)
- Humare liye: B65 — GK palat ka daav, isliye palat-mode me stop / basket-cut nuksaan (B37 FAIL ka ganit); stop / freeze sirf jab basket ke paimane par ρ ≥ SR.
Source: https://dspace.mit.edu/bitstream/handle/1721.1/114876/Lo_When%20Do%20Stop-Loss.pdf · https://econpapers.repec.org/RePEc:eee:finmar:v:18:y:2014:i:c:p:234-254

## 67. Laurent Bernut — Floor / Ceiling regime ("Algorithmic Short Selling with Python", Packt, ch. 5)
- Floor / ceiling = HH-HL ki variation, par do me se sirf ek shart: bear = koi swing High peak se "kaafi" neeche; bull = koi swing Low bottom se "kaafi" upar. Swing lagaatar hone zaroori nahi; side-ways ke baad bhi ek neecha swing High kaafi. Lekhak: har timeframe / asset par chalta (daava).
- HH-HL par lekhak: teen shart kram se chahiye → "sirf saaf-suthre market me" chalta, dikhne jitna statistically mazboot nahi; fayda = saaf entry / exit.
- Tulna: SPY par floor / ceiling bull regime pehle swing Low se ab tak, pandemic girawat me bhi nahi toota → "jitna ho sake utna sthir"; agla vaakya maanta ki ye kam-pratikriyaashil lag sakta (baaki locked). Breakout / MA se tulna, whipsaw number — locked hisse me, nahi padhe.
- Quantra forum (2019, course code): ceiling test = (swing High − top) ÷ stdev ≤ −1.5 → regime −1; floor ulta → +1; floor dhoondhte waqt swing High ignore, ceiling me swing Low. 1.5 ka aadhar: normal me ~80% cumulative (staff khud maante return normal nahi).
- Humare liye: B66 — GK ke liye side gate jo dheere palatta (range me kam rok-tok), trend me us side L5+ / START band. Swing pehchaan + σ humein khud tay karna.
Source: https://packt-plus-non-live.prod.packtpub.com/en-br/product/algorithmic-short-selling-with-python-9781801815192/chapter/regime-definition-5/section/the-floorceiling-method-ch05lvl1sec36 · https://packtpub.com/en-au/product/algorithmic-short-selling-with-python-9781801815192/chapter/regime-definition-5/section/higher-highshigher-lows-ch05lvl1sec35 · https://packtpub.com/en-in/product/algorithmic-short-selling-with-python-9781801815192/chapter/regime-definition-5/section/methodology-comparison-ch05lvl1sec37 · https://quantra.quantinsti.com/community/t/short-selling/22657

## 68. CUSUM / SPRT se "EA ka edge ghisa?" — Njoroge (MQL5 24470, Nov 2026), Baron-Yashchin (IBM), MQL5 forum 508335, Tang-Han (arXiv 2303.04628)
- Njoroge, "MetaTrader 5 ML Blueprint (Part 25): Live Monitoring" (5 Nov 2026): Wald SPRT jaldi "healthy" maan ke ruk jaata → Page ka reflecting CUSUM (0 par deewar) lagataar nigrani ke liye. LLR win / loss par, p0 0.485, p1 0.385. Default h 2.77: ARL0 738 trade (713–763), ARL1 98.5 (96.2–100.8). Calibrated h 4.32 (~5% jhootha alarm / 300 trade): ARL1 173; 10-point girawat 88.4% run me pakdi, median deri 119 trade vs posterior-niyam 53.9% / 194. Posterior > 0.95 ek baar dekhna 5.2% jhootha, har trade ke baad 33.4%. 3-saal simulation: CUSUM 83.6% vs profit-factor trend 20.4%. Asli data: EURUSD H1 RSI(14) palat niyam, 820 trade (466 itihaas 2018–21: jeet 48.5%, PF 0.92 spread ke baad; 354 "live" replay 2022–24) — alarm nahi (article ka aakhri hissa summary se padha). Ek strategy, zyadatar simulation; lekhak consulting promo.
- Baron & Yashchin (IBM, Appl. Stoch. Models Bus. Ind.) — sirf abstract: CUSUM diye jhoothe-alarm dar par sabse tez (optimal), excess return ke distribution par mazboot; benchmark-jaisa pradarshan ~40 mahine me, kharab usse tez.
- MQL5 forum 508335 (M. Schouten, 14 Apr 2026 + jawab): trade nateeje par rolling CUSUM vs backtest mean (~4σ); had bootstrap / Monte Carlo se 1% / 5% jhootha alarm par; R-multiple me naapo; do khidki (~20 aur 100+ trade): sirf chhoti = mausam, dono = edge ghisa; MAE / MFE drift bhi dekho. Number nahi.
- MQL5 23043 (U. K. Iorkumbul, Jul 2026): CUSUM keemat ke standardized return par (structural break, W 100 / k 0.5 / h 4.0) — sirf ek EURUSD chart, koi number nahi → trade-monitor nahi.
- Tang & Han arXiv 2303.04628: control limit chalte mean ke saath neeche (CUSUM-OAL) → Gaussian simulation me chhoti shift (0.1) par ARL1 ~439 → ~7.5 (ARL0 ~1000) — sirf simulation, trading data nahi.
- Humare liye: B67 — GK / Signal AI ke cycle par Bernoulli CUSUM, had Lab bootstrap se. Asli EA par OOS saboot kisi source me nahi mila.
Source: https://www.mql5.com/en/articles/24470 · https://research.ibm.com/publications/using-statistical-process-control-to-monitor-active-managers · https://www.mql5.com/en/forum/508335/page2 · https://www.mql5.com/en/articles/23043 · https://arxiv.org/pdf/2303.04628

## 69. Bulkowski — Outside day / Key reversal ke aankde (thepatternsite.com) — "reversal" naam, kaam continuation
- Outside day (1,258 stock, 1989–2013): bull market me up breakout par **63% continuation**; har market / breakout combo me continuation > reversal; failure (5%) 21–40%; performance dashakon me ghati; ETF / crypto me benchmark se kharab. Rank 6/23.
- Key reversal uptrend (1,189 stock, 1990–2013): naam palat ka, par **51% upar hi chalte**; failure bull 45–50%; stock me benchmark se bas thoda upar ($52.36 vs $48.01), ETF "awful". Rank 16/23.
- One-day reversal top: bull market me net minus (−$97.80 / trade), rank 20/23. Open-close reversal downtrend: bull me 51% hi palat, rank 5/23. Bullish key reversal bar (lamba bar, gap neeche, close kal ke close ke paas; 489 stock 1990–2025): $135.16 vs benchmark $62.36 — par ETF me edge nahi, lekhak khud "fluke?" poochhte.
- Humare liye: koi naya idea NAHI — GK me basket ke khilaaf outside / key reversal bar ko "palat aa gaya" (deep bounce ON / freeze OFF) ka signal mat maano; stock daily data, gold intraday nahi. B5 / B48 / B55 me base rate pehle naapne ki seekh dobara pakki.
Source: https://www.thepatternsite.com/OutsideDays.html · https://www.thepatternsite.com/KRU.html · https://www.thepatternsite.com/ODRT.html · https://www.thepatternsite.com/OCRD.html · https://thepatternsite.com/KRB2.html

## 70. Rollover par gold spread — Dagri (MQL5 779382, 5 Nov 2026), Baraja (MQL5 783805, 9 Dec 2026), MQL5 forum 487401 (May 2025)
- Dagri: ek broker, 20 din, ~4.83 million XAUUSD tick. Time-weighted spread ~40.1 point, median 40, P90 41, max 405 point — max ek din broker time ~01:03 par, unke rollover reference ke ~62 min baad. Lekhak khud: kuch run adhoore, sab broker par laagu mat karo. Spike kitni der tikta, ghante-wise table nahi. Page ke aakhir me apna "Spread & Rollover Risk Monitor" product.
- Baraja: 4 AI-likhe gold EA, XAUUSD 1 Jan 2021 → 8 Dec 2026, real tick, $10k. Wajah: din ke pehle tick par spread check; unke data me rollover ghanta (server 01:00) spread 708–5,835 point vs EA had 100 / 60 point → EA din bhar chup. Trade: ek EA 58 (Dec 2023 ke baad 0), ek 21 (Oct 2025 ke baad 0, wajah "shayad wahi", din-wise saabit nahi), ek 0, ek 47 (02:00 tak ruk kar dobara jaanchta). Aakhir me apne EA ka vigyapan.
- Forum: grid EA (XM demo MT5) me aadhi raat ke thodi der baad ~−$1k equity girna, swap 0; moderator: rollover par spread bahut chauda — us samay trade band, Sydney / Asia khulne par spread normal hone ke baad chalu.
- Humare liye: B68 — rollover khidki spread se pehchaano (samay hard-code nahi), us khidki me naya level / START / basket close / deep bounce band; Lab scorecard me rollover-minute equity DD alag. Teeno source ek broker / anecdote → Lab ke Dukascopy 6 saal ke spread se khud naapna.
Source: https://www.mql5.com/en/blogs/post/779382 · https://www.mql5.com/en/blogs/post/783805 · https://www.mql5.com/en/forum/487401

## 71. 30 Jan 2026 gold girawat aur grid / martingale ka ganit (Lan Tran Hoang, MQL5 blog 778166, 21 Oct 2026)
- Spot gold 30 Jan 2026 ko ~9.5–9.8% gira (lekhak: 1983 ke baad sabse badi ek-din % girawat); silver ~26–28%. Intraday low, broker spread / margin badlaav publish nahi.
- Ganit (asli EA test nahi): $10k, flat $10 step 0.01 lot grid ~8.0% (~$442) chaal par poora balance; $20 step 1.0× ~11.3% (~$622); lot guna 1.2–2.0 wala grid ~1.6–6.0% chaal me khatam.
- Lekhak ka 5-point test: 29 Jan → 2 Feb 2026 khidki, spread chauda karke, slippage jod ke, margin badha ke, silver alag.
- Humare liye: naya idea nahi (B29 EVT / B37 / B53 me ye khatra pehle se), par **Lab check:** GK v1.13 (1.3×) Dukascopy 2026 me 29 Jan → 2 Feb kaisa gaya — 6-saal run ka hissa hai, "stress din" list me naam se likhna (agle 17:13 ke SHIELD.md me ek line). Ganit hypothetical, number GK ke nahi.
Source: https://www.mql5.com/en/blogs/post/778166

## 72. Permutation entropy / ApEn se gold ki "predictability" — Bariviera et al. (NAJEF 2019), Rana (TradingView), Dehouche (arXiv 2103.00395)
- Bariviera, Font-Ferrer, Sorrosal-Forradellas, Rosso (NAJEF 50, 2019, 101018): gold 1968–2017, permutation entropy + statistical complexity + Fisher information → teen kushalta daur (~1968–81, 1981–2003, 2003–17), bade economic / political ghatna se asar, volatility persistence mazboot. Full text band — number nahi padhe.
- Rana "Permutation Entropy Regime" (Pine, open-source): m = 3 (6 pattern), rolling window, normalized Shannon entropy, predictability = (1 − PE) × 100 EMA smooth; percentile rank + drift bias (up vs down close) → Structured Up / Down / Range, Neutral, Random / Chop. Lekhak: "context filter", signal nahi; default had aur backtest nahi.
- Dehouche 2021 (Yahoo daily / weekly / monthly, Sep 2014 → Jan 2021): ApEn (m 2, r 20% σ) gold close: daily 0.139, weekly 0.514, monthly 0.672 — BTC (0.095 / 0.313 / 0.370) aur S&P (0.137 / 0.315 / 0.417) se zyada = gold kam predictable; return ApEn teeno ke paas-paas.
- Humare liye: B69 — kram-pattern entropy ko GK ke side gate / Signal AI chetavni ki tarah; pehle ER / CHOP se correlation + shuffle placebo.
Source: https://ideas.repec.org/a/eee/ecofin/v50y2019ics1062940818304534.html · https://in.tradingview.com/script/Jm9cPu9E-Permutation-Entropy-Regime-Jayadev-Rana/ · https://arxiv.org/pdf/2103.00395

## 73. Anderson & Faff — Point and Figure charting, S&P 500 futures (IRFA 17(1) 2008, 198–217)
- Data: S&P 500 futures 1990–1998, Tick Data ka har trade; STOP order se turant entry (close ka intezaar nahi), har saal ke aakhir sab band; cost $100 round-turn. Niyam Davis 1965 / Zieg-Kaufman 1975: 8 buy + 8 sell (double / triple top-bottom, triangle, trend-line breakout), exit = pehla ulta signal.
- Box (PPB) fixed $ = 0.4 / 0.8 index point, palat REV 3 / 4 / 5 box. Draft Table 1: chhota box REV 3 → 34,977 trade, gross ~$2.91M, net **−$0.58M**; bada box REV 4 → 5,124 trade, net ~$1.13M (5% significant); bada box REV 5 → 3,566 trade, net ~$0.95M (10%). Jeet 39–43% — Davis ke 71–92% dave ke paas bhi nahi.
- Published abstract: "mixed statistical significance", bootstrap adjustment; draft: kuch saal minus → EMH poori tarah reject nahi.
- Humare liye: B70 — bada-box P&F structure (double-top breakout basket ke khilaaf) GK freeze / Signal AI chetavni; seekh: chhota box = zyada trade = cost kha jaata (GK ki $0.80 grid bhi yahi jokhim).
Source: https://ideas.repec.org/a/eee/finana/v17y2008i1p198-217.html · https://researchers.westernsydney.edu.au/en/publications/point-and-figure-charting-a-computational-methodology-and-trading/ · draft PDF https://c.mql5.com/forextsd/forum/173/point_and_figure_charting_-_a_computational_methodology_and_trading_rule_performance_in_the_sampp_50.pdf

## 74. DD kitna lamba / gehra normal — Rej-Seager-Bouchaud (CFM, arXiv 1707.01457) + MQL5 TUW blog 781128 + Drawdown DNA (MQL5 23175)
- Rej et al.: P/L = µ dt + σ dW (σ = 1 → SR = µ); aakhri DD ki lambai ℓ aur gehrai d ka exact density; 10-saal, 257 din/saal par fit **ℓ5% ≈ 2.14 / SR² saal, d5% ≈ 1.50 / SR**. SR 0.5 → 5% chance DD 7+ saal (text; fit se ~8.6 — paper me farak). SR 1.6 → 0.95σ gehra DD ~2 mahine se pehle khatam hona mushkil. Had paar = kismat / SR galat / model galat — pehle do alag nahi kar sakte; gehrai se SR update (eq. 6). "Precautionary signal", kill switch nahi.
- MQL5 blog 781128 (Nurhidaya Tullah, 18 Nov 2026, trade-copier vendor): TUW = equity peak ke neeche ka samay; median / max / chalu TUW alag; cooldown = review ka samay, recovery ki bhavishyavani nahi. Koi had / test nahi.
- MQL5 23175 (Castillo Arrieta, 3 Jul 2026): daily closed P/L se DD episode, Ulcer / Pain / Recovery Factor, 0–100 "resilience" score (lekhak: standard nahi, weights default). Chetavni: closed P/L floating DD nahi dikhata (GK ke liye ahem — equity ÷ balance DD ~200×).
- Humare liye: B71 — GK / Signal AI ke live DD ko SR* ke 5% had se jaanchna (B40 / B67 ke saath); shart SR > 0.
Source: https://arxiv.org/abs/1707.01457v2 · https://www.mql5.com/en/blogs/post/781128 · https://www.mql5.com/en/articles/23175 · (submergence, portfolio level, rule nahi) https://alphaarchitect.com/2023/05/drawdown-recovery/

## 75. Zone Recovery / hedge martingale — MQL5 15067 (Kikkih25, Jun 2024), 17001 (Allan Munene Mutiiria, Jan 2025), forum 227775 — idea NAHI
- Dono article: zone 200 point, target 400 point, har zone-todne par ulti side lot × 2 (17001 me max 11 position global), breakeven-lot formula nahi, backtest sirf screenshot (koi number nahi), spread / margin par chup.
- Forum (2018): TP har hedge ke saath door khisakta; zone chauda = per-lot loss bada (0.08 lot EURUSD: 100 / 200 / 400 pip zone = $80 / $160 / $320), 1-2-4-8-16-32-64 seedhi ko ~$50k chahiye; trade 3 mahine tak khule; "hedge = 1:1 martingale" — base jeet < 50% to lambe samay me fayda nahi.
- Humare liye: GK ka deep bounce + seedhi pehle se martingale-type hai; zone recovery isme ulti side ka double-lot jodta = wahi poonch ka khatra, saboot nahi → idea nahi banaya (§15).
Source: https://www.mql5.com/en/articles/15067 · https://www.mql5.com/en/articles/17001 · https://mql5.com/en/forum/227775/page22

## 76. Thomas Bulkowski — Measured move (MMRetrace 2018, measure rule 2020, MMU 2020)
- MMRetrace (16–17 May 2018): 497 stock, Feb 1980 – May 2018, sirf bull market (bear 24 Mar 2000 – 10 Oct 2002 aur 12 Oct 2007 – 6 Mar 2009 hata ke, $3 se neeche wale stock bahar): MMU 31,000+ / MMD 21,000+ sample. Retrace = (3 − 2) ÷ (1 − 2). Safalta = leg 2 ≥ leg 1 ($ me). Sirf retrace ka size maayne rakhta (slope / turn angle ka asar nahi).
- Retrace bin (5% steps, sample ka %): MMU haar 36–50% par ~10% har bin, jeet 76–95% par ~10%; MMD haar 41–60% (9–10%), jeet 71–100% (11–12%). 20–25% retrace: MMU 60 / 15,993, MMD 17 / 11,125 target tak. Pura leg 1 wapas (100%) par bhi MMU 9% / MMD 11% jeet-bin. Kul hit rate page par nahi.
- measure.html (stats 14 Sep 2020, bull market): MMU target = CPL + (CPH − L) × 60%; MMD = CPH − (H − CPL) × 43%. Saath me: Big W upar 74%, Big M neeche 55%, flags 46%, symmetrical triangle 58% / 36%. Bulkowski: seedha height wala niyam "theek kaam nahi karta" → height × ye %.
- mmu.html (27 Aug 2020): 1,000+ "perfect" trade se manual stats; auto algorithm = retrace ≥ 70%; tactics: leg 2 C se shuru ho tab entry, C toote to bahar; target trendline se mile to wahan palat ki ummeed. Failure table fetch me nahi aayi.
- Humare liye: B72 — leg 2 ka aam target (60% / 43%) paar = aam se tez chaal → GK freeze; pehle gold par apna % naapna.
Source: https://www.thepatternsite.com/MMRetrace.html · https://www.thepatternsite.com/measure.html · https://www.thepatternsite.com/mmu.html

## 77. Volatility targeting — Harvey et al. (JPM 2018) + Cederburg-O'Doherty-Wang-Yan (JFE 2020)
- Harvey, Hoyle, Korgaonkar, Rattray, Sargaison, Van Hemert, "The Impact of Volatility Targeting", JPM 45(1) 2018: 60+ asset, daily, kuch 1926 se; 50 futures (7 metals sahit), 60-40 + risk parity; 10% vol target; EWMA σ 20-din half-life (90-din bhi), 270 din warm-up. US equities 1927–2017 Sharpe 0.40 → 0.48–0.51; vol-of-vol 4.6% → 1.8% (10Y Treasury 2.5% → 1.2%); max DD + kurtosis kam (dono poonch kati, skew par asar milajula). Risk asset (equity, credit) me fayda "leverage effect" se (girawat → vol upar → lot chhota = momentum jaisa); bonds / currency / commodity me Sharpe par asar negligible, par vol-of-vol + left tail lagbhag sab me behtar. Tez estimator = zyada tail fayda (turnover ~5× / saal); 5-min RV thoda aur behtar. Gold ka alag number exhibit me padh nahi paaye (cost table me gold 1.0 bp).
- Cederburg et al., JFE 138 (2020): 103 equity strategy (9 factor + 94 anomaly). In-sample Sharpe 53 me upar (8 significant) / 50 me neeche (4); momentum 9 / 9 upar (MOM 0.48 → 0.99). Spanning alpha 77 / 103 plus (in-sample). Real-time (OOS) combination: CER 72 / 103 me kam; market factor Sharpe 0.42 vs original 0.46. Wajah: optimal weight me structural break (Bai-Perron avg 2.37), lambi training window se bhi theek nahi; 99th percentile leverage 400%+ (MOM 864%). (Table 6 / 7 ke kuch number model-summary se — PDF se dobara jaanchne layak.)
- Humare liye: B73 — GK me vol scalar sirf neeche (cap 1×), fixed σ_ref, koi optimize nahi; paimana tail / max DD.
Source: https://people.duke.edu/~charvey/Research/Published_Papers/P135_The_impact_of.pdf · https://www.lehigh.edu/~xuy219/research/COWY.pdf

## 78. Thomas Bulkowski — Darvas Box ka coded test (thepatternsite.com/Darvas.html)
- Data: 104 ETF + 557 stock, 12 Mar 2001 – 1 Oct 2010 (S&P lagbhag barabar par band, beech me 2 bull + 2 bear). Commission $10 har taraf, slippage nahi; har trade $10,000. Daily + weekly, naya-high lookback 91 / 180 / 365 din, 26 / 52 hafte.
- Niyam: naya high → 3 din lower high = chhat; low ke baad 3 din higher low = farsh; chhat ke upar close → agle open buy; farsh ke neeche close → agle open bech.
- Nateeja: weekly ETF 52 hafte (sabse achha): jeet 49%, avg gain 10.5%, avg DD / trade 13.7%; 26 hafte jeet 47% / gain 8.3%; naye high par hi kharid (close nahi) jeet 46% / gain 11.1% / DD 15.8%. Stocks weekly 52 hafte: jeet 42%, gain 6.9%, DD 18.6%; stock max DD 48.5%. Daily: ETF 91 / 180 / 365 din jeet 39 / 37 / 38%, gain 0.3 / 0.2 / 0.1%; stock jeet 35–38%, gain −0.1 se 0.1%. ~39% baar farsh bina close-break neeche khisakta (lower stop se "thoda" fayda). Daily → weekly par avg DD lagbhag dugna.
- Bulkowski ka apna shaq: weekly chale daily nahi → method ki sthirta par sawaal; significance test / sample count saaf nahi.
- Humare liye: B74 — entry nahi, sirf basket ke khilaaf "dabba toota" gate; gold H1 par pehle base rate vs placebo.
Source: https://thepatternsite.com/Darvas.html

## 79. Lucas Rabechini Amaral — "Optimal Trading of Microstructure Mean Reversion" (arXiv 2608.00885, Jul 2026, preliminary draft)
- Sirf theory, koi data / calibration nahi. Observed mid = latent Brownian "asli" price + gap G; balanced-response shart par G ek OU (rate α), sthir variance s² = (σ_X² + σ_M²) ÷ 2α.
- Niyam: symmetric band — G ≤ −θ par buy, ≥ +θ par sell, beech me kuch nahi (no churn). Optimal band: **θ*(θ* − φ) = s²**, φ = aadha spread; kamaai ki dar R* = α·s·√(2/π)·e^(−θ*²/2s²). "Spread cover hote hi trade" (θ = φ) ki expected kamaai theek 0. Simulation (illustrative): best band Dawson-root se ~1/5 andar; root par 3–4% dar ka nuksaan.
- Seema (lekhak): optimality sirf Gaussian surrogate par, jump process par "conjecture"; G ko observable maana; wealth maximize, risk nahi; chhote-tick / illiquid asset model se bahar (gold XAUUSD ka tick vol ke hisaab se chhota → seedha laagu nahi).
- Humare liye: B44 me ek line — grid ka L1 gap spread + OU phailaav se neeche ho to kamaai ~0; spread chauda to gap chauda (B68). Naya idea nahi banaya.
Source: https://arxiv.org/pdf/2608.00885

## 80. Optimal f + drawdown — Maier-Paape (arXiv 1612.02985, 2016) + Datye (KTH thesis, Nov 2012)
- Maier-Paape (RWTH Aachen), "Risk averse fractional trading using the current drawdown": Vince ke optimal f (E[log TWR] max) ko "chance" (jeet) + "risk" (haar) me toda; risk hisse ki jagah expected current DD (equity peak se) → chhote-f approximation, unique hal (weighted Kelly). Udaharan 2:1 sikka (p = ½): Kelly 25%; risk-averse M = 3 par 2/11 ≈ 18%; Table 1: M = 2 → 0.167 … M = 100 → 0.230 (M badhne par 25% ki taraf); lekhak ne ~16% chuna. 10,000 raaste, $1000 se: max relative DD Kelly ~−99%, 16% par ~−95%; −80% se gehra DD 16% par kam (figure se, table nahi). Seema: ek asset, chhota f, sirf current DD (max DD khula sawaal), khilona khel; lekhak: "abhi bhi zyada risky" ho sakta.
- Datye, "Money Management Principles for Mechanical Traders" (KTH, 2012): fixed fraction f / L (L = sabse bada loss), G(f) = E[log(1 + fX/L)]; corn futures 1959–2010 (318 trade) optimal f 0.44; corn + cotton portfolio max DD ~91% at optimum; DD-shart wali allocation se max DD 71 / 43 / 17% aur terminal wealth 1597 / 97 / 6 (ye sab fetch ke summary hisse se — PDF se dobara jaanchna). Seekh: "max growth" f par DD ~90% — GK ke 1.3× seedhi par bhi yahi khatra.
- Humare liye: B43 / B14 ka saboot — naya idea nahi; Lab me base lot chunte waqt DD-shart (P(DD > x) Monte Carlo) pehle, growth baad me.
Source: https://www.arxiv.org/pdf/1612.02985 · https://www.math.kth.se/matstat/seminarier/reports/M-exjobb12/121105.pdf

## 81. Sieczka & Hołyst — chhoti avadhi ke trend ki lambai (arXiv physics/0703208, 2007)
- Trend = keemat badalne ki disha (s = ±1, barabar par pichhla) ki lagaatar ek jaisi run; lambai tick / transaction / volume-time / 15-sec me. Null (uncorrelated) me N(l) = (M − l + 1)p^l → 25 tick se lambi run nahi banni chahiye.
- WIG20 (13 Jun 2003 – 3 Nov 2006, 15-sec): 100+ tick ki run mili — null se kahin zyada; trend ~30 min. Doosre data: Bioton, TPSA, PKN Orlen, Apple, Intel (1999–2006).
- Continuation chance r(x) = a(x − x1)(x − x2), ulta-U; WIG20 uptrend fit a = −0.000098, x1 = −48.28, x2 = 153.31 → chance umar ke saath pehle badhta phir girta (lekhak: trend ki lambai seemit). Koi numeric chance table / trading niyam / P&L nahi.
- Humare liye: B75 (GK gap-step par run ki umar ka gate) — pehle gold ka apna r(k) + shuffle placebo naapna.
Source: https://arxiv.org/pdf/physics/0703208

## 82. Frykmer & Johnsson — FX me pivot point trading (Lund University master essay, Jun 2019)
- Pivot P = (H + L + C) ÷ 3, S / R levels; long support par, short resistance par, TP / SL ±X% (0.01–0.25%). Data Century Analytics: EURUSD + USDCHF tick (1 Jun – 29 Dec 2017, 152 din), GBPJPY 1-min (2 Jan 2003 – 13 Oct 2017). Binomial, likelihood-ratio independence test, bootstrap (1,000 resampled 3-ghante window). Cost nahi.
- EURUSD weighted jeet ~41% (X 0.15%, 5% significant), USDCHF ~53% (significant nahi), GBPJPY 34.2–44.7% (1% significant). Abstract: kitaabi tareeke se pivot "useful information" nahi dete; signal ulta (support = sell, resistance = buy) 2 pair me profitable.
- Humare liye: B76 — Signal AI me pivot-only LIMIT par confidence ghatao; GK me "level paar" family (B38 FAIL ke saath) ka hissa.
Source: https://lup.lub.lu.se/student-papers/record/8979805 · https://lup.lub.lu.se/student-papers/record/8979805/file/8979814.pdf

## 83. Cynthia Kase — DevStop + Kase Peak Oscillator (CQG IC help "DevStop (KDevStp)"; LuxAlgo library "Kase Studies"; book *Trading with the Odds*, 1996)
Source: https://help.cqg.com/cqgic/25/Documents/devstopkdevstp.htm · https://www.luxalgo.com/library/concept/kase-studies/
- DevStop: do-bar true range TR2 = max(H_t, H_t−1) − min(L_t, L_t−1); m (20–30) bar ka mean + k·SD; long stop = HH − (mean + k·SD). Char exit: warning (k = 0), Dev1, Dev2, Dev3. CQG: "1, 2, 3 SD, skew ke liye sudhaar"; LuxAlgo: 1 / 2.2 / 3.6. CQG: "Warning ke khilaaf 2 close = Dev 1".
- Dawa: volatility + volatility ka variance + skew — isliye ATR ke fixed multiple se behtar. **Dono source me koi test / backtest number nahi** (vendor dawa). Skew sudhaar ka formula bhi public nahi; LuxAlgo ka code "public reconstruction", asli StatWare proprietary.
- KPO: KSDI_up(n) = ln(H_t / L_t−n) / (σ_n √n), KSDI_dn ulta, KPO = max_n up − max_n dn (n 8–65); peak-out ≈ 2 SD / P90; KaseCD = KPO − SMA8(KPO). LuxAlgo me bhi chhote andar ke virodh (biography ke saal, KCD ki definition).
- **Humare kaam ka:** B77 (DevStop band se "basket ke khilaaf chaal shor ke bahar?" gate), B78 (KPO volatility-normalized thakaan — RSI / ADX se alag). Dono ⭐ — pehle Lab naap; B50 sabak: zyada volatility ≠ disha.

## 84. Zarattini, Aziz, Barbon — "Beat the Market: An Effective Intraday Momentum Strategy for S&P500 ETF (SPY)" (SFI RP 24-97; v1 10 May 2024, rev. 3 Feb 2025)
Source: https://alexandria.unisg.ch/server/api/core/bitstreams/a99aba00-f967-49b3-aceb-f544dc386e0b/content · https://ideas.repec.org/p/chf/rpseri/rp2497.html
- Noise Area: σ(HH:MM) = pichhle 14 din ka ausat |Close(HH:MM) / Open(9:30) − 1|; seema = max(open, kal close) × (1 + σ) / min(open, kal close) × (1 − σ). Seema ke bahar long / short, check sirf :00 / :30, stop = seema ya VWAP, close par bahar. Size: AUM × min(4, 2% ÷ σ_SPY 14 din).
- Data SPY M1 2007–2024 (IQFeed), commission $0.0035 + slippage $0.001 / share. Seema + VWAP stop: total 380%, IRR 9.7%, Sharpe 1.24, MDD 12% (100%); vol-target: 1,985%, IRR 19.6%, Sharpe 1.33, MDD 25%; SPY B&H 227% / 7.2% / 0.45 / 56%. Hit ratio 43%. I-Star cost model ke baad Sharpe 1.33 → 1.17. VM 1.5 par Sharpe 1.55; lookback 90 din par 1.50 (paper khud VM 1 / 14 din rakhta — dono "best" choice nahi kiye).
- Seekh: (a) intraday "trend din" pehchaan ka saral, samay-wise naap — bina RSI / ADX; (b) **seema paar ke baad aage jaane ka % paper me nahi**; 43% hit ratio = zyaadatar paar fail, kamaai kuch bade din se; (c) lunch me trend rukta, 14:00 ke baad phir (US stock) — gold ka apna samay-aakar alag.
- **Humare kaam ka:** B79 (GK START session open se Noise Area gate). ⭐⭐.
- Saath me (naya idea nahi): MQL5 21833 (Qamar, 27 Mar 2026, Taranto grid EA) pehle se §1 me; comment (21 Sep 2026) ki XAUUSD level table (1–16 level, 3 Feb – 19 Mar 2026) me 5 level par −1,223 pip jabki 4 / 6 par plus — ek kill-switch event (25.1% vs 25.0%) se → "ek backtest = ek draw" (B51 PBO ki zaroorat). Cheevirot MDPI *Algorithms* 19, 442 (Jun 2026) pehle se B53 me.

## 85. Kempen & Maier-Paape — retracement log-normal (arXiv 1605.03559, May 2016) + Fibonacci ke do test (Gupta 2011, Gunawan 2020)
Source: https://arxiv.org/pdf/1605.03559 · https://core.ac.uk/download/46721086.pdf · https://cse.hkust.edu.hk/~rossiter/independent_studies_projects/fibonacci_trading/fibonacci_trading.pdf
- Kempen-Maier-Paape (RWTH Aachen): Dow-trend ke extreme SAR (MACD-integral, scale 1 / 1.2 / 1.5 / 2 / 3) wale MinMax process se; retracement X = correction ÷ pichhli chaal. S&P 100 + Eurostoxx 50, Jan 1989 – Jan 2016 daily. X log-normal ke paas (daily return se behtar fit, par perfect nahi): S&P 100 scale 1 — up μ −0.21 / σ 0.71 (n 6,824), down μ −0.06 / σ 0.65 (n 3,496). Retracement ka samay ausat 13.0 din (up) / 17.6 (down). **38.2 / 50 / 61.8% par koi significant level nahi.** Anti-cyclic entry model ka chance ÷ risk kharab (backtest se mel).
- Gupta (Macalester honors, Apr 2011): GAIN Capital FX tick 2003–08, 5 pair, 1 / 5 / 15 min, Osler (2000) jaisa "bounce ÷ hit", har mahine 100 random ratio control: bounce dar zyaatar < 3%; 0.236 / 0.382 random se thoda upar (~0.6%, 1–5 min) — lekhak: cost ke baad bekaar, Fib me bhavishya batane ki taaqat nahi.
- Gunawan (HKUST COMP 4971C, Summer 2020): VV / VO / VB ETF daily 2004–20, $10k, commission 0: EMA benchmark PF 1.35, net 56.8%, MDD 44.5%, CAGR 1.8% (~40 trade) vs buy-and-hold 224% (CAGR 7.5%); filter ke saath bhi CAGR ≤ ~4.9% (summary se). Random-entry baseline nahi.
- **Humare kaam ka:** B80 (gold ka apna retracement quantile table; Fib level par LIMIT / gate nahi). ⭐⭐.

## 86. Chekhlov, Uryasev, Zabarankin — "Portfolio Optimization with Drawdown Constraints" (U. Florida, 13 Jan 2003)
Source: https://www.cis.upenn.edu/~mkearns/finread/drawdown.pdf · https://ideas.repec.org/a/wsi/ijtafx/v08y2005i01ns0219024905002767.html
- CDaR: (1 − α) = 0.05 → sabse bure 5% DD ka ausat; α → 1 = max DD, α = 0 = ausat DD. (1 − α) = 0, 0.05, 0.1, 0.2, 0.4, 0.6, 0.8, 1 par hal.
- Data: ek futures technical system ke 32 market (currency, treasury, index, metals) ka equity 1 Jan 1988 – 1 Sep 1999, $20M, uncompounded; weight 0.2–0.8. Max DD shart: best return ÷ risk ~7.42 (risk 6%, return 44.5%); 0.95-CDaR: ~9.26 (risk 5.0%, return 46.3%). CDaR se weight zyada sthir. **OOS / bhavishya ki taaqat test nahi** — lekhak khud kehte alag paper chahiye.
- **Humare kaam ka:** B81 (Lab scorecard me 0.95-CDaR + kai EA ka capital split). ⭐ / process.

## 87. López de Prado trend-scanning + Njoroge (MQL5 19253, 6 Oct 2025; 23659, 19 Aug 2026) — window chunna aur t-value ki asli had
Source: https://www.mql5.com/en/articles/19253 · https://www.mql5.com/en/articles/23659 · https://mlfinpy.readthedocs.io/en/stable/Labelling.html · https://random-docs.readthedocs.io/en/latest/implementations/labeling_trend_scanning.html
- Tareeka (MLAM §5.4): t se t + L tak kai L par price ~ samay OLS, slope ka t-value; max |t| wala L chuno → label = sign, weight / target = t. mlfinpy default look_forward 20, min sample 5; minimum-t had se {−1, 0, 1} (had ka maan koi nahi deta).
- 19253 (EURUSD M5, IS 2018–21, OOS 2022–24, MA20/50 crossover meta-label, 2,665 trade): trend-scan Sharpe 2.62 / jeet 21.2% / PF 1.04 / sirf long vs triple-barrier Sharpe −1.66 — par expectancy minus aur comment me lekhak ne metrics ki galti maani (summary se, jaancha nahi) → number bharose ke nahi.
- 23659 (sirf simulation, trading nahi): lookforward feature = random walk par next-bar hit 0.61 / 0.59 / 0.58 (max window 8 / 12 / 16) vs causal ~0.50; 20,000 driftless random walk (260 bar, window 5–40): max |t| P95 21.04, P99 28.24; ek 40-bar window ka P95 17.32; kitaabi had 2.024 → 99.94% bar flag. Lekhak: random walk "suvidha ka null", asli price ka sahi model nahi; `min_p` chunav ka vikalp.
- **Humare kaam ka:** B82 (causal trend-scan gate + har slope / trend filter ki had nakli-gold se). ⭐.

## 88. FX volume aur palat — Gargano-Riddiough-Sarno (2017 WP) + Cespa-Gargano-Riddiough-Sarno (RFS, "Foreign Exchange Volume") + Marney (tick vs asli volume, 2011)
Source: https://www.norges-bank.no/contentassets/619c8b75e1ed4ba691e8ad6a006855e6/21-sarno-the-value-of-volume-in-exchange-rates.pdf · https://www.jbs.cam.ac.uk/insight/2021/voluminous-breakthrough/ · https://c.mql5.com/forextsd/forum/145/fxvolume_tick_volume_vs_real_volume_study_1.pdf
- Data: CLS Bank settlement (asli $ volume, kul FX ka ~30–50%), 31 pair, 1 Nov 2011 – 31 Dec 2016, hourly; spot / forward / swap alag. Volume akela kuch nahi batata; pichhla return × unexpected volume (21-din ausat se) — spot / forward me positive aur significant, swap me nahi. CJBS: "volume asaamaanya roop se kam ho to agle din return palatta".
- Abstract: kam-volume contrarian >19% saalana, Sharpe 1.82; bid-ask ke baad bhi. Text: RevL cost ke baad ~13.1% saalana, significant. Summary se (jaancha nahi): RevH 5.61% / Sharpe 0.46; Dukascopy spread ke baad Sharpe 1.14; 7 ghante der par return aadha, 8 ghante par cost ke baad zero; 5,000 bootstrap me 0.02% hi behtar.
- Marney (FX Trader Magazine Apr–Jun 2011): HotSpot / EBS asli volume vs eSignal tick volume, ghante-wise profile r — EURUSD 0.968, USDJPY 0.958, GBPUSD 0.989, EURCHF 0.971; lekhak: chhote samay ka mel aur research maangta. (Profile mel me mausam shaamil — bar-by-bar saboot nahi.)
- **Humare kaam ka:** B83 (gold tick volume se basket ke khilaaf chaal "khokhli / asli"; pehle gold par naap). ⭐⭐.

## Run log
- 2 Dec 2026 23:13 IST — disha (e) risk / sizing + (d) naya indicator + (a) paper: B12 Variance Ratio, B13 CHOP, B14 Grossman-Zhou floor sizing. Lab repo (SAMU-BACKTEST-LAB) is scheduled task ko nahi mila — test nahi ho sakta jab tak repo add na ho.
- 3 Dec 2026 05:13 IST — disha (b) jaane-maane developers / books + (d) price-action pattern: B15 Hurst term structure (Ernest Chan), B16 NR7 / inside bar sikudan (Toby Crabel), B17 volatility se lot + negative skew target aadha (Robert Carver). Test run nahi (sirf 17:13 me).
- 3 Dec 2026 11:13 IST — disha (c) MQL5 articles / gold developers + (a) research (HMM / structural break): B18 ADR gauge (Nakayama), B19 Hidden Semi-Markov regime (Gbadebo / Chen), B20 mom250 regime + hysteresis (Polikarpov). Kaam ka nahi: ICT Judas swing (18 saal gold par 50/50), Asia-range London breakout (chhota edge, DD 17%). Test nahi (sirf 17:13 me).
- 3 Dec 2026 17:13 IST — disha (a) research papers + (e) risk / sizing: B21 Directional Change + overshoot niyam (Glattfelder / Olsen), B22 Alpha Engine inventory-skew (gehri basket me gap 2×/4×, lot ½/¼ + Liquidity L), B23 OHLC volatility (Yang-Zhang / Garman-Klass). **Lab test NAHI hua** — SAMU-BACKTEST-LAB repo phir se is scheduled task ko nahi mila (GitHub: "access not enabled for this session").
- 3 Dec 2026 23:13 IST — disha (b) jaane-maane developers / books + (e) risk / naap: B24 MAE se basket ki had (John Sweeney), B25 TD Sequential thakaan ginti (Tom DeMark), B26 Ulcer Index + Martin ratio (Peter Martin) Lab scorecard. Kaam ka nahi: Turtle Soup (Raschke / Connors) — Oxford D rating, B6 me pehle se (§15). Test nahi (sirf 17:13 me). **Achhi khabar:** is run me SAMU-BACKTEST-LAB repo clone + pull ho gaya (padhne ka access theek; GK simulator `research/gold-killer/sim.mjs` dikha) — kal 17:13 ka test chal sakta hai.
- 4 Dec 2026 05:13 IST — disha (d) naye indicator / price-action + (a) research papers: B27 Ehlers Trend / Cycle mode (Hilbert phase), B28 bada FVG = displacement ghanti (Forex Tester 264k-gap study — fill par edge nahi), B29 EVT gold ki moti poonch (Chen-Giles, Chinhamu) se max level ka ganit. Kaam ka nahi: FVG fill LIMIT entry, FXNX fill-rate blog (§15). Test nahi (sirf 17:13 me).
- 4 Dec 2026 11:13 IST — disha (c) MQL5 articles / developers + (e) risk / drawdown control: B30 macro news jump khidki (Sobti 2025, IRFA — FOMC sabse bada; MT5 Calendar API + CSV tester tareeka), B31 equity-curve switch sirf tab jab replay test "mausami" loss dikhaye (Harty Monte Carlo: mausami EA 95% DD −53%, random EA par sirf profit kam). Kaam ka nahi: Asghar gold-news promo blog (§15). Test nahi (sirf 17:13 me).
- 4 Dec 2026 17:13 IST — disha (a) research papers + (b) jaane-maane developers: B32 intraday momentum ya palat (Gao et al. JFE 2018, China metals papers, Fukushima XAUUSD London 2,158 din — gold spot par halka palat), B33 Larry Williams volatility breakout line (disha wali trend-din ghanti); §29 Polikarpov: 2026 me gold ka din range ~4×, trend 4 mahino me. Kaam ka nahi: Raschke "Capturing Trend Days" Scribd (text nahi mila, §15). **Lab test NAHI chala:** Lab repo mila, v1.13 baseline + B22 / B24 / B26 ka script bana (`research/gold-killer/shield.mjs`, Lab v0.9.10), par Exness M1 data file (`XAUUSDm_M1.csv.gz`) Lab repo me nahi — INVESTOR-ID repo me hai jo is task ko nahi milta.
- 4 Dec 2026 23:13 IST — disha (b) jaane-maane developers + (d) price-action structure + (e) risk naap: B34 Unger Weekly / Daily Factor + Day Drop (body ÷ range sikudan), B35 Initial Balance close-position → kaunsi side tootegi (NQ 77% / 74%, extension P90); B26 me CED (Goldberg-Mahmoud) joda. Kaam ka nahi: gold realized-vol ke macro forecast paper (quarter / mahine), GVZ ka khula paper nahi mila (§15). Test nahi (sirf 17:13 me). Lab me gold M1 data ab bhi nahi (`research/gold-killer/data/` khaali) — Lab v0.9.11 (pattern-14) wala session INVESTOR-ID data padh paaya tha, ye task nahi.
- 5 Dec 2026 05:13 IST — disha (a) research paper + (c) MQL5 grid developers + (e) risk sizing: B36 null-model test (Chen-Chen-Jang arXiv 2506.11921: seedhe grid ki expected kamaai 0 → GK ko shuffle / nakli gold par chala ke jaancho ki edge hai ya sirf poonch bechna), B37 sabse buri basket se capital + balance ke % me basket stop (Petruschke: Fairway stop ke saath DD 9.0% / bina 57.8%). Kaam ka nahi: swap / time blog (promo, bina number), Kalman filter (EMA se behtar nahi) — §15. Test nahi (sirf 17:13 me).
- 5 Dec 2026 11:13 IST — disha (d) price-action / structure + (a) purane research papers (Ankush ki maang: RSI / ADX se alag): B38 gol number ($x00 / $x50) par palat + paar hone par cascade (Osler, NY Fed SR 125 / 150 — FX order data), B39 kernel-smooth W / M / H&S detector (Lo-Mamaysky-Wang 2000) = B5 ka pakka niyam. Kaam ka nahi: Market Meanness Index (sources ulte, koi number nahi — §15), BB-Keltner squeeze / anchored VWAP (sirf TradingView script, koi study nahi). Test nahi (sirf 17:13 me).
- 5 Dec 2026 17:13 IST — disha (b) jaane-maane researchers (López de Prado) + (d) high / low structure (Ankush: RSI / ADX se alag) + (e) risk: B40 triple penance strategy stop-out (Bailey-López de Prado, J. Risk 2015), B41 bounce-count support / resistance (Chung-Bellotti arXiv 2021, shuffle control; gold H1 promo blog sirf ishaara). **Lab test chala (Lab v0.9.13):** B37 basket stop 3 / 4 / 5% → net $5,659 se −$702 … −$2,213 (DD kam par net minus, WF bhi minus) → **FAIL**; measuring run sabse buri basket −$3,803. Data INVESTOR-ID se dobara liya — wahi file (10 Aug → 19 Nov 2026), naya data nahi.
- 5 Dec 2026 23:13 IST — disha (a) naya research paper (information theory) + (e) risk / position sizing + (c) MQL5 gold grid developers: B42 trade-sequence entropy (Singha arXiv 2512.15720: kam entropy → agle 5 min ki chaal 2.17× badi, sirf size; shuffle placebo z = 14.4), B43 risk-constrained Kelly (Busseti-Ryu-Boyd 2016: E[(1+r)^(−λ)] ≤ 1 → P(equity < α) ≤ β; Kelly DD-chance 39.7% → 7.3%); §41 Karkalakos "3 gold grid" (98.5% jeet par −23.2%, equity stop 5–35% sab loss = B37 FAIL ka dusra saboot). Kaam ka nahi: VPIN (Andersen-Bondarenko: volatility ki parchhai), Polikarpov 7-saal promo, Asghar martingale promo (§15). Test nahi (sirf 17:13 me).
- 6 Dec 2026 05:13 IST — disha (a) research paper (stochastic process / market microstructure) + (b) Ernest Chan ki adhuri baat + (d) price-action (Wyckoff spring / liquidity sweep): B44 OU half-life (Leung-Li 2015, Bertram 2010 — START gate, basket umar ki had, gap σ_eq me), B45 London gold fix khidki (Caminschi-Heaney JFM 2014, Aspris 2015: PM fix par volume ~50% upar, pehle 5 min ~10 bps). Kaam ka nahi: Wyckoff spring XAUUSD 2010–26 (out-of-sample median −0.07R), M-Alpha Wyckoff check (doori ke odds jaisa), Backtrex liquidity sweep (cost nahi, promo) — §15. Test nahi (sirf 17:13 me).
- 6 Dec 2026 11:13 IST — disha (a) research papers (market-making ganit + gold futures microstructure) + (e) risk / inventory control: B46 inventory reservation price (Avellaneda-Stoikov 2008: γ = 0.1 par profit 65.0 / std 6.6 vs 68.4 / 12.7; Guéant 2013 had ±Q), B47 ghante-wise volatility seasonality (Cai-Cheung-Wong 2001, Batten-Lucey 2007 ~2.1× khulne vs band, Smales: news ke baad ~3 min me normal → B30 khidki chhoti). Kaam ka nahi: Kase DevStop (sirf indicator docs, saboot nahi — §15). Test nahi (sirf 17:13).
- 6 Dec 2026 17:13 IST — disha (b) jaane-maane developers / researchers (Bulkowski, Harvey / Man Group) + (d) high / low structure (Ankush: RSI / ADX se alag): B48 toota W / M (busted pattern), B49 tez trend-following beema (1M / 3M TSMOM). **Lab test chala (Lab v0.9.20, PR #42):** B38 gol number freeze → net $5,659 → $5,318, DD same → **FAIL** (placebo bhi utna hi asar). **Naya: pehla 6-saal check (Lab ka Dukascopy 2021–2026):** v1.13 2021 −$3,985 · 2022 +$1,039 · 2023 −$9,419 · 2024 −$7,080 · 2025 −$22,331 · 2026 +$10,900 (blown 3) — 101-din wala plus sirf ek achha daur. Gold data INVESTOR-ID se dobara — wahi file (10 Aug → 19 Nov 2026).
- 9 Dec 2026 05:13 IST — disha (a) research papers (jump test / Hawkes clustering, RFS / JFEC) + (e) risk / naap (backtest overfit): B50 Lee-Mykland jump flag + jump clustering (2.5–6 ghante) → basket ke khilaaf jump par us side 3 ghante freeze (bina calendar; B30 ka saathi), B51 PBO / CSCV (Bailey-Borwein-López de Prado-Zhu) — Lab scorecard: 6 saal par variant chunne ka overfit naap. Test nahi (sirf 17:13). **Note:** 6 Dec 23:13 se 8 Dec 23:13 tak ke runs repo me nahi (EA-STORAGE / Lab me 6 Dec 17:19 ke baad koi commit nahi; scheduled task list me usi samay ke doosre task "usage limit" se fail dikhe) — Raviwaar ka hafte ka saar bhi nahi gaya.
- 9 Dec 2026 11:13 IST — disha (d) high / low structure (Ankush: RSI / ADX se alag) + (a) research papers (commodity momentum, grid ML) + (c) MQL5 gold blog: B52 52-hafte High nearness (George-Hwang PTH: Zhang-Urquhart 2020, Bianchi-Drew-Fan 2016, Laubsch-Smales-Vo 2025, SentimenTrader gold) → PTH ≥ 0.97 par SELL side freeze (2023–25 trend saal ka ilaaj), B53 soft martingale linear lot seedhi (Cheevirot et al. Algorithms 2026: L16 par 51× → ~8×; equity DD ÷ balance DD naap). Kaam ka nahi / chetavni: Aroon (kamzor saboot), DoIt Gold / 43-EA / long-only grid promo blogs, grid re-anchoring (bina number), Bouchaud: chhoti avadhi trend-following 2009 ke baad khatam (B32 / B49 chetavni) — §15. Test nahi (sirf 17:13).
- 9 Dec 2026 17:13 IST — disha (a) research papers (realized higher moments, JFE / commodity) + (d) high / low structure (swing extrema, Ankush: RSI / ADX se alag): B54 realized skew / kurtosis (Amaya et al. JFE 2015: 19 bps / hafta t 3.70 stocks; gold t 1.68 kamzor), B55 swing High / Low par palat ya paar — base rate (Sokolovsky-Arnaboldi: ML 0.19 vs base 0.18). Kaam ka nahi: gold COT extreme blog (§15). **Lab test chala (Lab v0.9.21, PR #44):** B53 linear lot — Exness 101 din pass (net $5,720 vs $5,659, DD $3,516 vs $3,772, WF pass) par Dukascopy 6 saal FAIL (kul −$34,439 vs −$30,876; $0.26 spread −$19,530 vs −$8,448) → ⭐⭐⭐ nahi. DD dichotomy GK ~200×. Gold data INVESTOR-ID se dobara — wahi file (10 Aug → 19 Nov 2026).
- 9 Dec 2026 23:13 IST — disha (b) jaane-maane researchers (Ernest Chan, Didier Sornette) + (d) high / low / Market Profile structure + (e) risk naap: B56 Conditional Parameter Optimization (Chan: GLD Bollinger, Sharpe 1.947 → 2.325, Calmar 0.984 → 1.454 — vendor, DD nahi), B57 ε-drawdown run + dragon-king (Filimonov-Sornette: run poonch α ≈ 4–5, sabse bade run power law se bahar). Kaam ka nahi / kamzor: Market Profile 80% rule (ES 87% / 62% / 50%, sample 8–23 — §56, B35 me hi). Test nahi (sirf 17:13).
- 10 Dec 2026 05:13 IST — disha (a) research papers (explosive / bubble econometrics: BIS, JoEF, arXiv review) + (b) jaane-maane developer (Robert Carver) + (c) MQL5 / grid developers: B58 BSADF explosive daur gauge (BIS Dec 2025: gold explosive zone me — GK ka 2025 −$22,331 wala saal; JoEF: gold ke chhote explosive daur 2006 / 2008 / 2011; wild bootstrap zaroori), B59 alag raftaar ki setting ka mel (Carver: variations speed se cluster). §59 flexible grid (Yeh et al., index, kamzor — B22 / B46 ka saathi). Kaam ka nahi: Forex Tester gold ORB promo (5% risk, DD 49.9%), Chapoothong grid distance promo (§15). Test nahi (sirf 17:13).
- 10 Dec 2026 11:13 IST — disha (a) research paper (time-scale trend / reversion, arXiv 2025) + (d) high / low structure ka naya naap (extreme ka samay, Ankush: RSI / ADX se alag) + gold microstructure: B60 Safari-Schmidhuber (minute ≤ 16 min palat b −0.912% t −13.6; daily b +1.29% / cubic c −0.62% — kamzor trend chalta, tez palatta), B61 din ka High / Low ka samay (Acar et al. 1996 arcsine; FTSE pehle bar High ~32% / Low ~33%). §62 COMEX futures spot se aage (ILS 66–80%, seconds — GK ke kaam ka nahi), Batten 2017 gold 5-min facts. Gold-silver lead-lag paper nahi mila. Test nahi (sirf 17:13).
- 10 Dec 2026 17:13 IST — disha (a) research papers (conformal prediction, arXiv 2026 + PMLR 2023) + (d) naya cross-asset indicator (dollar confirm, Ankush: RSI / ADX se alag) + (c) MQL5 grid search: B62 "dollar saath hai?" gate (gold–DXY M1 −0.28, London −0.37, lead nahi — OOS R² −0.005), B63 conformal range band (TCP: gold daily 95% target par 94.3% vs GARCH ~83%; ACI). Kaam ka nahi: Shi GARCH-MIDAS sentiment (number ulte, §63), MQL5 grid / recovery search (sirf result ke titles dekhe — zyada product page / promo blog, khole nahi). **Lab test chala (Lab v0.9.22, PR #46):** B55 deep bounce sirf pakke swing par — Exness 101 din net −9.8% (DD −13%), 6 saal kul −$43,794 vs −$30,876 → **FAIL**; swing base rate palat ~54–59% vs placebo ~51–59%. Gold data INVESTOR-ID se dobara — wahi file (10 Aug → 19 Nov 2026).
- 10 Dec 2026 23:13 IST — disha (e) risk / stop-loss ganit (JFM paper) + (c) MQL5 gold developers (weekend gap naap) + (a) HAR volatility papers: B64 weekend gap guard (Polikarpov 509 gap: > 0.25 ADR gap pehle ghante 2% / 24h 42% bharta; 2026 median $15.21 vs 2025 $2.54), B65 Kaminski-Lo stop-loss shart (random walk / palat me stop hamesha minus, momentum me ρ ≥ SR — B37 FAIL ka ganit). Kaam ka nahi: gold HAR-RV papers (sirf abstract, number nahi — §15). Test nahi (sirf 17:13).
- 11 Dec 2026 05:13 IST — disha (b) jaane-maane developer / book (Laurent Bernut, Bulkowski) + (d) high / low structure (Ankush: RSI / ADX se alag) + (e) risk / nigrani (CUSUM, IBM SPC): B66 floor / ceiling regime (ek shart, 1.5σ — HH-HL se sthir; book ka hissa locked, number nahi), B67 CUSUM edge-ghisa monitor (Njoroge MQL5 24470: h 4.32 par 88.4% pakad, median 119 trade vs posterior 53.9% / 194; Baron-Yashchin optimal). Kaam ka nahi: Bulkowski key reversal / outside day (continuation zyada — §69, §15), MQL5 23043 price-CUSUM. Test nahi (sirf 17:13).
- 11 Dec 2026 11:13 IST — disha (c) MQL5 gold developers (rollover spread, real tick) + (d) naya indicator (permutation entropy — kram ka pattern, Ankush: RSI / ADX se alag) + (a) research paper (NAJEF 2019 gold efficiency): B68 rollover spread guard (Dagri: P90 41 / max 405 point; Baraja: rollover 708–5,835 point, spread-check EA saalon chup), B69 permutation entropy gate (Bariviera 2019 gold ke 3 daur; Rana indicator; Dehouche ApEn gold kam predictable). §71 30 Jan 2026 girawat ~9.5–9.8% ka grid ganit (naya idea nahi, Lab stress-din). Kaam ka nahi: Batten et al. 2018 intraday MA (§15). Test nahi (sirf 17:13).
- 11 Dec 2026 17:13 IST — disha (b) jaane-maane researcher (Bouchaud / CFM) + (d) high / low structure (Point & Figure, Ankush: RSI / ADX se alag) + (c) MQL5 grid / hedge developers: B70 P&F box-reversal structure (Anderson-Faff IRFA 2008: S&P futures 1990–98, bada box REV 4 net ~$1.13M / 5,124 trade, chhota box REV 3 net −$0.58M — cost; jeet 39–43%), B71 DD lambai / gehrai 5% had (Rej-Seager-Bouchaud: ℓ5% ≈ 2.14 / SR², d5% ≈ 1.50 / SR; MQL5 TUW + Drawdown DNA). Kaam ka nahi: Zone Recovery hedge martingale (§75, §15). **Lab test 6 chala (Lab v0.9.25, PR #50):** B58 BSADF explosive gate — Exness 101 din $5,653 vs $5,659 (3 zone din); 6 saal apne spread −$27,155 vs −$30,876 (placebo −$31,783) par $0.26 par −$10,160 vs −$8,448 → **FAIL**; v1.13 ke 16 hard / blown me sirf 2 zone din me (2025: 9 hard me 5 BUY = tez girawat). Gold data INVESTOR-ID se dobara — wahi file (10 Aug → 19 Nov 2026), naya nahi.
- 11 Dec 2026 23:13 IST — disha (d) high / low structure (Bulkowski measured move, Ankush: RSI / ADX se alag) + (a) / (e) research papers risk-sizing (JPM 2018 vol targeting, JFE 2020 OOS) + (c) MQL5 grid risk blogs + gold–silver lead-lag: B72 measured move leg 2 aam target (MMU CPL + 60% × leg 1, MMD 43%; haar 36–50% retrace par jamaa), B73 vol targeting = tail beema (equities Sharpe 0.40 → 0.48–0.51, vol-of-vol 4.6% → 1.8%; commodity Sharpe negligible; Cederburg OOS CER 72 / 103 kam). Kaam ka nahi: gold–silver minute lead-lag (saboot nahi), Chapoothong AegisGrid blogs (promo) — §15. Test nahi (sirf 17:13).
- 12 Dec 2026 05:13 IST — disha (d) high / low structure (Darvas box, Ankush: RSI / ADX se alag) + (a) naya research paper (microstructure mean reversion, arXiv Jul 2026) + (e) risk / position sizing (optimal f + current DD): B74 Darvas box gate (Bulkowski: weekly ETF jeet 49% / gain 10.5%, daily par gain ~0); §79 Amaral no-churn band θ*(θ* − φ) = s² → B44 me line; §80 Maier-Paape current-DD fraction (Kelly 25% → ~16%) + Datye → B43 me line. Kaam ka nahi: gold MF-DFA / Hurst papers (aapas me ulte), MQL5 gold grid promo — §15. Sirf 1 naya idea (zabardasti nahi bhara). Test nahi (sirf 17:13).
- 12 Dec 2026 11:13 IST — disha (a) purane research papers (econophysics trend-length, Lund FX pivot essay) + (d) naya structure indicator (run ki umar, Ankush: RSI / ADX se alag) + (c) MQL5 grid blogs: B75 run-length trend ki umar (Sieczka-Hołyst: WIG20 me 100+ tick run vs null ≤ 25, continuation ulta-U → GK gap-step par gold ka r(k) naapo), B76 pivot S1 / R1 uchhal ka FX saboot nahi (jeet 34–45%, ulta 2 pair me profit → Signal AI me pivot-only LIMIT par chetavni; EA priority neeche, B38 FAIL). Kaam ka nahi: Jiang 781141 (kisse), Chapoothong 782568 / Glink 772225 / Faghanimakrani 770720 (naap nahi / 3 din demo), Vlasiuk-Smirnov 2511.06177 (P&L nahi), Grimes (primary data nahi). Lab test nahi (sirf 17:13).
- 12 Dec 2026 17:13 IST — disha (b) jaane-maane developer (Cynthia Kase — DevStop / KPO) + (a) research paper (Zarattini-Aziz-Barbon SFI 2024 Noise Area) + (c) grid papers / MQL5: B77 Kase DevStop band gate (TR2 mean + k·SD, 1 / 2.2 / 3.6 — vendor, test nahi), B78 Kase Peak Oscillator (σ√n normalized max chaal, peak-out = thakaan), B79 Noise Area gate (SPY 2007–24: IRR 9.7% Sharpe 1.24 MDD 12%; vol-target Sharpe 1.33 MDD 25%; hit 43%). Pehle se: MQL5 21833 Taranto EA (§1), Cheevirot MDPI (B53). **Lab test 7 (Lab v0.9.30, PR #52): B50 jump freeze FAIL** — 6 saal −$30,690 vs −$30,876, $0.26 par −$13,756 vs −$8,448; volatility jhund ✔ disha ✘. Data: Exness md5 same (10 Aug → 19 Nov 2026, naya nahi).
- 12 Dec 2026 23:13 IST — disha (d) high / low structure (retracement ka aakar, Fibonacci ka test — Ankush: RSI / ADX se alag) + (e) risk / naap (CDaR drawdown constraint) + (a) research papers (BOCPD change-point, harmonic pattern): B80 retracement log-normal + Fib par koi jamaav nahi (Kempen-Maier-Paape: S&P 100 up μ −0.21 / σ 0.71, median ~81%; Gupta FX bounce random se ~0.6% hi zyada) → gold ka apna quantile table, B81 0.95-CDaR (Chekhlov-Uryasev-Zabarankin: 32 futures in-sample, return ÷ risk 7.42 max DD vs 9.26 CDaR) → Lab scorecard + kai EA ka capital. Kaam ka nahi: harmonic pattern (HKUST: Gartley 70% jeet par CAGR −1.57%), BOCPD order-flow papers (trading number nahi) — §15. Test nahi (sirf 17:13). Din ka saar Ankush ko bheja.
- 13 Dec 2026 05:13 IST — disha (b) jaane-maane researcher (López de Prado trend-scanning) + (a) research paper (RFS FX volume, Sarno et al.) + (d) Ichimoku high / low structure (Ankush: RSI / ADX se alag): B82 trend-scanning t-value — causal + nakli-gold se had (random walk par max |t| P95 21.04, kitaabi 2.02 = 99.94% bar par jhootha trend; 19253 trading table galat maana gaya → ⭐), B83 unexpected volume × return (CLS 31 pair 2011–16: kam volume ki chaal agle din palat, RevL cost ke baad ~13.1%; tick vs asli volume sirf profile mel r 0.96–0.99 → ⭐⭐). Kaam ka nahi: Ichimoku (FX me koi profitable setting nahi — §15). Test nahi (sirf 17:13).
