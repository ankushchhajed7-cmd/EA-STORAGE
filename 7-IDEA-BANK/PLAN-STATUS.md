# PLAN STATUS

## Plan 2 — SAMUSIGNAL AI "Sahi Signal" (pehli priority, Ankush 2 Dec 2026)
**Maqsad:** Signal AI ki Analysis / Scan ka result behtar → manual trade (LIMIT) galat jaane ka chance kam.
**Haalat:** 🟡 ideas jama ho rahe hain — banana abhi nahi.

| Idea | Signal AI me kaise | Score |
|---|---|---|
| C3 Trend Score (B11) | har Analysis / Scan par 0–100 score; trend ke ulta signal par chetavni | ⭐ |
| B4 Structure + B5 W/M | signal ke saath structure / pattern confirm hai ya nahi | ⭐ |
| B9 ER · B12 VR · B13 CHOP | range hai ya trend — LIMIT (wapas aane wala) trade sirf range me | ⭐–⭐⭐ |
| B6 PDH/PDL sweep | sweep ke baad wapas andar = achha LIMIT zone | ⭐ |
| B15 Hurst H · B16 NR7 | H > 0.55 ya H1 NR7 → LIMIT par chetavni (trend / breakout aa sakta hai) | ⭐ |
| B17 Vol lot | har Analysis ke saath "sujhaya lot" (roz ka risk ÷ ATR) | ⭐⭐ |
| B18 ADR% · B19 HMM haalat · B20 Saal ka trend | ADR% 90%+ par LIMIT achha; HMM "Range" me hi LIMIT; mom250 ke ulta LIMIT par chetavni | ⭐–⭐⭐ |
| B7 Meta-labeling | paper record se seekhe "ye signal lo / chhodo" | ⭐ |
| B21 Overshoot · B22 Liquidity L · B23 YZ vol | overshoot ≥ 1δ hone par hi LIMIT; L kam (ek-taraf) par chetavni; YZ vol 1.5× par lot chhota | ⭐–⭐⭐ |
| B24 MAE · B25 TD count · B26 UI | jeetne walon ke 95% MAE se SL; TD setup 3–8 par LIMIT chetavni, 9 par achha; paper record ka Ulcer / Martin ratio | ⭐–⭐⭐ |
| B27 Ehlers mode · B28 FVG · B29 EVT | LIMIT sirf cycle mode me; "gap bharega" wala LIMIT mat lo (study: edge nahi), bada FVG ke ulta chetavni; aaj ki 99% chaal (EVT) se SL / lot | ⭐–⭐⭐ |
| B32 Pehla ghanta · B33 Williams line | "session ka pehla ghanta +$X (1.4× avg)" — gold London par bade pehle ghante ke baad halka palat, news din me chetavni; "WVB line paar ✅" → us disha ke ulta LIMIT par chetavni | ⭐ |
| B34 Weekly Factor · B35 IB | "WF: sikudan / trend" — trend (5 din body bada) ke ulta LIMIT par chetavni; "IB close upar aadhe" → ulta LIMIT par chetavni, SL IB P90 extension ke bahar | ⭐ |
| B30 News khidki · B31 Equity switch | "⚠ 45 min me FOMC" — news khidki me LIMIT mat lo / lot ½; paper record par replay test → loss daur me aate hon to MA20 ke neeche "thanda daur — lot ½" | ⭐⭐ |
| B38 Gol number · B39 Smooth W/M | ~~LIMIT gol number ($x00 / $x50) par~~ (B97, 14 Dec: gold me $x00 par palat ka saboot nahi — hataya); SL gol number ke thoda paar par chetavni; paar hone ke 1–2 ghante ulta LIMIT par chetavni; "W bana, neckline $X" pakka niyam | ⭐–⭐⭐ |
| B36 Null test · B37 Basket stop % | LIMIT niyam ko shuffle price par bhi chalao — nakli par bhi utni jeet = niyam me dum nahi; har LIMIT ka SL $ = balance ka k% | process / ⭐⭐ |
| B40 Triple penance · B41 Bounce-count level | paper record ke μ / σ se "95% bura daur = −$X / Y din", paar hone par "record toota — lot ½"; LIMIT ke paas "level ne N baar bachaya" — 0–1 bounce level par chetavni | ⭐⭐ |
| B42 Flow entropy · B43 Risk-Kelly | "🔸 entropy kam — badi chaal aa sakti hai" → LIMIT par chetavni / SL door; paper record ke R se "sujhaya risk %" jisme 95% bharose se balance 15% se zyada na gire | ⭐–⭐⭐ |
| B44 Half-life · B45 London fix | "⏳ half-life ~X ghante" — LIMIT 2–3× se zyada khula = chetavni, b ≥ 0 par LIMIT mat lo; "⏰ PM fix 10 min me" → LIMIT fix ke baad | ⭐–⭐⭐ |
| B46 Net-lot skew · B47 Ghante ki chaal | "⚖ net long 0.30 — naya BUY LIMIT door, SELL / TP paas" (σ do guna = skew chaar guna); "🕐 is ghante gold ki aam chaal ~$X (din ka 1.4×)" → SL / LIMIT doori us ghante se | ⭐⭐ |
| B48 Toota W / M · B49 1M / 3M trend | "⚠ W toot gaya — BUY LIMIT mat lo" (bust line = $X); 1M aur 3M trend ek disha me → ulti disha ka LIMIT chhota lot | ⭐–⭐⭐ |
| B50 Jump flag · B51 PBO | "⚡ abhi jump (L = −5) — ~3 ghante jhatke ka khatra: LIMIT mat lo / SL door"; paper record par aazmaaye saare filter ka PBO — "best filter" PBO 0.5 ke paas = kismat, final mat karo | ⭐⭐ / process |
| B52 52-hafte High (PTH) · B53 Narm seedhi | "📈 gold 52-hafte high se 1.2% (PTH 0.988) — SELL LIMIT par chetavni"; average-down LIMIT ka lot har baar + barabar (guna nahi), kul lot + breakeven dikhao | ⭐⭐ (B53 GK Lab: 6 saal FAIL) |
| B54 Realized skew · B55 Swing base rate | "📐 aaj ki chaal: skew −1.8 (neeche jhatke)" → BUY LIMIT par chetavni; "🎯 swing Low $X — palat 1 ATR: Y% (base)" → LIMIT tabhi jab Y base se upar | ⭐ |
| B56 CPO · B57 ε-run | roz ke features se LIMIT doori / SL multiple chuno (record bada hone par); "📉 abhi ka run: neeche 9σ (P93)" → ulti disha ke LIMIT par chetavni | ⭐ |
| B58 Explosive gauge · B59 Raftaar mel | "🚀 gold explosive zone (BSADF > cv, N din se)" → SELL LIMIT / top pakadne par chetavni, BUY LIMIT theek; LIMIT 2 level (paas / door) par aadha-aadha lot | ⭐–⭐⭐ |
| B60 φ samay-paimana · B61 Extreme ka samay | "📏 φ ghanta +1.1 (madhyam trend — chalta)" → ulta LIMIT par chetavni, φ > 2 (palat zone) par LIMIT theek SL door; "🕒 aaj ka Low 09:40 GMT — is ghante tak bana Low din ka Low Y%" → LIMIT tabhi | ⭐–⭐⭐ |
| B62 Dollar saath · B63 Conformal band | "💵 dollar bhi saath (EURUSD +0.35%) — gold ki chaal macro: ulta LIMIT chhota"; "📦 agle 60 min ki 95% range ≤ $X (pichhle 252 din me 94% sahi)" → SL band ke bahar, band chauda = LIMIT mat lo | ⭐–⭐⭐ |
| B64 Weekend gap · B65 Stop kab madad | Shukravaar shaam "⏸ weekend aa raha — 2026 me median gap $15: khula LIMIT Somvaar tak mat le jao"; Somvaar "🕳 gap = ADR ka Y% → bharne ka chance"; "🛑 gold palat-mode (ρ_4h < 0) — tight SL nuksaan: SL door + lot chhota" | ⭐–⭐⭐ |
| B66 Floor / Ceiling · B67 CUSUM nigrani | "🏛 Regime BEAR (ceiling se 1.5σ neeche swing High) → BUY LIMIT trend ke khilaaf: lot aadha / skip"; paper record par CUSUM → "⚠ Signal AI ki galti dar badh rahi (S / had) — sirf A+ setup, lot aadha" | ⭐–⭐⭐ |
| B68 Rollover spread · B69 Permutation entropy | "🌙 rollover khidki — spread aam ka Y×: LIMIT / SL abhi mat rakho, SL raat ke spread se 2× door"; "🔢 PE P6 — chaal me dhaancha (upar): ulta LIMIT lot ½ / skip", PE ucchi = shor, LIMIT theek | ⭐–⭐⭐ |
| B70 P&F structure · B71 DD 5% had | "📊 P&F ($2 / REV 3): X column 7 box, double-top breakout $X" → SELL LIMIT par chetavni, LIMIT sirf 3-box palat ke baad; paper record ka SR → "📉 DD 12 din / 3.1R, 5% had 18 din / 4R" — had paar = lot ½ | ⭐–⭐⭐ |
| B72 Measured move · B73 Vol target | "📏 leg 1 $28, correction 45% → leg 2 ka aam target $X (60%) — target se pehle ulta LIMIT mat lo, paar ho to skip"; "📐 aaj σ median ka 1.8× → sujhaya lot ½" | ⭐–⭐⭐ |
| B74 Darvas box | "📦 Darvas H1: chhat $X / farsh $Y — gold dabbe ke andar → ulta LIMIT theek; chhat ke upar close ho gaya → SELL LIMIT skip / lot aadha" | ⭐ |
| B75 Run ki umar · B76 Pivot uchhal | "🔁 run: upar 9 step ($7.2), gold ka r(9) = Y% (jawaan) → SELL LIMIT abhi mat"; "📍 S1 $X — support par buy ka FX saboot nahi (jeet < 50%)" → pivot-only LIMIT par confidence kam | ⭐ |
| B77 DevStop · B78 KPO · B79 Noise Area | "📏 DevStop M15: Dev2 $X" → SL Dev2 ke paar, LIMIT tabhi jab chaal Dev1 ke andar; "🌡 KPO +2.6 — peak-out abhi nahi, ulta LIMIT jaldi"; "🌫 Noise Area $X – $Y: andar = LIMIT theek, bahar = trend din, ulta LIMIT skip / lot ½" | ⭐–⭐⭐ |
| B80 Retracement quantile · B81 CDaR | "📐 correction 47% (gold P35) — Fib 50% par LIMIT ka saboot nahi: LIMIT P60 ($X), SL P90 ke paar"; paper record ka "📉 sabse bure 5% DD ka ausat 3.4R" → sujhaya risk % = had ÷ CDaR | ⭐–⭐⭐ |
| B82 Trend-scan t · B83 Unexpected volume | "📈 trend-scan M15: 26 bar, t 31 (gold-null P99 28) → asli trend, ulta LIMIT skip" (kitaabi t = 2 kabhi nahi; C3 Trend Score ki had yahin se); "🔊 kal ki girawat 0.6× volume (khokhli) → BUY LIMIT theek / 1.7× → skip ya lot ½" | ⭐–⭐⭐ |
| B84 Tick depth · B85 Breakout 2018 ke baad | Koi niyam MT5 tester me jaancha to report me "real-tick %" (bina iske kaccha); "📦 Donchian 32h breakout — gold par 2018 ke baad breakout ke peeche chaal ka saboot nahi (cost ke baad ≈ 0)" → breakout par market entry ko confidence bonus nahi | ⭐⭐ |
| B86 GVZ · B87 Options expiry | "🌡 GVZ 24 (1-saal P96) — bada jhatka aapekshit: SL door + lot ½"; "📅 aaj gold options expiry — strike $X ke paas pin ho sakta: LIMIT strike ke aas-paas; raat ka jhatka dopahar tak wapas" | ⭐ |
| B88 Session bahaav · B89 Calendar ghisna | "🕐 Asia session — gold ka 6-saal bahaav upar (t X): SELL LIMIT ka SL door / lot ½, BUY LIMIT theek" (paper record me session + bahaav ke saath / khilaaf); koi "September me gold upar" jaisi line nahi — seasonal tag sirf jab record ke dono aadhe me same | ⭐ |
| B90 Record ginti · B91 CME margin jhanda | "📈 gold ne 24 ghante me 9 naye Low banaye (nakli-gold P95 = 6) — ek-taraf girawat: BUY LIMIT mat / lot ½"; "⚠️ CME ne gold margin badhaaya — 2 din LIMIT ka SL chauda / lot ½" (paper record me R− / R+ ginti + margin din tag) | ⭐ |
| B92 Fill seedhi · B93 Wick imbalance | Paper record me LIMIT sirf "trade-through" (daam spread paar) par fill maano — galat-% / net fill-niyam ke saath; "🕯 H4 wick imbalance +0.35 (neeche ki wicks bhaari — kharidaar) → SELL LIMIT ka SL door / lot ½" (WI decile tag) | ⭐⭐ / ⭐ |
| B94 Order block · B95 Trend ghisa | "📦 OB zone" sirf jaankari — random zone jitna hi (saboot), LIMIT ka kaaran / confidence bonus nahi; "⚡ bada din (+2σ) — bade din ke baad trend chalne ka saboot kamzor: ulta LIMIT sirf isliye mat chhodo, SL door" (paper record me OB tag vs nakli-zone tag) | ⭐ / ⭐⭐ |
| B96 London subah · B97 $x00 deewar nahi | "🌅 London subah +38% ADR — NY me London open ($X) tak wapas aane ka base ~34% (chhoti subah 87%): ulta LIMIT London open par mat / lot ½"; "🔘 $x00 ke paas LIMIT — gold me gol number par palat ka saboot nahi (20 saal, placebo se kam): sirf isi wajah se LIMIT mat lo" | ⭐ / ⭐⭐ |
| B98 Iso-profit DD · B99 Fractal dimension | Paper record me "average down kiya" vs "nahi kiya" ka galat-% + net R (martingale guna ki jagah pehla LIMIT thoda bada); "〰️ FD 1.22 (M15, P8 — seedhi chaal): ulta LIMIT mat / lot ½" (FD decile tag) | ⭐ / ⭐ |
| B100 Kagi H-volatility · B101 Reality Check | "🔀 Kagi $2: ν/H 2.4 (24h, null P97) — trend ka daur: ulta LIMIT mat / lot ½" (ν/H decile tag paper record me); saari filter-lines ka ledger — best filter ka galat-% sudhaar bhi WRC se jaancho (30 me best ka "significant" dikhna aam) | ⭐ / ⭐⭐ process |

**Test kaise:** Signal AI ka paper record (AI sahmat + Smart Order) — har idea ka filter purane signals par lagao → galat gaye % , avg loss / avg profit, net: filter ke saath vs bina. Walk-forward: pehle aadhe record par niyam, baaki aadhe par jaanch.


## Plan 1 — SAMU GOLD KILLER v1.14 "Shield" (auto EA)
**Haalat:** 🟡 ideas jama ho rahe hain — BANANA ABHI NAHI (Ankush, 2 Dec 2026: "abhi kuch banate nahi, ideas collect karte jaana")

| Idea | Score | Test |
|---|---|---|
| A2 Level ke saath gap | ⭐⭐ | baaki |
| B2 ATR(D1) gap | ⭐⭐ | baaki |
| B1 σ/μ gate + cycle umar + kill % | ⭐⭐ | baaki |
| A1 Profit Bank / Unwind | ⭐⭐ | baaki |
| A3 Side freeze | ⭐⭐ | baaki |
| A4 Breakeven TP (L6+) | ⭐⭐ | baaki |
| B4 Structure (HH-HL / LH-LL) | ⭐ | niyam likhna |
| B5 W / M pattern | ⭐ | niyam likhna |
| B9 Efficiency Ratio | ⭐⭐ | baaki |
| B10 Regression slope + R² | ⭐ | baaki |
| B11 Trend Score (mukhya) | ⭐ | baaki |
| A5 Close verify / orphan / magic DD | ⭐⭐⭐ | v1.13 me jaanch (⭐⭐⭐ live se, Lab se nahi) |
| B12 Variance Ratio gate (M15) | ⭐ | baaki |
| B13 CHOP gate (M15) | ⭐ | baaki |
| B14 Drawdown floor sizing (α = 0.90) | ⭐⭐ | baaki |
| B15 Hurst term structure (cycle umar + gate) | ⭐ | baaki |
| B16 NR7 / inside bar → START ruko | ⭐ | baaki |
| B17 Volatility se base lot (Carver) | ⭐⭐ | baaki |
| B18 ADR gauge (ADR% < 40% par START ruko) | ⭐ | baaki |
| B19 Hidden Semi-Markov regime gate | ⭐ | baaki (B11 ke baad) |
| B20 mom250 regime + hysteresis (trend saal me ulti side chhoti) | ⭐⭐ | baaki |
| B21 Directional Change + overshoot (max level ka andaaza) | ⭐ | baaki (XAUUSD par DC/OS table) |
| B22 Alpha Engine: L7+ gap 2×, L11+ gap 4× + lot ½ | ⭐⭐ | **Tested (Lab v0.9.12):** B22a DD −5.4% par net −6.9% → ⭐⭐⭐ nahi; B22b fail |
| B23 Yang-Zhang / OHLC volatility (ATR ki jagah) | ⭐ | baaki |
| B24 MAE se basket ki had (TP-wali 95% baskets kahan tak gayi) | ⭐⭐ | naap hua: TP-wali P95 L8, P05 −$391 (niyam test baaki) |
| B25 TD Sequential: L8+ sirf Setup 9 ke baad | ⭐ | baaki |
| B26 Ulcer Index + Martin ratio + CED 90% (Lab scorecard) | process | UI + Martin ab Lab me chal rahe (CED baaki) |
| B27 Ehlers Trend / Cycle mode (START sirf cycle mode me) | ⭐ | baaki (B13 CHOP se tulna) |
| B28 Bada FVG (≥ 0.5 ATR) ulti disha me → us side freeze | ⭐ | baaki |
| B29 EVT (GPD) se max level / L16 ka asli chance | ⭐⭐ | baaki — B24 MAE ke saath |
| B30 News khidki (FOMC / NFP / CPI ±30 min: START mana + naye level band) | ⭐⭐ | baaki — calendar CSV chahiye |
| B31 Equity-curve switch (pehle replay test; mausami loss ho tabhi MA20 se paper mode / lot ½) | ⭐⭐ | baaki — cycle list se aasaan |
| B32 Pehle 30 / 60 min ka move → momentum ya palat (START se pehle naapo) | ⭐ | baaki |
| B33 Williams volatility breakout line paar → ulti side freeze | ⭐ | baaki |
| B34 Unger Weekly Factor / Day Drop (sikudan → START ruko; trend → ulti side L5+ freeze) | ⭐ | baaki |
| B35 Initial Balance: close IB ke kis aadhe me → us side ki basket ka gap / freeze | ⭐ | baaki (B32 ke saath ek script) |
| B36 Null-model test (GK ko shuffle / nakli gold par — edge hai ya sirf poonch bechna) | process | Lab `shield.mjs` me "null" mode jodna |
| B37 Worst-basket capital (measuring run) + basket stop = balance ka 3 / 4 / 5% | ⭐⭐ | **Tested (Lab v0.9.13): FAIL** — stop 4% net −$2,213 / DD $2,706 (3%: −$702 / $1,570; 5%: −$1,378 / $2,158), WF bhi minus; measuring run sabse buri basket −$3,803 |
| B38 Gol number paar ($x00 / $x50, 0.5–1 ATR) → ulti side 60–120 min freeze; stop / TP gol number se hatke | ⭐⭐ | **Tested (Lab v0.9.20): FAIL** — net $5,659 → $5,318, DD $3,772 same; placebo level ka asar bhi utna; 6 saal me 6/6 saal kam |
| B39 Kernel-smooth W / M / H&S (B5 ka niyam): L8+ sirf W/M par, basket ke khilaaf M → freeze | ⭐ | baaki |
| B40 Triple penance: GK ke apne μ / σ se 95% DD + "paani ke neeche din" ki had → paar ho to EA paper / lot ½ (strategy switch, basket nahi kaatna) | ⭐⭐ | baaki — din-wise P/L se aasaan |
| B41 Bounce-count level (2+ bounce wala M15 level): deep bounce sirf uske paas; toota → ulti side freeze 60–120 min | ⭐⭐ | baaki — pehle shuffle control |
| B42 Trade-sequence entropy (M1 sign × tick-volume): kam entropy → START ruko / basket ke khilaaf freeze | ⭐ | baaki — pehle quintile vs agli chaal (shuffle ke saath) |
| B43 Risk-constrained Kelly: cycle list se base lot k, P(equity < 85%) ≤ 5% | ⭐⭐ | baaki — cycle list se aasaan |
| B44 OU half-life (M15): b ≥ 0 / half-life > P80 → START mana; basket umar > 3× half-life → us side freeze | ⭐ | baaki — pehle half-life vs cycle gehraai (shuffle control) |
| B45 London gold fix khidki (15:00 −10 / +15 min, 10:30 ±10 min): START mana + naye level ruko | ⭐⭐ | baaki — pehle minute-of-day volatility naapo (sirf timestamp) |
| B46 Inventory reservation price (A-S / Guéant): bhaari side agla level κ·abs(q)·σ² door, halki side paas; abs(q) ≥ Q (MAE P95) → bhaari side band | ⭐⭐ | baaki — κ 3 maan, B22a se bhi tulna |
| B47 Ghante-wise volatility (diurnal f_h, 15-min slot): gap × clamp(f_h, 0.7, 1.5); ATR / YZ / CHOP filter pehle deseasonalize; B30 khidki −10 / +5 min | ⭐⭐ | **Tested (Lab v0.9.32): FAIL** — mausam pakka (rank corr 0.90–0.98) par max DD same (Exness $3,772; 6 saal $11,720 vs $11,286); Exness net $6,273 vs $5,659, par 6 saal −$39,496 vs −$30,876 ($0.26: −$4,527 vs −$8,448, sirf 2026 ka 1 hard kam) — ulta sign; placebo / control bhi ±$13k |
| B48 Toota W / M (busted, Bulkowski): basket ke khilaaf pakka W / M toote → us side 2 ghante freeze + START mana | ⭐ | baaki — pehle cross study + placebo |
| B49 Tez trend beema (1M / 3M momentum, Harvey 2019): GK ke saath chhota alag trend leg | ⭐⭐ | baaki — Dukascopy 6 saal par (D1 se aasaan) |
| B50 Lee-Mykland jump flag (M15, K ≈ 150, deseasonalized): basket ke khilaaf jump → us side 3 ghante freeze + START mana (doosra jump → 6 ghante) | ⭐⭐ | **Tested (Lab v0.9.30): FAIL** — vol jhund ✔ (3h range ~1.4–1.7×) par disha ✘ (aage 42–51%); 6 saal −$30,690 vs −$30,876, $0.26 par −$13,756 vs −$8,448; 101 din $5,567 vs $5,659 (DD same) |
| B51 PBO / CSCV (S = 16, din-wise P/L, Dukascopy 6 saal): har idea ke variant chunne ka overfit naap | process | `shield.mjs --pbo` jodna — maujooda variant par pehle |
| B52 52-hafte High nearness (PTH = close ÷ 252-din high ≥ 0.97 → SELL START mana + L5+ freeze; PTL ≤ 1.03 → BUY ulta) | ⭐⭐ | baaki — Dukascopy 6 saal, har saal alag (2023–25 khaas); sirf D1 |
| B53 Soft martingale: lot seedhi 1.3× ki jagah linear (L16 51× → 7.7×, kul L16 218× → 69×) / L7+ linear; scorecard me equity DD ÷ balance DD | ⭐⭐ | **Tested (Lab v0.9.21): FAIL** — Exness 101 din pass (net $5,720 vs $5,659, DD $3,516 vs $3,772, WF pass) par 6 saal kul −$34,439 vs −$30,876 ($0.26: −$19,530 vs −$8,448); L7+ linear = same |
| B54 Realized skew / kurtosis (M5, din ka): abs(RSK) > P90 → START mana; basket ke khilaaf skew → L5+ freeze; RKU > P90 → gap × 1.5 | ⭐ | baaki — pehle RSK quintile vs agle din ki gehri basket / hard (6 saal, shuffle) |
| B55 Swing High / Low palat-ya-paar base rate; deep bounce (L8) sirf pakke swing ke 0.3 ATR andar | ⭐ | **Tested (Lab v0.9.22): FAIL** — 101 din net $5,106 vs $5,659 (DD $3,274 vs $3,772); 6 saal kul −$43,794 vs −$30,876, placebo bhi utna bura; swing palat ~54–59% vs aam bar ~51–59% |
| B56 Conditional Parameter Optimization (Chan): roz features (ER / CHOP / ADR / mom250 / PTH / RSK) se setting chuno — gap × {0.8, 1, 1.3}, deep bounce ON / OFF, START ON / ek side / OFF | ⭐ | baaki — din × setting P/L table (6 saal) + B51 PBO ke saath |
| B57 ε-drawdown run (Sornette, ε = kal ka σ): basket ke khilaaf run > P95 → us side naye level / deep bounce band; START sirf run < P80 | ⭐ | baaki — pehle gold ε-run table (6 saal) + random-samay freeze placebo |
| B58 BSADF explosive gauge (PSY, D1, wild-bootstrap cv): upar explosive → SELL START mana + SELL L5+ freeze; neeche explosive → BUY ulta (BIS: gold 2025 explosive = GK ka −$22,331 saal) | ⭐⭐ | **Tested (Lab v0.9.25): FAIL** — 6 saal apne spread kul −$27,155 vs −$30,876 (2024 bacha, placebo −$31,783), par $0.26 par −$10,160 vs −$8,448; 101 din 3 zone din (asar nahi); hard 16 me sirf 2 zone me |
| B59 Alag raftaar ki setting ka mel (Carver): gap × {1, 1.5, 2.25} har ek ⅓ lot, alag basket — sirf tab jab bure 5% din me bhi correlation kam | ⭐ | baaki — 3 sim, din-wise P/L correlation (saare + bure din), phir mel vs v1.13 |
| B60 φ samay-paimana (Safari-Schmidhuber): φ_hr madhyam zone (~0.7–1.8) basket ke khilaaf → us side L5+ ruko; bahut tez (> ~2, cubic palat) par deep bounce band nahi | ⭐⭐ | baaki — pehle gold ka apna b / c (φ bucket vs agle 1 / 4 ghante, 6 saal, shuffle) |
| B61 Din ke High / Low ka samay (Acar 1996, arcsine): basket ke khilaaf naya extreme + P(aur aage) oonchi → L8+ ruko; extreme "ban chuka" P oonchi par hi START / deep bounce | ⭐ | baaki — pehle extreme-hour histogram vs arcsine vs shuffle + conditional table (sirf M1 High / Low) |
| B62 "Dollar saath hai?" (EURUSD 60-min chaal): basket ke khilaaf gold ≥ 1.5 ATR + dollar bhi ≥ 1 ATR same disha → us side L5+ ruko + START mana 60 min | ⭐ | baaki — pehle naap (Exness 101 din EURUSDm + XAUUSDm): dollar-saath vs shaant chaal ka aage-chaal % + shuffle |
| B63 Conformal range band (TCP / ACI): agle 60 min ki 95% range U > L8 doori (~$6.4) → START mana; U se deep bounce ON / OFF | ⭐⭐ | baaki — pehle 6 saal coverage (95% ke paas?), phir gate vs v1.13 + random-skip placebo |
| B64 Weekend gap guard (Polikarpov 509 gap): Shukravaar close se ~2 ghante pehle START band, L3+ basket ki side me naye level band; Somvaar basket ke khilaaf gap > 0.25 ADR → us side 24 ghante freeze | ⭐ | baaki — pehle naap: v1.13 ki kitni buri basket (hard / L8+) weekend gap ke 24 ghante me bani (6 saal + 101 din) |
| B65 Kaminski-Lo "ρ ≥ SR" shart: rolling 1h / 4h ρ ≤ 0 (palat-mode) → stop / cut nahi; ρ ≥ had → us side L5+ band + START mana | ⭐⭐ | baaki — pehle naap: hard stop / L8+ basket se pehle ρ vs aam din (6 saal, shuffle) |
| B66 Floor / Ceiling regime (Bernut): H1 / H4 swing se ek-shart regime (1.5σ) — bear → BUY L5+ band + BUY START mana, bull ulta; HH-HL (B4) se kam palti | ⭐ | baaki — pehle naap: palti / saal + v1.13 ki buri basket me regime-khilaaf ka hissa vs base rate + shuffle (6 saal + 101 din) |
| B67 CUSUM edge-ghisa monitor (Njoroge / Baron-Yashchin): "bura cycle" (L6+ ya minus) ki dar par Bernoulli CUSUM, had Lab bootstrap se (saal me ≤ 1 jhootha) → alarm par lot ½ + L5+ band | ⭐⭐ | baaki — pehle v1.13 cycle list par replay: 2023–25 bure daur se kitna pehle alarm, 2022 / 2026 me kitne jhoothe; phir variant vs random lot-½ placebo |
| B68 Rollover spread guard: spread > ghante ke P90 × 3 wale minute me naya level / START / basket close / deep bounce band; rollover-minute equity DD alag | ⭐⭐ | baaki — pehle Dukascopy 6 saal ghante-wise spread table + v1.13 ke fill / close / hard us khidki me kitne aur unka P/L |
| B69 Permutation entropy (m 4, M5 / M15): PE < P10 + drift basket ke khilaaf → us side L5+ band + START mana | ⭐ | baaki — pehle PE bucket vs agle 4 ghante ki ≥ L8 chaal + shuffle + ER / CHOP correlation |
| B70 Point & Figure structure (box $2 / 0.5 ATR(H1), REV 3): basket ke khilaaf double-top / bottom breakout + column ≥ L8 doori → us side naye level + deep bounce ruko; START sirf chhote column me | ⭐ | baaki — pehle breakout ke baad 4 ghante ≥ $6.4 chaal % vs placebo (6 saal) |
| B71 DD lambai / gehrai 5% had (Rej-Seager-Bouchaud: ℓ ≈ 2.14 / SR², d ≈ 1.50 / SR): live equity DD had paar → lot ½ + L5+ band (review, kill nahi) | ⭐⭐ | baaki — shart SR > 0 (v1.13 ka 6-saal SR minus); 2023 / 2025 me had kitna pehle paar hui |
| B72 Measured move (Bulkowski): basket ke khilaaf leg 2 ka aam target (CPL + 60% × leg 1 / CPH − 43%) paar → us side naye level + deep bounce 2 ghante ruko; target L8 se door ho to START mana | ⭐ | baaki — pehle gold ka apna leg 2 ÷ leg 1 + placebo naap |
| B73 Vol targeting = tail beema (Harvey JPM 2018 / Cederburg JFE 2020): scalar = min(1, σ_ref ÷ σ_EWMA M5), < 0.5 par START mana; fixed, koi optimize nahi | ⭐⭐ | **Tested (Lab v0.9.31): FAIL** — $ σ = keemat ka level (2026 + Exness 101 din GK band, net 0); log σ: 101 din $3,991 / DD $2,469 vs $5,659 / $3,772, 6 saal −$34,943 vs −$30,876 ($0.26: −$11,315 vs −$8,448); sabse buri basket ~−$4,000 (hard stop fixed $) |
| B74 Darvas box gate (Bulkowski): H1 dabba (3 lower high = chhat, 3 higher low = farsh); basket ke khilaaf close bahar → us side naye level + deep bounce ruko; dabbe ke bahar naye high / low par START mana | ⭐ | baaki — pehle 6 saal H1 base rate vs placebo (B70 / B66 ke saath "structure gate" parivaar) |
| B75 Run-length trend ki umar (Sieczka-Hołyst): GK gap ($0.80) step par basket ke khilaaf chalu run ki lambai k; gold ka r(k) jawaan zone me → us side naya level + deep bounce ruko | ⭐ | baaki — pehle 6 saal run histogram + r(k) vs shuffle placebo |
| B76 Pivot S1 / R1 paar (Frykmer-Johnsson): basket ke khilaaf M5 close paar → 1–2 ghante freeze | ⭐ | baaki — priority neeche (B38 gol number freeze FAIL); "level paar" family ke saath ek naap |
| B77 Kase DevStop band (M15 TR2 mean + 1 / 2.2 / 3.6 SD): basket ke khilaaf chaal (basket ke extreme se) Dev3 paar → us side naye level + deep bounce ruko jab tak Dev1 ke andar | ⭐ | baaki — pehle Dev3 paar ke baad 4h aage chaal % vs placebo (3.6 × ATR) |
| B78 Kase Peak Oscillator (M15, n 8–65): basket ke khilaaf KPO > 2 aur peak-out nahi → deep bounce ruko; START sirf abs(KPO) < 1 | ⭐ | baaki — pehle KPO bucket vs agle 4h ≥ $6.4 chaal + shuffle (B55 deep-bounce sabak) |
| B79 Noise Area (Zarattini 2024): START session open se 14-din samay-wise seema; seema ke bahar basket ke khilaaf → naye level + deep ruko; START me bahar = START mana | ⭐⭐ | baaki — pehle seema paar ke baad aage chaal % (6 saal) vs andar wala samay |
| B80 Retracement quantile (Kempen-Maier-Paape: log-normal, Fib par jamaav nahi): basket ke khilaaf chaal ka correction < P50 → us side freeze; START sirf pichhli leg X ≥ P40 | ⭐⭐ | baaki — pehle gold X histogram + Fib vs padosi ratio (6 saal) |
| B81 0.95-CDaR (Chekhlov-Uryasev-Zabarankin): Lab scorecard me max DD ke saath "sabse bure 5% DD ka ausat"; ⭐⭐⭐ tabhi jab dono kam + net kam nahi; kai EA ka capital split | ⭐ / process | baaki — `cdar95` column, pichhle 7 test dobara padho |
| B82 Trend-scanning t (López de Prado, causal): M15 window 5–40, max |t| > nakli-gold P99 + L ≥ 20 basket ke khilaaf → us side naya level ruko; saare trend filter ki had isi null se | ⭐ | baaki — pehle gold vs nakli gold max |t| distribution + bucket vs agle 4h chaal |
| B83 Unexpected volume × return (Cespa-Sarno RFS): H1 / H4 tick volume ÷ same-ghanta 21-din ausat; khilaaf chaal uv > P80 = asli → L5+ ruko, uv < P30 = khokhli → normal | ⭐⭐ | baaki — Lab CSV me volume column check; D1 return × uv vs agle din (gold par palat?) + shuffle |
| B84 Tick depth + spread stress (Ayaz MQL5 24562: gold History Quality 100% par ~72.7% minute generated, real tick me 99.53% bar me minute ke andar spread badla): v1.14 MT5 test se pehle no-trade journal ≥ 95% real; Lab me fill par spread ×1.5 + rollover ×10 | ⭐⭐ / process | baaki — `--spread-stress` flag, 101 din + 6 saal |
| B85 Gold breakout edge 2018 ke baad gaya (Nakayama MQL5 776265: M15 32–960 bar har window Feb 2018 ke baad minus; ginti EA se mili to +0.415 → +0.007R): breakout-freeze gate ki priority neeche; Lab simulator ↔ MQL5 v1.13 parity checklist | ⭐⭐ | baaki — breakout ke baad aage chalne ka base rate vs placebo + SHIELD.md parity section |
| B86 GVZ implied vol (Luo-Qin-Ye FRL 2016 / Wei FRL 2020): GVZ_kal ÷ 252-din median > P95 → us din sirf START mana (lot nahi chhedna) | ⭐ | baaki — pehle GVZ data (FRED GVZCLS) Lab me + top-5% din par v1.13 hard / net vs B73b σ |
| B87 Options expiry din (Golez-Jackwerth JFE 2012 pinning; Baltussen et al. charm drift): gold OG expiry din range / pin hai to START normal, raat ka jhatka hai to expiry se pehle ki raat START mana | ⭐ | baaki — pehle expiry din + pichhli raat ka range / strike doori / palat % vs same-weekday placebo (6 saal) |
| B88 Session bahaav (Donati-Jung CBS 2019: purab ke ghante +18.6% / baaki −10.0% saalana; Blose et al. JEF 2018 raat plus / din minus): session drift 6 saal me ≥ 5/6 same sign + |t| ≥ 2 ho to bahaav ke khilaaf basket ke L5+ us session me freeze | ⭐ | baaki — pehle session drift / t / saal-wise sign table + shuffle placebo (sasta, sirf M1) |
| B89 Calendar effect ghisna (Baur autumn Sep t 2.64 → 2010 ke baad t −1.94, Chow p 0.027): har samay / calendar gate (B45 / B47 / B61 / B64 / B87 / B88) se pehle do-aadhe + saal-wise ≥ 5/6 + Exness 2026 jaanch; mahine ka gate kabhi nahi | ⭐ / process | Lab process me — agle calendar test se |
| B90 Record ginti (Wergen: random walk ⟨R_n⟩ ≈ √(4n/π), drift se linear; stock me moti poonch se ginti kam): basket ke khilaaf naye extreme ki ginti > nakli-gold bootstrap P95 (formula nahi) → us side L5+ freeze; START sirf jab R+ / R− dono P95 se neeche | ⭐ | baaki — pehle 6-saal M5 par R−(n) vs bootstrap P95, L8+ vs TP baskets (base rate + placebo); B74 / B66 / B75 se correlation |
| B91 CME margin badhaav = tanaav jhanda (Hardouvelis-Kim JMCB 1995: margin vol ka sanket, open interest ghatti; 2026: 6 → 8% 2 Feb, 8 → 9% 6 Feb): notice din + 2 trading din START mana + L5+ freeze (`MarginStressUntil` input) | ⭐ | baaki — pehle CME advisory se 2021–26 gold margin badhaav taareekh list, phir un din ki basket gehraai vs random-date placebo |
| B92 Fill seedhi + look-ahead audit (Carver qoppac 2025: wahi bracket-LIMIT niyam, fill andaaza badla to Sharpe 48.6 / 28.9 / 7.0 / −120; kitaab ki MR Sharpe > 2 forward-fill galti nikli): `shield.mjs --fill touch / through / next`, har idea ka sign teeno me same tabhi ⭐⭐⭐; anchor sirf band bar se | ⭐⭐ / process | baaki — sasta; **agle 17:13 test ke saath baseline par chalana behtar** (pichhle 8 test ke number ki jaanch) |
| B93 Wick imbalance (Su EJF 2015: upper shadow aage return ghataati, lower badhaati, dono vol badhaati; Dai et al. 2025 VIX ULD OOS R² 3.988%): H1 / H4 WI ≥ P90 (basket ke khilaaf) → us side L5+ freeze; S ≥ P90 → gap × 1.25 | ⭐ | baaki — pehle 6-saal WI / S decile vs agle 4 / 24 ghante return + range (saal-wise, placebo) |
| B94 Order block vs matched random zone (algolego: 23 andaaze, pool −1.73 pp CI me 0 — edge nahi): OB gate NAHI; Lab ke har level / zone idea ka placebo = same uchaai + doori + disha wala nakli zone, ⭐⭐⭐ ke liye pehle se tay had (\|z\| > 2 + doosre data par same sign) | ⭐ / process | kaam ka nahi (gate); placebo niyam agle structure test (B41 / B70 / B74) se |
| B95 Short-term trend ghisa (Kurth-Eisler-Rej-Bouchaud 2026: EWM-5 Sharpe 0.84 → 0.12, tootna sirf bade din par; chhota tick): bade-jhatke wale freeze (B28 / B33 / B48 / B62 / B77) priority neeche, kai-din trend gauge (B20 / B49 / B66) upar | ⭐⭐ | baaki — pehle D1 naap: gold > 1σ din ke baad 1 / 3 din continuation % vs < 1σ + shuffle (sasta) |
| B96 London subah ka size (Baraja MQL5 784160: gold 2021–26, London ≥ 30% ADR → NY me London open par wapas 34% vs chhoti subah 87%; close disha 51.3% coin-flip): London ≥ 30% ADR par uske khilaaf basket ka L5+ 08:00–12:00 NY freeze + ulti START mana jab tak London open ±0.1 ADR na aaye | ⭐ | baaki — pehle Lab naap: London bucket vs NY wapas %, matched-doori 5-ghante block control, saal-wise ≥ 5/6 |
| B97 Gold $100 gol number deewar nahi (Vu 2026: daily 2005–24, agle din 43.1% vs placebo 49.7%, Holm 0.090; $50 asar nahi): GK level / TP / deep bounce $x00 par snap nahi, gol number freeze trigger nahi; khiska placebo grid = Lab control | ⭐⭐ | niyam — B38 FAIL ka gold saboot; naya gate test nahi |
| B98 Iso-profit DD (Baldantoni MQL5 773495: 55 strategy, fixed lot Net÷DD 2.77 sthir, martingale 1.3 cap 8 2.52 / 2.0 cap 16 1.76 + RoR 18.9%; sequential, grid nahi): Lab scorecard me iso-profit DD + Net÷DD + block-bootstrap ruin; GK 1.3× seedhi vs flat × k (matched Exness net). Exness number par hisaab: B73b / B55a iso-profit DD ~$3,501 / ~$3,629 < $3,772, par 6 saal bure → faisla same | ⭐ / process | baaki — sasta scorecard column; flat × k test agle 17:13 ke liye ummeedwar |
| B99 Fractal dimension (Ehlers-Way High / Low FD, Sevcik FDI; Kristoufek-Vosvrda: D < 1.5 local trend, commodity me D–H ulta): M15 N 32, D < gold P10 + drift khilaaf → us side L5+ freeze; START sirf D ≥ P40 | ⭐ | baaki — pehle 6-saal FD decile naap + corr(FD, ER / CHOP); \|corr\| > 0.8 to drop |
| B100 Kagi / Renko H-volatility (Pastukhov TPA 2005; Sun WNE WP 2025: Wiener par ν = 2H, contrarian profit ≈ (2H − ν)·N — GK = contrarian H-strategy): H = GK gap, rolling 24h ν/H > nakli-gold P95 → START mana + khilaaf side L5+ freeze | ⭐ | baaki — pehle 6-saal saal-wise ν/H (H 0.8 / 1.6 / 3.2 / 6.4) vs GK saal-wise net |
| B101 Data-snooping Reality Check (STW JF 1999: 7,846 rule, 1987–96 best ka ~12% chance benchmark se behtar nahi; Aronson 6,402 rule, 0 significant): Lab tested-ledger (har variant + placebo ka din-wise farak) + pass par WRC / SPA p ≤ 0.10 | ⭐⭐ / process | baaki — maujooda 10 test se ledger + sanity WRC (B51 ke saath) |

**✅ Pehla Lab test hua (4 Dec 23:30, Ankush ki ijazat se):** INVESTOR-ID repo padha gaya, gold M1 data Lab me copy (`research/gold-killer/data/`), `shield.mjs` chala. v1.13 baseline (101 din, $10k): net **$5,659**, max DD **$3,772 (34.2%)**, max level 8, Ulcer 2.58. B22a: net $5,266 / DD $3,567 → ⭐⭐⭐ nahi (net kam). B22b fail. Note: deep bounce OFF akele net $7,071 / DD $3,397 par max L19 aur WF-2 DD 33.8% (baseline 27.7%) — sirf note, saboot nahi. Report: Lab `research/gold-killer/SHIELD.md`. **Ab har 17:13 run Lab me hi data se chalega.**

**~~Rukawat (4 Dec 17:13)~~ (hal ho gayi):** Lab repo mil gaya aur test script bhi ban gaya (`research/gold-killer/shield.mjs`: v1.13 baseline vs B22a / B22b, B24 MAE table, B26 Ulcer / Martin, walk-forward 60 / 40). **Par M1 data file (`XAUUSDm_M1.csv.gz`, Exness 101 din) Lab repo me nahi hai** — wo INVESTOR-ID repo me hai, jo is task ko nahi milta. Ilaaj (koi ek): (1) file Lab repo me `research/gold-killer/data/XAUUSDm_M1.csv.gz` par daal do, ya (2) scheduled task me INVESTOR-ID repo bhi jodo. Agle 17:13 run me file mili to turant chalega.

**✅ Update (3 Dec 23:13):** is run me SAMU-BACKTEST-LAB repo clone + pull ho gaya (padhne ka access mila). Kal (4 Dec) 17:13 ko pehla Lab test: v1.13 baseline vs B22, saath me B24 MAE table + B26 UI.

**⚠ Rukawat (3 Dec 17:13 bhi):** Lab repo phir nahi mila — aaj ka test nahi hua. Jab tak ye theek nahi, koi idea ⭐⭐⭐ par nahi pahunch sakta.

**⚠ Rukawat (2 Dec):** SAMU-BACKTEST-LAB repo is scheduled task ke session me add nahi hai → 17:13 wala test nahi chal sakta. Ankush claude.ai chat me dono repo (EA-STORAGE + SAMU-BACKTEST-LAB) add karke task dobara banwaye.

**🧪 Lab test 2 (5 Dec 17:13, Lab v0.9.13): B37 basket stop FAIL.** v1.13 net $5,659 / DD $3,772 (34.2%) → stop 4%: net **−$2,213** / DD $2,706; 3%: −$702 / $1,570; 5%: −$1,378 / $2,158; walk-forward bhi minus. Seekh: GK ka profit gehri basket ke wapas aane se — basket kaatna = edge khatam; raasta gehri basket banne se **pehle** rokna (gate / freeze) ya strategy-level switch (B40). Data: INVESTOR-ID me 19 Nov ke baad naya gold M1 nahi (wahi 101 din).

**🧪 Lab test 3 (6 Dec 17:13, Lab v0.9.20): B38 gol number freeze FAIL.** Exness 101 din: v1.13 net $5,659 / DD $3,772 → B38 net $5,318 / DD $3,772. Placebo (gol nahi) level ka asar bhi utna hi bada → farak raaste ki kismat, gol number nahi.

**⚠ BADI KHABAR — pehla 6-saal check (Lab ka Dukascopy XAUUSD M1 2021–2026, $10k har saal alag):** GOLD KILLER v1.13 (apna spread): 2021 **−$3,985** · 2022 +$1,039 · 2023 **−$9,419** (1 baar account khatam) · 2024 **−$7,080** · 2025 **−$22,331** (2 baar khatam) · 2026 +$10,900. Kul −$30,876, deep hard ($4k) 19 baar. Spread $0.26 (Exness jaisa) par bhi 4 / 6 saal minus (kul −$8,448). Milaan: same Aug–Nov 2026 khidki Dukascopy $5,880 vs Exness $5,659 → data theek. **Matlab:** 101-din ka plus ek achha daur tha; v1.13 lambe samay me ek-taraf trend saal (2023–25) me haarta hai. Ye live account ke khatre ki baat hai — **23:13 (Raviwaar, hafte ka saar) run me Ankush ko zaroor batana.** Aage se har Shield idea `node shield.mjs --dk` (6 saal) par bhi; sujhav (Ankush decide kare): README "BANA SAKTE HAIN" shart me "6 saal me bhi DD kam + net kam nahi" jodna.

**🧪 Lab test 4 (9 Dec 17:13, Lab v0.9.21, PR #44): B53 seedhi-line lot FAIL.** Exness 101 din: v1.13 net $5,659 / DD $3,772 → B53a net **$5,720** / DD **$3,516** (WF-1 $3,582 / $3,516, WF-2 $2,138 / $2,589 — dono pass). **Par 6 saal Dukascopy:** kul −$30,876 → **−$34,439** ($0.26 spread: −$8,448 → −$19,530); 2021 / 2022 / 2024 behtar, 2023 / 2025 / 2026 bura → README "baaki kharab nahi hua" shart toot-ti hai → ⭐⭐⭐ nahi. B53b (L7+ linear) = baseline same (GK L8 se aage nahi jaata). **Seekh:** har bure saal ki sabse buri basket ≈ −$4,000 = deep bounce (0.20 × 2) + hard stop; balance DD $19 vs equity DD $3,772 (~200×, B53 paper ka naap). Data: INVESTOR-ID wahi file (10 Aug → 19 Nov 2026), naya nahi.

**🧪 Lab test 5 (10 Dec 17:13, Lab v0.9.22, PR #46): B55 swing-gated deep bounce FAIL.** Exness 101 din: v1.13 net $5,659 / DD $3,772 → B55a net **$5,106** / DD **$3,274** (net −9.8%, WF-1 net −17%). 6 saal Dukascopy: kul −$30,876 → **−$43,794** ($0.26: −$8,448 → −$28,118), hard 19 → 22; placebo (aam M15 bar) bhi −$43,500 → deep bounce ko rokna / der karna khud nuksaan, swing wajah nahi. Base rate: pakka swing par +1 ATR palat ~54–59% vs aam bar ~51–59% (edge ~1–3 point). **Control note (pehle se tay idea nahi):** deep bounce lot 0.10 → 6 saal −$19,171 (hard 14, blown 2) par 101 din net −12% → README shart nahi. Data: INVESTOR-ID wahi file (10 Aug → 19 Nov 2026), naya nahi.

**🧪 Lab test 6 (11 Dec 17:13, Lab v0.9.25, PR #50): B58 BSADF explosive gate FAIL.** Niyam (test se pehle): ln D1 close, rolling 120 din, cv95 (MC) 0.646, zone = 2 din lagaatar → zone me trend ki ulti side nayi basket nahi. Exness 101 din: v1.13 $5,659 / DD $3,772 → B58a $5,653 / $3,772 (sirf 3 zone din). **6 saal Dukascopy:** kul −$30,876 → **−$27,155** (2024 −$7,080 → −$3,228; placebo −$31,783 = zone me asli jaankari) **par** $0.26 spread par −$8,448 → **−$10,160** (2026 blown +1) → README shart nahi. B58b (dono side band): $0.26 par −$8,423 (barabar) par blown 1 → 2, 101 din net −3.6%. **Seekh:** v1.13 ke 16 hard / blown me sirf 2 zone din me; 2025 ke 9 hard me 5 BUY (Apr / May / Oct / Nov ki tez girawat, kai 200–600 min me hard) → khatra **ghanton ki tez chaal**, D1 bubble nahi.

**🧪 Lab test 7 (12 Dec 17:13, Lab v0.9.30, PR #52): B50 Lee-Mykland jump freeze FAIL.** Niyam (test se pehle): M15, deseasonalize 20 din, bipower K 150, |L| > 5.14 → khilaaf side 180 min freeze (doosra jump 360). Exness 101 din (31 jump): $5,567 vs $5,659, DD same $3,772. **6 saal (1,591 jump):** apna spread −$30,690 vs −$30,876 (2025 −$16,141 vs −$22,331, par 2021 −$8,474 vs −$3,985 + blown 1); **$0.26: −$13,756 vs −$8,448**; placebo ($0.26) −$10,248. Naap: jump ke baad volatility badhti (3h range median ~1.4–1.7×) par disha nahi (aage 42–51%) → khilaaf side rokna = recovery chhodna. Data: Exness md5 same (10 Aug → 19 Nov 2026, naya nahi).

**🧪 Lab test 8 (13 Dec 17:13, Lab v0.9.31, PR #53): B73 vol targeting FAIL.** Niyam (test se pehle): M5 EWMA σ (half-life 20 din), kal ke σ se s = min(1, σ_ref ÷ σ), σ_ref = 6 saal median, s < 0.5 → START mana, lot × s. **B73a ($ σ):** gold $1,800 → $4,000+ hone se $ chaal do guna → 2026 me har din START mana → Exness 101 din net **0** (v1.13 $5,659); 6 saal −$29,002 vs −$30,876 par $0.26 par −$11,248 vs −$8,448. **B73b (log σ):** 101 din net **$3,991** / DD **$2,469** (v1.13 $5,659 / $3,772 — DD −35%, net −29%); 6 saal **−$34,943** vs −$30,876 ($0.26: −$11,315 vs −$8,448), 2026 +$10,900 → −$3,062. Placebo (s saal ke andar shuffle) 2025 me lagbhag utna hi bacha → fayda "kam trade" se, sahi din se nahi. **Seekh:** har variant me sabse buri basket ~−$4,000 → GK ki poonch **hard stop $4,000 (fixed $)** tay karta hai, lot nahi; agla size-wala test hard stop ko bhi saath scale kare (pehle se tay). Data: Exness md5 same (10 Aug → 19 Nov 2026, naya nahi).

**🧪 Lab test 9 (14 Dec 17:13, Lab v0.9.32, PR #54): B47 ghante-wise gap FAIL.** Niyam (test se pehle): M15 range har UTC 15-min slot, pichhle 20 din ka median ÷ saare slot ka median = f (clamp 0.7–1.5), L2+ gap = $0.80 × f. Sthirta (B89 niyam): saal-wise rank corr 0.90–0.98, Exness vs Dukascopy 0.87 (tez 13:30–14:30 UTC, shaant 21:00–21:45). Exness 101 din: v1.13 $5,659 / DD $3,772 → **B47a $6,273 / DD $3,772** (WF-1 $4,027, WF-2 $2,247 / DD $733; placebo $5,689, control $5,496). **6 saal:** −$30,876 → **−$39,496** (2025 −$32,149, blown +1); $0.26 par −$8,448 → −$4,527 (sirf 2026 ka ek hard stop kam; 4 / 6 saal bura). DD kahin kam nahi + spread ke saath sign ulta → ⭐⭐⭐ nahi. **Naya sabak:** placebo / control (sirf gap thoda hilana) bhi 6 saal kul me ±$13k hile → GK ka nateeja 2–3 hard stop ($4,000) ki kismat; **~$10k se chhota farak = shor** — aage ⭐⭐⭐ sirf placebo se saaf bade farak par. Data: INVESTOR-ID dobara, md5 same (10 Aug → 19 Nov 2026).

**Lab-saabit ⭐⭐⭐ (Plan 1): 0** — tested: B22a (net kam), B22b (fail), B37 (fail), B38 (fail), B53 (101 din pass, 6 saal fail), B55 (fail), B58 (fail), B50 (fail), B73 (fail), B47 (fail).

**Agla kadam:** har 17:13 ek untested idea, Exness 101 din + **6 saal Dukascopy** (dono spread) + placebo. Test 8 + 9 sabak: lot / vol / gap badalne se sabse buri basket (~−$4,000 = hard stop) aur max DD nahi badalte, aur ±$10k shor ke andar reh jaate → agla test **hard stop wali basket ki shuruaat / haalat** par: (1) sasta naap — 6 saal ke ~19 hard stop basket kis START (09:00 / 22:30), kis din (weekday / news), kitne din ke trend me shuru hue (B95 / B20 / B66 kai-din gauge) vs aam basket; (2) phir wahi gate jo un baskets ko pehle se pakde (jaise B63 conformal START gate ya B20 mom250 ulti side). B92 fill seedhi baseline par saath.

**"BANA SAKTE HAIN" message:** jab 3+ idea ⭐⭐⭐ ho aur DD kam + profit kam na ho (README ke niyam).

## Message log
| Date | Message |
|---|---|
| 16 Dec 2026 05:13 IST | Chhota failure message bheja: 15 Dec ke 11:13 / 17:13 / 23:13 ke 3 run repo me nahi (17:13 Lab test + din ka saar nahi gaya). Naye: B100 kagi H-volatility (⭐), B101 data-snooping Reality Check (⭐⭐ / process); B71 me Landolfi short-vol DD 1.32× line. LPPLS gold / Taranto grid SDE = kaam ka nahi. Test nahi (sirf 17:13). |
| 15 Dec 2026 05:13 IST | Message nahi (niyam: sirf 23:13 / ⭐⭐⭐ / BANA SAKTE HAIN). Naye: B98 iso-profit DD — martingale vs bada fixed lot (⭐ / process), B99 fractal dimension khurdurapan (⭐). MC reshuffle 781875 / Kelly prototype 23699 / EQH-EQL scripts = kaam ka nahi. Test nahi (sirf 17:13). Plan 1 ⭐⭐⭐: 0. |
| 14 Dec 2026 23:13 IST | Din ka saar bheja: aaj 8 naye idea (B90–B97), kul 102 (A1–A5 + B1–B97); Lab test 9 B47 ghante-wise gap FAIL; Plan 1 me Lab-saabit ⭐⭐⭐ = 0. Is run: B96 London subah ka size → NY wapas (⭐), B97 gold $100 gol number placebo se kam (⭐⭐ — Signal AI B38 LIMIT line hataayi); volume profile / Basso random entry / critical slowing down / gold ML papers = kaam ka nahi |
| 14 Dec 2026 17:13 IST | Message nahi (niyam: koi idea ⭐⭐⭐ par nahi pahuncha). Lab test 9: B47 ghante-wise gap FAIL (Exness net $6,273 vs $5,659 par DD same; 6 saal −$39,496 vs −$30,876, $0.26 par −$4,527 vs −$8,448 — ulta sign, shor ±$13k). Naye: B94 order block vs random zone (⭐ / process), B95 trend ghisa — Bouchaud 2026 (⭐⭐) — 23:13 din ke saar me. Plan 1 ⭐⭐⭐: 0. |
| 14 Dec 2026 11:13 IST | Message nahi (niyam: sirf 23:13 / ⭐⭐⭐ / BANA SAKTE HAIN). Naye: B92 fill seedhi + look-ahead audit (⭐⭐ / process), B93 wick imbalance (⭐); B46 me Ahuja et al. OU note. Elliott wave = kaam ka nahi. Test nahi (sirf 17:13). Plan 1 ⭐⭐⭐: 0. |
| 14 Dec 2026 05:13 IST | Message nahi (niyam: sirf 23:13 / ⭐⭐⭐ / BANA SAKTE HAIN). Naye: B90 record ginti (⭐), B91 CME margin jhanda (⭐); B43 me Baker-McHale shrink-Kelly line. Test nahi (sirf 17:13). Plan 1 ⭐⭐⭐: 0. |
| 13 Dec 2026 23:13 IST | Din + hafte ka saar bheja (Raviwaar). Aaj 8 naye idea (B82–B89), kul 94 (A1–A5 + B1–B89). Hafta (9–13 Dec; 7–8 Dec ke run nahi chale): 40 naye idea (B50–B89), 5 Lab test (B53, B55, B58, B50, B73) sab FAIL; Plan 1 me Lab-saabit ⭐⭐⭐ = 0. Is run: B88 session bahaav (⭐), B89 calendar ghisna (⭐ / process); Corwin-Schultz spread andaaza + weekday effect = kaam ka nahi |
| 13 Dec 2026 17:13 IST | Message nahi (niyam: sirf 23:13 / ⭐⭐⭐ / BANA SAKTE HAIN). Naye: B86 GVZ implied vol (⭐), B87 options expiry din (⭐). Lab test 8: B73 vol targeting FAIL (log σ: 101 din DD −35% par net −29%; 6 saal −$34,943 vs −$30,876). Plan 1 ⭐⭐⭐: 0. |
| 13 Dec 2026 11:13 IST | Message nahi (niyam: sirf 23:13 / ⭐⭐⭐ / BANA SAKTE HAIN). Naye: B84 MT5 tick depth + spread stress (⭐⭐ / process), B85 gold breakout edge 2018 ke baad gaya + Lab simulator parity (⭐⭐); kaam ka nahi: information-driven bars, Heikin-Ashi, piercing / dark cloud, Forecast-to-Fill, LSTM 172% |
| 13 Dec 2026 05:13 IST | Message nahi (niyam: sirf 23:13 / ⭐⭐⭐ / BANA SAKTE HAIN). Naye: B82 trend-scanning t (⭐ — nakli-gold se had), B83 unexpected volume × return (⭐⭐); Ichimoku = kaam ka nahi (FX me profitable setting nahi) |
| 12 Dec 2026 23:13 IST | Din ka saar: 12 Dec ko 8 naye idea (B74–B81), kul 86 (A1–A5 + B1–B81); Lab test 7 B50 jump freeze FAIL; Plan 1 me Lab-saabit ⭐⭐⭐ = 0. Is run: B80 retracement quantile (⭐⭐), B81 CDaR (⭐ / process); harmonic pattern + BOCPD order-flow = kaam ka nahi |
| 12 Dec 2026 17:13 IST | Message nahi (niyam: koi idea ⭐⭐⭐ par nahi pahuncha). Lab test 7: B50 jump freeze FAIL (6 saal −$30,690 vs −$30,876, $0.26 par −$13,756 vs −$8,448). Naye: B77 Kase DevStop (⭐), B78 Kase KPO (⭐), B79 Noise Area (⭐⭐) — 23:13 din ke saar me |
| 12 Dec 2026 11:13 IST | Message nahi (niyam: sirf 23:13 / ⭐⭐⭐ / BANA SAKTE HAIN). Naye: B75 run-length trend ki umar, B76 pivot uchhal (dono ⭐); MQL5 grid blogs + push-response paper = kaam ka nahi |
| 12 Dec 2026 05:13 IST | Message nahi (niyam: sirf 23:13 / ⭐⭐⭐ / BANA SAKTE HAIN). Naya: B74 Darvas box (⭐); B44 me Amaral no-churn band, B43 me Maier-Paape current-DD fraction; gold MF-DFA / Hurst = kaam ka nahi |
| 11 Dec 2026 23:13 IST | Din ka saar: 11 Dec ko 8 naye idea (B66–B73), kul 81; Lab test 6 B58 BSADF explosive gate FAIL; Plan 1 me Lab-saabit ⭐⭐⭐ = 0. Is run: B72 (⭐), B73 (⭐⭐); gold–silver lead-lag + AegisGrid blogs = kaam ka nahi |
| 11 Dec 2026 17:13 IST | Message nahi (niyam: koi idea ⭐⭐⭐ par nahi pahuncha). Lab test 6: B58 BSADF gate FAIL (6 saal −$27,155 vs −$30,876, par $0.26 par −$10,160 vs −$8,448). Naye: B70 (⭐), B71 (⭐⭐); Zone Recovery = kaam ka nahi — 23:13 din ke saar me |
| 11 Dec 2026 11:13 IST | Message nahi (niyam: sirf 23:13 / ⭐⭐⭐ / BANA SAKTE HAIN). Naye: B68 (⭐⭐), B69 (⭐); §71 30 Jan 2026 stress-din note; Batten 2018 MA = kaam ka nahi |
| 11 Dec 2026 05:13 IST | Message nahi (niyam: sirf 23:13 / ⭐⭐⭐ / BANA SAKTE HAIN). Naye: B66 (⭐), B67 (⭐⭐); §69 Bulkowski key reversal = kaam ka nahi |
| 10 Dec 2026 23:13 IST | Din ka saar: 10 Dec ko 8 naye idea (B58–B65), kul 73; Lab test 5 B55 swing-gated deep bounce FAIL; Plan 1 me Lab-saabit ⭐⭐⭐ = 0 |
| 10 Dec 2026 17:13 IST | Message nahi (niyam: koi idea ⭐⭐⭐ par nahi pahuncha). Lab test 5: B55 swing-gated deep bounce FAIL (6 saal −$43,794 vs −$30,876). Naye: B62 (⭐), B63 (⭐⭐) — 23:13 din ke saar me |
| 10 Dec 2026 11:13 IST | Message nahi (niyam: sirf 23:13 / ⭐⭐⭐ / BANA SAKTE HAIN). Naye: B60 (⭐⭐), B61 (⭐) |
| 10 Dec 2026 05:13 IST | Message nahi (niyam: sirf 23:13 / ⭐⭐⭐ / BANA SAKTE HAIN). Naye: B58 (⭐⭐), B59 (⭐) |
| 9 Dec 2026 23:13 IST | Din ka saar: 9 Dec ko 8 naye idea (B50–B57), kul 65; Lab test 4 B53 linear lot — 101 din pass, 6 saal FAIL; Plan 1 me Lab-saabit ⭐⭐⭐ = 0 |
| 9 Dec 2026 17:13 IST | Message nahi (niyam: koi idea ⭐⭐⭐ par nahi pahuncha). Lab test 4: B53 101 din pass par 6 saal FAIL. Naye: B54, B55 (dono ⭐) — 23:13 din ke saar me |
| 9 Dec 2026 11:13 IST | Message nahi (niyam: sirf 23:13 / ⭐⭐⭐ / BANA SAKTE HAIN). Naye: B52, B53 (dono ⭐⭐) |
| 9 Dec 2026 05:13 IST | Run fail ki khabar: 6 Dec 23:13 → 8 Dec 23:13 ke 8 run repo me nahi (usage limit lagta hai), Raviwaar ka hafte ka saar + 6-saal GK v1.13 nateeja nahi gaya tha → ek chhota message + 1 line push. Naye: B50, B51 |
| 6 Dec 2026 17:13 IST | Message nahi (niyam: sirf 23:13 / ⭐⭐⭐ / BANA SAKTE HAIN). B38 FAIL + 6-saal GK v1.13 nateeja 23:13 hafte ke saar me jaayega |
| 5 Dec 2026 23:13 IST | Din ka saar: 5 Dec ko 8 naye idea (B36–B43), kul 51; Lab test B37 basket stop FAIL (net minus); Plan 1 me Lab-saabit ⭐⭐⭐ = 0 |
| 4 Dec 2026 23:35 IST | Ankush: "INVESTOR-ID repo jod sakte ho" → data Lab me, pehla test: B22a DD −5.4% / net −6.9% (⭐⭐⭐ nahi), B22b fail; Plan 1 Lab-saabit ⭐⭐⭐ = 0 |
| 4 Dec 2026 23:13 IST | Din ka saar: 4 Dec ko 9 naye idea (B27–B35), kul 43; Lab test nahi chala (shield.mjs taiyaar, gold M1 data Lab repo me nahi); Plan 1 me Lab-saabit ⭐⭐⭐ = 0 |
| 4 Dec 2026 17:13 IST | Test fail: Lab script taiyaar (shield.mjs, Lab v0.9.10) par M1 data file Lab repo me nahi (INVESTOR-ID me) — Ankush ko bataya + 2 ilaaj |
| 3 Dec 2026 23:13 IST | Din ka saar: 3 Dec ko 12 naye idea (B15–B26), kul 34; Lab test nahi hua (17:13 repo nahi mila), 23:13 par Lab repo mil gaya; Plan 1 me Lab-saabit ⭐⭐⭐ = 0 |
| 3 Dec 2026 17:13 IST | Test fail: SAMU-BACKTEST-LAB repo scheduled task ko nahi mila (dobara). Ankush ko bataya + theek karne ka tareeka |
| 2 Dec 2026 23:25 IST | Ankush: pehli priority SAMUSIGNAL AI ki analysis behtar karna (manual trade), auto EA bhi saath → Plan 2 joda |
| 2 Dec 2026 23:13 IST | Din ka saar: 22 ideas, 3 naye (B12–B14), Lab test nahi (Lab repo scheduled task ko nahi mila), Plan 1 me Lab-saabit ⭐⭐⭐ = 0 |
