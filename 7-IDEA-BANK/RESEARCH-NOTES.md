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

## Run log
- 2 Dec 2026 23:13 IST — disha (e) risk / sizing + (d) naya indicator + (a) paper: B12 Variance Ratio, B13 CHOP, B14 Grossman-Zhou floor sizing. Lab repo (SAMU-BACKTEST-LAB) is scheduled task ko nahi mila — test nahi ho sakta jab tak repo add na ho.
- 3 Dec 2026 05:13 IST — disha (b) jaane-maane developers / books + (d) price-action pattern: B15 Hurst term structure (Ernest Chan), B16 NR7 / inside bar sikudan (Toby Crabel), B17 volatility se lot + negative skew target aadha (Robert Carver). Test run nahi (sirf 17:13 me).
