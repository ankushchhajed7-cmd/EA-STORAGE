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
