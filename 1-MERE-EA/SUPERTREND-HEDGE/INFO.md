# SUPERTREND HEDGE

| | |
|---|---|
| Latest version | **v1.19** |
| Symbol | XAUUSD |
| Status | ⚪ Band — v2.00 me SUPERTREND GRID ne iski jagah li |
| Code files | 20 (folder `code/`) |

## Strategy (short me)
Supertrend direction + 2x hedge cycle, partial close, lock mode, cycle TP. 28 Oct 2026 ko ek hi din me v1.00 → v1.19.

## Sab versions

| File | Date | Kahan se mila |
|---|---|---|
| `SUPERTREND HEDGE v1.19.mq5` | 2026-10-28 | Samusignal · main |
| `SUPERTREND HEDGE v1.18.mq5` | 2026-10-28 | Samusignal · main |
| `SUPERTREND HEDGE v1.17.mq5` | 2026-10-28 | Samusignal · main |
| `SUPERTREND HEDGE v1.16.mq5` | 2026-10-28 | Samusignal · main |
| `SUPERTREND HEDGE v1.15.mq5` | 2026-10-28 | Samusignal · main |
| `SUPERTREND HEDGE v1.14.mq5` | 2026-10-28 | Samusignal · main |
| `SUPERTREND HEDGE v1.13.mq5` | 2026-10-28 | Samusignal · main |
| `SUPERTREND HEDGE v1.12.mq5` | 2026-10-28 | Samusignal · main |
| `SUPERTREND HEDGE v1.11.mq5` | 2026-10-28 | Samusignal · main |
| `SUPERTREND HEDGE v1.10.mq5` | 2026-10-28 | Samusignal · main |
| `SUPERTREND HEDGE v1.09.mq5` | 2026-10-28 | Samusignal · main |
| `SUPERTREND HEDGE v1.08.mq5` | 2026-10-28 | Samusignal · main |
| `SUPERTREND HEDGE v1.07.mq5` | 2026-10-28 | Samusignal · main |
| `SUPERTREND HEDGE v1.06.mq5` | 2026-10-28 | Samusignal · main |
| `SUPERTREND HEDGE v1.05.mq5` | 2026-10-28 | Samusignal · main |
| `SUPERTREND HEDGE v1.04.mq5` | 2026-10-28 | Samusignal · main |
| `SUPERTREND HEDGE v1.03.mq5` | 2026-10-28 | Samusignal · main |
| `SUPERTREND HEDGE v1.02.mq5` | 2026-10-28 | Samusignal · main |
| `SUPERTREND HEDGE v1.01.mq5` | 2026-10-28 | Samusignal · main |
| `SUPERTREND HEDGE v1.00.mq5` | 2026-10-28 | Samusignal · main |

## Code header — `SUPERTREND HEDGE v1.19.mq5`

```
//+------------------------------------------------------------------+
//|                                   SUPERTREND HEDGE v1.19.mq5     |
//|                 Ankush New Vision - Supertrend + 2x hedge cycle  |
//+------------------------------------------------------------------+
//| CHANGELOG                                                        |
//| v1.19 (28-Oct-2026) - Poora code review (Ankush: kuch galat hai): |
//|  1. DUPLICATE GUARD: kabhi 2 hedge khul gaye (pehle log me dikhe)  |
//|     to hedge main se bada -> net ulti exposure -> DD badhta. Ab    |
//|     hedge ka kul lot main x mult se zyada ho to sabse naya extra   |
//|     hedge turant band (lock 1:1 wapas)                             |
//|  2. RACE GUARD: market hedge bhejne se thik pehle positions dobara |
//|     gine - usi pal Stop bhar gaya ho to doosra nahi                |
//|  3. CHURN REF RESET: +$0.20 ke baad wala "aage jaao" niyam price   |
//|     level ke main wali taraf wapas jaaye to khatam (warna agla     |
//|     hedge bekaar me 0.30-0.50 aage lagta, DD zyada)                |
//| v1.18 (28-Oct-2026) - LOCK ME LOSS BOOK NAHI (Ankush: kisi bhi     |
//|  angle se loss nahi). Hedge khula ho to main ka server TP hata     |
//|  dete hain - pehle main TP par band hota aur hedge loss me band    |
//|  hota (cycle ~-3.3). Ab lock me cycle sirf tab band jab poore      |
//|  cycle ka kul (band +$0.20 + khuli trades) >= +$1. Hedge band ho   |
//|  aur main akela ho to cycle wala TP wapas. Input InpNoLossClose    |
//| v1.17 (28-Oct-2026) - HEDGE KABHI LOSS ME NAHI KATEGA (Ankush ki  |
//|  History se: 13:xx cycle me hard SL 9 baar x -1.24 = -11.16, price |
//|  hedge level ke aas-paas ghoom raha tha). 0.01 hedge = main jitna |
//|  -> price ulta jaaye to hedge jitna gawaye main utna kamaye, DD   |
//|  nahi badhta. Isliye InpHedgeNoLossCut (default true): hard SL aur |
//|  M1 cut band, pehle se laga loss-side SL bhi hata dete hain.      |
//|  Hedge sirf +$0.20 par band (pehle $0.20 ke aage jaaye tab).      |
//| v1.16 (28-Oct-2026) - Ankush ke Experts log se (equity 95 -> 88):  |
//|  1. CHURN FIX: hedge +$0.20 par band hote hi price emergency level |
//|     ke paar hone se turant naya hedge khul jaata (har chakkar      |
//|     +0.20 - spread = ~0). Ab profit wale hedge ke baad naya hedge  |
//|     tabhi jab price us band hone wale price se InpHedgeEmergency   |
//|     (0.30) aur aage jaaye, ya M1 candle uske paar band ho          |
//|  2. FROZEN FIX: server par +$0.20 SL laga ho to EA khud band nahi  |
//|     karta (broker freeze se "10029 frozen" aata tha)              |
//| v1.15 (28-Oct-2026) - HYBRID hedge (default). Ankush: M1 CLOSE me |
//|  hedge der se lagta, spike me DD badhta (screenshot: -4.47, hedge |
//|  nahi). Ab: M1 candle level ke paar band -> market hedge, AUR     |
//|  level se InpHedgeEmergency (0.30) aage server par Stop order ->  |
//|  spike me turant hedge (VPS band ho tab bhi). Duplicate se bachne |
//|  ke liye M1 hedge se pehle Stop hatate hain; hat-na fail = bhar   |
//|  chuka -> doosra nahi. Hedge lagne tak main loss ~$3.3 (Ankush:   |
//|  DD $3-3.5 se upar nahi) + spread / slippage                       |
//|  FIX: hedge +$0.20 par band hua to price level ke paar hi tha;    |
//|  naya hedge "pehle level ke peeche jao" ka intezaar karta tha ->  |
//|  main akela (screenshot -6.20). Ab M1 CLOSE / HYBRID me ye        |
//|  intezaar nahi: agli M1 close / emergency Stop par turant hedge   |
//|  FIX: log me "cancel ... [invalid request]" - ab sirf asli        |
//|  pending (Stop / Limit) hataye jaate hain, market order nahi      |
//| v1.14 (28-Oct-2026) - Ankush:                                     |
//|  1. Hedge ab 0.01 (main jitna, InpHedgeMult 1.0). Partial / $1    |
//|     lock apne aap band (hedge main se bada nahi)                  |
//|  2. Partial limit band (InpMaxPartials -1)                        |
//|  3. FIX: whipsaw me sirf LOSS me kate hedge gine jaate hain.      |
//|     Pehle +$0.20 par band hua hedge bhi gina jaata tha            |
//|  4. LOSS HEDGE limit band (InpMaxWhipsaw -1) aur 60 sec cooldown  |
//|     band (InpHedgeCooldown 0). M1 CLOSE mode me ek candle par ek  |
//|     hi hedge waise bhi                                            |
//|  Hedge: +$0.20 ke upar gaya -> SL entry + $0.20. Nahi pahuncha -> |
//|  M1 cut / hard SL. Baaki v1.13 jaisa                              |
//| v1.13 (28-Oct-2026) - Ankush: saari setting default me hi, kuch   |
//|  badalna na pade. Din target 5 -> 10, Max DD 10 -> 20 (live)     |
//|  setting). Baaki default pehle se live jaise. Niyam v1.12 jaise   |
//| v1.12 (28-Oct-2026) - Ankush: hedge 0-0 par nahi, kam se kam     |
//|  +$0.20 profit lekar band. 0.02 hedge aur partial ke baad bacha   |
//|  0.01 dono: profit $0.20 ke upar gaya -> server SL = entry +      |
//|  $0.20 (0.02 par 0.10 price, 0.01 par 0.20 price). Aage chale to  |
//|  chalne do, wapas $0.20 par aaye to band. Input InpHedgeMinProfit |
//|  Jo hedge $0.20 tak nahi pahuncha -> M1 cut / hard SL (v1.11)     |
//| v1.11 (28-Oct-2026) - Ankush: hedge 1-3 SECOND me kat jaata tha   |
//|  (entry se 1 tick ulta = turant cut). Ab jo hedge abhi profit me  |
//|  nahi aaya, wo tabhi katega jab 1 min (M1) candle hedge level ke  |
//|  ANDAR wapas band ho. Beech ki upar-neeche me hedge chalta rahega. |
//|  Bachav: server par HARD SL entry se 1.00 (InpBackupSL). Profit    |
//|  me aane ke baad wala asli 0-0 BE pehle jaisa                     |
//| v1.10 (28-Oct-2026) - NAKLI HEDGE KAM (Ankush: BE par loss band)  |
//|  Hedge level chhoo kar turant laut-ta tha -> spread jitna loss.   |
//|  Ab "Hedge Entry Mode":                                           |
//|   0 TOUCH    : pehle jaisa, level chhoote hi (Buy/Sell Stop)      |
// … (aage file me)
```

## Build log (purani STATE.md files se)

### SUPERTREND HEDGE v1.19 — poora code review (28 Oct 2026)

- **Ankush:** abhi bhi kuch galat ho raha hai, poora setup check karo.
- **Sahi mila:** Supertrend (TV jaisa, band candle), nayi M5 candle par entry, hedge level (main ± 3), HYBRID emergency Stop (± 0.30, server), +$0.20 SL (Ask/Bid ke baad asli profit), lock me main TP hatna, cycle kul +$1, Max DD, din target, news, manual close ginti.
- **Kamiyan (fix):** (1) kabhi 2 hedge khule (pehle log me 06:20:43 / 06:20:46) to hedge > main → net ulti exposure → DD badhta; ab extra (sabse naya) hedge turant band · (2) market hedge se thik pehle positions dobara gine (usi pal Stop bhara ho to doosra nahi) · (3) +$0.20 ke baad wala "aage jaao" niyam price level ke main wali taraf wapas jaaye to reset.
- **Dhaanche ki seema (bug nahi):** lock me cycle tab tak atka rahega jab tak kul +$1 na bane; price main ki taraf bhaag jaaye aur hedge kabhi +$0.20 na dekhe to lock lamba chalega (swap). Yahan compile / tester nahi — VPS par compile + Strategy Tester (real ticks).

### SUPERTREND HEDGE v1.18 — lock me loss book nahi (28 Oct 2026)

- **Ankush:** hedge ka kaam sirf main ko sambhalna, DD maintain rahe; chop me +$0.20 book ho rahe hain to loss kisi bhi angle se nahi hona chahiye.
- **Bacha hua loss point:** lock ke dauraan main ka server TP lagta → main +$1 par band, cycle khatam hone par hedge ~−4.3 me band → cycle ~−3.3.
- **Fix (`InpNoLossClose` true):** hedge khula ho to main ka TP hata dete hain; lock me cycle sirf "kul (band + khuli) ≥ +$1" niyam se band. Hedge band ho aur main akela ho to cycle wala TP wapas. Panel MAIN TP: "LOCK - kul +$1 par band".
- **Keemat (Ankush ko bataya):** loss book nahi hota par khuli trades me baitha rehta hai — equity ~$3.3 neeche, cycle ghante / din atak sakta hai (naya cycle nahi), swap, ek-tarfa trend me lock khisak sakta hai. Max DD $20 aakhri safety (ye loss book karega) — rakhne ki salah.

### SUPERTREND HEDGE v1.17 — hedge kabhi loss me nahi katega (28 Oct 2026)

- **Ankush ki History (28 Oct, demo, balance ~98 → 81.30) ka hisaab:** TP wali cycle 6 × +$1 = +6 · 11:xx cycle (purana 0.02 hedge) −6.11 · **13:xx cycle −13.52** (main Buy 4053.07 −2.88 haath se band; ~21 hedge me **hard SL 9 baar × −1.24 = −11.16**, +0.20 wale sirf +1.09) · 15:xx −3.40 (3 hedge, main khula).
- **Wajah:** price hedge level (4050.07) ke aas-paas 4049–4051 ghoom raha tha → hedge → 1.24 ulta → hard SL → wapas neeche → naya hedge → phir hard SL. 0.01 hedge (main jitna) me hard SL ki zarurat hi nahi — hedge jitna gawaye main utna kamaye, DD nahi badhta. Hard SL 0.02 hedge ke zamane ka niyam tha.
- **Fix:** `InpHedgeNoLossCut` true (default) → hard SL aur M1 cut band, purana loss-side SL bhi hata dete hain. Hedge sirf +$0.20 par band (pehle $0.20 ke aage jaaye tab). DD ~−$3.3 par jama.
- **Sach:** jis cycle me hedge laga, wo lagbhag −$3.3 me hi khatm hogi (main TP par hedge loss me band hota hai). Profit = bina hedge wali cycle (≥75–80% chahiye).

### SUPERTREND HEDGE v1.16 — churn fix + frozen fix (28 Oct 2026)

- **Ankush (v1.15 live):** equity $95 → $88. Experts log: hedge +$0.20 par band → usi pal "spike" se naya hedge (price abhi bhi emergency level ke paar) → har kuch second chakkar, +0.20 − spread ≈ 0 ya minus. Saath me close "10029 frozen" (server SL usi price par, broker freeze) aur emergency stop "invalid price". 19:16:00 par v1.14 ki line bhi → shayad do chart par do version — ek hatana.
- **Fix:** profit wale hedge ke baad naya hedge tabhi jab price us band price se `InpHedgeEmergency` (0.30) aur aage jaaye, ya band hone ke BAAD ki M1 candle uske paar band ho. Loss wale cut ke baad pehle jaisa (level se). Server par +$0.20 SL ho to EA khud close nahi bhejta.
- $95 → $88 me main Buy ka floating loss bhi shaamil (price 4053 se neeche) — wo lock me hai, book nahi hua.

### SUPERTREND HEDGE v1.15 — HYBRID hedge + main akela rehne ka fix (28 Oct 2026)

- **Ankush ke screenshot:** Buy 0.01 @ 4053.07 → −4.47, phir −6.20, koi hedge nahi (level 4050.07). M1 CLOSE me hedge der se; spike me DD badhne ka darr.
- **HYBRID (`InpHedgeMode` 3, default):** M1 candle level ke paar band → market hedge, **aur** level se `InpHedgeEmergency` 0.30 aage server par Stop order → spike me turant hedge (VPS band ho tab bhi). M1 hedge se pehle Stop hataya jaata hai; hat-na fail = bhar chuka → doosra nahi (duplicate se bachav). **Ankush: DD $3-3.5 se upar nahi → emergency 0.70 → 0.30**, hedge lagne tak main loss ~$3.3 (+ spread / slippage).
- **Log fix (Ankush ka Experts screenshot, v1.14):** "cancel #... [invalid request]" baar-baar — EA hedge khule hone par har tick saare orders hata raha tha, market order (hedge khulna / SL se band) bhi. Nuksan nahi tha. Ab sirf Stop / Limit pending hate hain. Log me hedge ka asli lot (pehle "0.02" likha aata tha).
- **Bug fix (−6.20 ki wajah):** hedge +$0.20 par band hota hai jab price abhi level ke paar hai; purana "arm" niyam naye hedge se pehle price ko level ke peeche bhejta tha → price seedha aage gaya to main akela. Ab M1 CLOSE / HYBRID me ye intezaar nahi (TOUCH / BUFFER me pehle jaisa).

### SUPERTREND HEDGE v1.14 — hedge 0.01, partial band (28 Oct 2026)

- **Ankush:** partial ka niyam band, hedge bhi 0.01 se. (Unka "hedge ko main bana do" idea nahi liya — numbers se: hedge −$8 tak, phir 0.02 → 0.04 → 0.08 = martingale.)
- **Badlav:** `InpHedgeMult` 2.0 → 1.0 (hedge 0.01 = main jitna → $1 lock / partial apne aap band) · `InpMaxPartials` -1 (band) · **FIX:** whipsaw ab sirf LOSS me kate hedge (+$0.20 / 0-0 wale nahi gine). Panel par "LOSS HEDGE x / 6".
- Hedge: +$0.20 ke upar → SL entry + $0.20; nahi pahuncha → M1 cut / hard SL 1.00.
- **Ankush (DD na badhe, cycle der se band ho to chalega, ek-tarfa market me haath se $2-3 loss book karenge):** LOSS HEDGE limit band (`InpMaxWhipsaw` -1) aur 60 sec cooldown band (`InpHedgeCooldown` 0). M1 CLOSE me ek candle par ek hedge waise bhi. Max DD $20 waisa hi.
- **⚠️ Naya khatra:** 0.01 / 0.01 = poora lock. Price main ke khilaf aage badhta rahe to loss ~−$3 par jam jaata hai par basket +$1 kabhi nahi (pehle 0.02 se aata tha). Cycle tab tak atki jab tak price hedge entry − 0.20 tak wapas na aaye; swap katega, naya cycle nahi.

### SUPERTREND HEDGE v1.13 — saari setting default (28 Oct 2026)

- **Ankush:** saari setting default me hi ho, kuch badalna na pade.
- Ankush ke aakhri screenshot ki setting: din target $5, **Max DD $20** → Max DD default 10 → 20. Baaki saare default (0.01 lot, $1 TP, $3 gap, 2x hedge, M1 CLOSE, cooldown 60s, hedge min +$0.20, M1 cut, hard SL 1.00, 4 partial, 6 whipsaw, news USD ±30) pehle se live jaise. Niyam v1.12 jaise.

### SUPERTREND HEDGE v1.12 — hedge 0-0 nahi, +$0.20 profit par band (28 Oct 2026)

- **Ankush:** abhi bhi loss. Baaki sab waisa hi rakho, sirf hedge band hone ka niyam: 0-0 par nahi, **kam se kam +$0.20 profit** lekar. 0.02 hedge aur partial ke baad bacha 0.01 — dono par.
- **Kaise:** hedge ka profit $0.20 ke upar gaya → server SL = entry + $0.20 (0.02 par 0.10 price, 0.01 par 0.20 price), EA bhi wahi check karta hai. Aage chale to chalne do, wapas $0.20 par aaye to band. Input `InpHedgeMinProfit` 0.20 (0 = purana 0-0).
- Jo hedge $0.20 tak nahi pahuncha → M1 cut / hard SL (v1.11 jaisa). $1 lock + 0.01 partial waise hi.
- H1 Supertrend filter / trend palte to cycle band — sujhaye, Ankush ne abhi nahi liye.

### SUPERTREND HEDGE v1.12 — bacha 0.01 hedge +$0.20 par band (28 Oct 2026)

- **Ankush:** abhi bhi loss. Baaki sab waisa hi rakho, sirf ek badlav: 0.02 hedge → $1 par lock → wapas aaye to $1 lekar 0.01 band → **bacha 0.01 ab 0-0 par nahi, +$0.20 profit bacha ho tab band**.
- **Kaise:** partial ke baad bacha hedge (volume = main jitna) ka server SL = entry + $0.20 (0.01 par 0.20 price), EA bhi wahi check karta hai. Input `InpRemainLock` 0.20 (0 = purana 0-0).
- Pehle wala 0.02 hedge (partial se pehle) ka 0-0 aur M1 cut v1.11 jaisa.
- H1 Supertrend filter / trend palte to cycle band — sujhaye, Ankush ne abhi nahi liye.

### SUPERTREND HEDGE v1.11 — hedge seconds me nahi kate (28 Oct 2026)

- **Ankush ka observation:** hedge lagta hai aur 1-3 second me kat jaata hai, baar-baar. Wajah: niyam tha "entry se 1 tick ulta = turant cut".
- **Fix:** jo hedge abhi 0 ke upar nahi gaya, wo tabhi katega jab hedge khulne ke baad band hui **M1 candle hedge level ke andar** band ho (`InpHedgeExitM1` true). Beech ki upar-neeche me hedge chalta rahega. Bada jhatka → server **HARD SL** entry + spread se 1.00 (`InpBackupSL`, pehle 0.50). Profit me aane ke baad asli 0-0 BE (server SL = entry) pehle jaisa.
- **Trade-off:** cut ab kam honge, par ek cut ka loss spread (~0.55) se zyada ho sakta hai — max ~$2.5 (1.00 + spread × 0.02). Tester / demo me milaana.

### SUPERTREND HEDGE v1.10 — hedge entry mode, nakli hedge kam (28 Oct 2026)

- **Ankush:** BE par loss hi asli problem hai, ye solve ho jaaye to EA taiyaar.
- **Sach:** buy Ask par khulta, Bid par band → jo hedge kabhi spread se upar nahi gaya, uska 0-0 par band hona mumkin nahi (broker ka spread). Hedge na kaatna (net 0.01 ulta, loss badhta) ya 0.01 lock (main TP kabhi nahi) — dono khatarnak. Isliye hal = **nakli hedge kam karo** (level chhoo kar laut-ne wale).
- **`InpHedgeMode`:** 0 TOUCH (pehle jaisa) · **1 M1 CLOSE (default)** — 1 min candle level ke paar band ho + price abhi bhi paar → market hedge, ek candle par ek hi · 2 BUFFER — level se `InpHedgeBuffer` 0.30 aage Stop.
- Text-to-Quant / Replit is hedge + partial + BE logic ko sahi test nahi kar sakte; whipsaw seconds me hote hain → **MT5 Strategy Tester (real ticks)** me teeno mode 2 hafte par chala kar milaana. Raw/Zero spread account se har cut ka loss aur kam.

### SUPERTREND HEDGE v1.09 — buttons status patti me (28 Oct 2026)

- **Ankush:** RESUME button dikh hi nahi raha tha — panel ke sabse neeche tha, chart chhota (neeche Toolbox khula) to kat jaata.
- **Fix:** PAUSE / RESUME aur CLOSE ALL ab upar STATUS patti me daayein. Trading niyam v1.08 jaise.

### SUPERTREND HEDGE v1.08 — RESUME se Max DD stop hatao, panel fit (28 Oct 2026)

- **Ankush ka screenshot (v1.07):** status "AAJ BAND (Max DD)", jabki Max DD input $50 aur din ka P&L +0.11. Wajah: aaj pehle purane version (Max DD $10) me ek cycle −$10 tak gaya (SELL 0.01 −4.77 + hedge loss) → aaj ka stop GlobalVariable me yaad. Input badalne se nahi hat-ta.
- **Fix:** din band ho to panel ka button **RESUME** dikhata hai; dabane par aaj ka Max DD stop hat jaata hai.
- **Panel:** chhote chart par daayein kat raha tha → chart ki chaudai me fit hone ke liye scale + font apne aap chhota (min font 7).
- Ankush ne apni setting badli: din target $10, Max DD $50.

### SUPERTREND HEDGE v1.07 — hedge 1 min cooldown (28 Oct 2026)

- **Ankush ka screenshot:** saare hedge (Buy 0.02) loss me kate (−0.48 se −1.14). Price level chhoo kar wapas aata → hedge kabhi 0 ke upar nahi gaya → spread / slippage jitna loss. 06:20:43 / 06:20:46 par 3 sec me do hedge (shayad do chart par EA — ek se hatana).
- **Ankush ka faisla:** hedge khulne ke baad kam se kam **1 minute cooldown** — usse pehle doosra hedge nahi (pending bhi hata diya jaata hai). Input `InpHedgeCooldown` 60 sec. Panel status par "HEDGE COOLDOWN xx sec".
- Baaki sujhav (M1 close confirmation, whipsaw 6 → 3) abhi nahi liye.

### SUPERTREND HEDGE v1.06 — manual close bhi target me (28 Oct 2026)

- **Ankush:** EA ki trade manual band karun to bhi profit / target me gini jaaye.
- **Wajah:** manual close wali deal ka Magic 0 hota hai → pehle din ka P&L, cycle P&L, recent closes me nahi aati thi.
- **Fix:** EA ki position (IN deal is Magic se, 7 din peeche tak) ki har band deal gini jaati hai — EA ne band ki ho ya haath se. EA ke bina khuli manual trade nahi gini jaati. Trading niyam v1.05 jaise.

### SUPERTREND HEDGE v1.05 — PERSONAL FX jaisa dashboard (28 Oct 2026)

- **Live:** v1.04 Exness demo (XAUUSDm M5) par compile ho kar chal raha hai (Ankush ka photo: aaj +0.58, balance 100.92).
- **Ankush:** dashboard PERSONAL FX jaisa chahiye → amber terminal panel (Consolas, DPI-aware, chart ki chaudai jitna): status bar + [1] CYCLE (Supertrend, main, TP, hedge level, hedge, partial x/4, whipsaw x/6, start balance, cycle P&L) · [2] ACCOUNT · [3] RISK CONTROL (din target, Max DD, news, algo) · [4] SETTINGS · [5] RECENT CLOSES (IST).
- **Buttons:** PAUSE / RESUME (naya cycle rokta, chalu trade nahi chhedta; restart ke baad bhi yaad) · CLOSE ALL.
- Trading niyam v1.04 jaise. Compile check VPS par.

### SUPERTREND HEDGE v1.04 — asli 0-0 BE + duplicate hedge fix (28 Oct 2026)

- **Ankush ka live screenshot (Exness trial XAUUSDm):** 03:45:07 par **do** Buy 0.02 hedge ek saath (4046.326, −0.55 + −0.55), phir 4046.565 par −0.88. Hedge "BE" par minus me kat rahe the.
- **Wajah 1 (bug):** price level par aaya → server ne Buy Stop bhara aur usi pal EA ne market se bhi khola. **Fix:** pending laga ho to market nahi; 5 sec me na bhare to hi pending hata kar market.
- **Wajah 2 (spread):** buy Ask par khulta, Bid par band → khulte hi −spread (0.275 × 0.02 = −0.55). Entry par turant 0-0 mumkin nahi.
- **Faisla (Ankush):** hedge spread cover karke 0 ke upar gaya → **server par SL = entry** (`InpBEPlus` 0) → price wapas aaye to bilkul 0-0. Jo hedge kabhi 0 tak nahi pahuncha, wo pehle jaisa spread jitne loss par katega (iska koi hal nahi; Raw/Zero spread account se kam hoga).
- EA sirf **ek chart** par lagana (do chart same Magic = duplicate).

### SUPERTREND HEDGE v1.03 — naya cycle sirf nayi M5 candle par (28 Oct 2026)

- **Bug (Ankush ne live dekha):** cycle band hote hi turant doosra trade khul gaya.
- **Fix:** cycle band hone ke baad (aakhri band deal ka time, history se — restart safe) **agli nayi M5 candle** shuru hone par hi Supertrend check → naya trade. EA lagane / restart par bhi agli nayi candle ka intezaar. Baaki sab v1.02 jaisa.

### SUPERTREND HEDGE v1.02 — 4 partial + 0-0 exit, whipsaw 6, Max DD $10 (28 Oct 2026)

- **Hisaab (spread 0.25):** partial wala hedge round ≈ +$0.75 (0.01 par +$1, bacha 0.01 BE par −spread) · whipsaw round ≈ −$0.50. Main 0.01 ka hedge level par loss $3 → **4 partial ≈ $3 = lagbhag 0-0** (3 partial = $2.25, kam).
- **Ankush ka faisla:**
  - Limit ab **partial ki ginti** se (`InpMaxPartials` 4), entry se nahi. 4 partial → naya hedge nahi.
  - **0-0 exit:** 4 partial ke baad cycle ka kul ≥ 0 → sab band, naya cycle.
  - **Whipsaw** (bina partial BE) alag gine, `InpMaxWhipsaw` 6 → naya hedge nahi (~$3 spread kharcha par ruk).
  - **Max DD $10** default (cycle −$10 → sab band, aaj band).
- v1.01 ka `InpMaxReentry` hata diya. Ginti deal history se (restart safe).
- **Dhyaan:** ek Max DD = 2 din ka target ($5). Limit ke baad main akela → Max DD hi bachav.

### SUPERTREND HEDGE v1.01 — cycle TP, re-entry 3, news filter (28 Oct 2026)

- **Ankush ka faisla (risk review ke baad):**
  - **Main TP cycle ke hisaab se:** TP = jahan cycle ka kul (band partial / BE + main) +$1 bane. BE ke spread loss se cycle ab minus me band nahi hoga.
  - **Re-entry max 3:** pehla hedge + 3 baar dobara (kul 4 hedge ek cycle me). Uske baad naya hedge nahi, main TP ka intezaar. Input `InpMaxReentry` (-1 = no limit).
  - **News filter:** USD HIGH impact se 30 min pehle / 30 min baad naya cycle nahi (MT5 calendar). Chalu cycle chalta rahega. Panel par news ka time **IST** me (Ankush). Strategy Tester me calendar nahi → tester me filter apne aap off.
- **⚠️ Dhyaan:** 3 re-entry ke baad main trade bina hedge ke hai → loss ki seema nahi. `InpMaxDD` set karna zaroori (default abhi bhi 0 = off).
- Ankush: din me ~1 ghanta chalana hai ($5 target), isliye news filter shayad hi lage, phir bhi ON rakha.
- **Baaki:** v1.00 jaisa (compile check VPS par, tester, demo).

### SUPERTREND HEDGE v1.00 — naya EA (28 Oct 2026)

- **Ankush ki strategy (sab tay):** MT5, hedging account, XAUUSD.
  - **Entry:** M5 Supertrend (ATR 10 RMA, x3, band candle) jis taraf, us taraf MAIN 0.01, TP $1 (server par). Naya cycle turant mojooda trend ki taraf.
  - **Hedge:** price $3 ulta (Buy 4000 → 3997) → ulti side **0.02** (Sell Stop / Buy Stop pending, level par market fallback).
  - **Lock:** hedge $1 per 0.01 (0.02 par $2, 3996) → lock. Price aur gaya + basket floating ≥ $1 → sab band. Price wapas 3996 → **0.01 partial close** (+$1); bacha 0.01 sirf hedge.
  - **BE:** hedge (0.02 ya bacha 0.01) entry se ulta gaya → turant band (sirf spread ka loss). Price dobara level ke paar → fir 0.02, wahi niyam, jitni baar bhi.
  - **Cycle +$1:** cycle shuru par balance note; cycle ka kul (band partial / BE + khuli trades) ≥ $1 → sab band, naya cycle (100 → 101).
  - **Cycle khatam:** main TP → hedge bhi band → fir Supertrend → naya cycle.
  - **Din:** $5 target (server 00:00 se, sirf band deals) → naya cycle nahi, chalu cycle pura hoga.
- **Safety:** hedge par backup SL server par (BE se 0.50 aage, EA band ho tab bhi) · Max DD input (default OFF; lage to sab band + aaj band) · Re-entry gap input (default 0 = usi level par).
- **Dhyaan:** entry aur BE ek hi level par → har chakkar spread jitna loss (~$0.4–0.6, 0.02 lot). Price level ke aas-paas ghoome to jud-ta hai; tab Re-entry gap 0.3 jaisa try karo. Gap / slippage me DD $3 se zyada ho sakta hai. Lock lamba chale to dono trade par swap.
- **Magic:** 26102801. Restart safe (main ticket + lock GlobalVariable me).
- **Baaki:** VPS par compile check (yahan compile nahi hota) · Strategy Tester real ticks · demo 1–2 hafta.
