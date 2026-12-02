# Investor Account Watcher (+ MT4 scripts)

| | |
|---|---|
| Latest version | **v1.11** |
| Symbol | Koi bhi |
| Status | 🟢 VPS par (dusre EA ke account record karta hai) |
| Code files | 14 (folder `code/`) |

## Strategy (short me)
Investor login wale account ki har trade / tick record karke GitHub (INVESTOR-ID repo) par bhejta hai — EA clone karne ke liye data. Trade nahi karta.

## Zaroori baatein
- App repo: ankushchhajed7-cmd/INVESTOR-ID

## Sab versions

| File | Date | Kahan se mila |
|---|---|---|
| `Investor Account Watcher v1.11.mq5` | 2026-11-25 | INVESTOR-ID · main |
| `Investor Account Watcher v1.10.mq5` | 2026-11-18 | Samusignal · main |
| `Investor Account Watcher v1.09.mq5` | 2026-11-18 | Samusignal · main |
| `Investor Account Watcher v1.08.mq5` | 2026-11-18 | Samusignal · main |
| `Investor Account Watcher v1.07.mq5` | 2026-11-18 | Samusignal · main |
| `Investor Account Watcher v1.06.mq5` | 2026-10-30 | Samusignal · main |
| `Investor Account Watcher v1.05.mq5` | 2026-10-21 | Samusignal · main |
| `Investor Account Watcher v1.04.mq5` | 2026-10-17 | INVESTOR-ID · main |
| `Investor Account Watcher v1.03.mq5` | 2026-10-17 | INVESTOR-ID · main |
| `Investor Account Watcher v1.02.mq5` | 2026-10-17 | INVESTOR-ID · main |
| `Investor Account Watcher v1.01.mq5` | 2026-10-17 | INVESTOR-ID · main |
| `Investor Account Watcher v1.00.mq5` | 2026-10-17 | Samusignal · main |
| `IW_Recorder.mq4` | 2026-11-18 | INVESTOR-ID · main |
| `IW_Export.mq4` | 2026-11-18 | INVESTOR-ID · main |

## Code header — `Investor Account Watcher v1.11.mq5`

```
//+------------------------------------------------------------------+
//|                                  Investor Account Watcher v1.11   |
//|                                        Ankush New Vision          |
//|                                                                   |
//|  READ-ONLY account watcher. Attach it to ONE chart in an MT5      |
//|  terminal that is logged in with an INVESTOR (read-only) login.   |
//|  It reads the account's open positions + closed history and       |
//|  pushes them as JSON files into your GitHub repo, so your mobile  |
//|  PWA dashboard can show them live. It NEVER trades.               |
//|                                                                   |
//|  CHANGELOG                                                        |
//|   v1.11 - TICK RECORD: chart symbol (ya TickSymbols) ke har ghante |
//|           ke saare tick (bid/ask, ms) MT5 ki apni tick history se  |
//|           (CopyTicksRange) -> data/<acc>/ticks/<SYM>_<YYYYMMDD>_  |
//|           <HH>.csv. Ghanta poora hone ke baad 1 file; start par     |
//|           pichhle TickBackfillHours ghante bhi. Ek timer me ek hi   |
//|           file (VPS par bojh nahi). Kahan tak gaya: MQL5\Files\   |
//|           IW_ticks_<acc>.txt (restart par dobara nahi bhejta).     |
//|           Fast scalper EA (5 sec trade) ki entry samajhne ke liye. |
//|   v1.10 - TOKEN PAKKA (copy-paste ke baad 401 na aaye):           |
//|           (1) Purana bug: paste me koi galat akshar aata to EA    |
//|           use chup-chaap '_' bana deta tha -> 93-length "sahi     |
//|           dikhta" par galat token -> hamesha 401. Ab galat akshar |
//|           '_' se BADLE nahi jaate; ginti hoti hai aur saaf likha  |
//|           jaata hai "paste bigda - dobara paste karo".            |
//|           (2) EA ab farq batata hai: paste bigda (re-paste se     |
//|           theek) BANAM token hi dead/expire (naya token chahiye)  |
//|           - taaki aap sahi jagah time lagao.                      |
//|           (3) SELF-HEAL: jis VPS par ek bhi terminal ka token     |
//|           sahi hai, uska token Common\Files me share hota hai;    |
//|           baaki 401 wale terminal 60 sec me khud utha kar theek   |
//|           ho jaate hain (bina kuch paste kiye). Quote/`<>`/non-   |
//|           breaking space bhi hatate hain. Trading nahi chhuta.    |
//|   v1.09 - Token SAFAI: GitHub token me sirf A-Z a-z 0-9 _ hote    |
//|           hain. Remote / phone paste '_' ko kisi aur nishan me    |
//|           badal deta tha (length 93 sahi, par "github_pat_" nahi  |
//|           milta = 401). Ab baahar ka har nishan '_' ban jaata hai,|
//|           shuruaat chhote akshar me, aur log me pehle 11 akshar   |
//|           (sirf "github_pat_" - raaz nahi) + kitne badle.         |
//|   v1.08 - Token ki shuruaat khud theek: phone / remote keyboard    |
//|           pehla akshar bada kar deta hai ("Github_pat_") ya aage   |
//|           kuch chipak jaata hai - ab "github_pat_" / "ghp_" se     |
//|           pehle ka sab hata kar prefix chhote akshar me.           |
//|   v1.07 - TOKEN FIX (401 "Bad credentials" jo Inputs badalne se   |
//|           nahi jaata tha): ab Inputs wala token PEHLE (pehle file |
//|           wala jeet jaata tha). Input bhara ho to wahi token      |
//|           MQL5\Files\investor_token.txt me bhi likh deta hai.     |
//|           Start par GitHub se token ki jaanch (OK / 401 / 404)    |
//|           Experts + chart par saaf likha. 401 aaye to doosra      |
//|           token (file/input) aazmata hai, aur har 60 sec file     |
//|           dobara padhta hai - file me naya token save karte hi    |
//|           bina restart chal padta hai. 401 ka log 5 min me ek     |
//|           line (pehle har push par 5 line). Trading nahi chhuta. |
//|   v1.06 - EA JOURNAL forward: apne EA (jaise AMC GOLD MASTER     |
//|           v1.01) jo journal CSV MQL5\Files me likhte hain (har   |
//|           candle ka faisla, lock, band trade), wo GitHub par     |
//|           data/<acc>/<file> ban ke jaata hai (file badle to,     |
//|           max har JournalPushMin minute). Input JournalFiles me  |
//|           naam, {acc} = account number. Trading nahi chhuta.     |
//|           FIX: GhPut 'http=409' (kai Watcher ek hi repo me ek saath |
//|           likhte hain, branch aage badh jaati hai) - ab 409 par     |
//|           taaza sha lekar 3 baar tak dobara koshish.               |
//|   v1.05 - SAMU REPORT ke liye: har band trade ke saath magic,     |
//|           comment, SL, TP aur WORST P/L (trade me sabse bura =   |
//|           DD). Account equity har 15 min (+ beech ka sabse neecha |
//|           equity) MQL5\Files\IW_equity_<acc>.jsonl me. Naya      |
//|           data/<acc>/report.json: closes + equity + account info  |
//|           (band hone par ya har 15 min push). Trading EA nahi    |
//|           chhuta - sirf padhta hai.                              |
//|   v1.04 - BTC Trailing Manager v1.01 ke SHADOW test ke nateeje   |
//|           (MQL5\Files\IW_shadow_<acc>.jsonl) trail.json me      |
//|           "shadow" banke app tak jaate hain.                      |
//|   v1.03 - TRAILING TRACKER: har 1 sec scan, SL/TP khiske to event |
//|           (move, lock, gap, step), har position ka peak, aur band |
//|           hone par peak vs close (give-back) + deal reason.       |
//|           VPS par JSONL files, GitHub par data/<acc>/trail.json.  |
//|   v1.02 - Pending orders (buy/sell stop/limit) live.json me, aur  |
//|           order history (placed/cancel/fill) history.json me.     |
//|           Positions/deals/orders ke saath magic + comment bhi.    |
//|   v1.01 - FIX 401 "Bad credentials": token ab trim hota hai       |
// … (aage file me)
```

## Build log (purani STATE.md files se)

### Investor Account Watcher v1.11 — TICK RECORD (25 Nov 2026, main → VPS Helper)
- Wajah: Vantage demo 26209579 par "AurumX" (magic 2026) — 749 trade / 10.7 ghante, median 5 sec, 0.01 lot, +$129. Iski entry samajhne ke liye M1 kaafi nahi, tick chahiye.
- Naye inputs: `TickRecord` (true), `TickSymbols` (khaali = chart symbol), `TickBackfillHours` (24).
- Har poore ghante ke tick (COPY_TICKS_INFO: ms, bid, ask) MT5 ki tick history se → `INVESTOR-ID/data/<acc>/ticks/<SYM>_<YYYYMMDD>_<HH>.csv` (server time; header me GMT offset). Ek timer me ek file, fail ho to agli baar wahi ghanta; state `MQL5\Files\IW_ticks_<acc>.txt`.
- Bada upload (>300 KB) ke liye WebRequest timeout 60 s. Yahan compile nahi ho saka (MetaEditor nahi) — VPS Helper ka compile result dekhna.
- Lagana: Vantage chart par v1.10 hata ke v1.11 (sirf usi terminal par; baaki terminal v1.10 hi rahen to tick nahi jaayenge).

### Investor Account Watcher v1.09 — token safai (18 Nov 2026, main → VPS Helper)
- v1.08 log: length 93 par bhi "type=ANJAAN" (github_pat_ nahi mila) → paste me '_' ya koi akshar badal raha tha.
- Wajah ki kahani: user INVESTOR-ID app se logout → login; tab token naya / regenerate hua → 1546 ka purana token band (≈18:00 IST se 401). 464208541 Watcher doosre token se chalta raha.
- v1.09: token me sirf A-Z a-z 0-9 _ rakhta hai (baaki nishan → '_', chhupe nishan hatao), Experts me pehle 11 akshar print ("github_pat_" — raaz nahi). Compile 0 errors, 0 warnings.

### Investor Account Watcher v1.08 — token ki shuruaat khud theek (18 Nov 2026, main → VPS Helper)
- v1.07 log: naya token length 93 par "type=ANJAAN shuruaat" → keyboard ne "Github_pat_" (bada G) kar diya tha.
- v1.08: FixToken() — "github_pat_" / "ghp_" se pehle ka sab hatata hai aur prefix chhote akshar me. Compile 0 errors, 0 warnings.
- Token kabhi .mq5 me default nahi daalna: Samusignal / INVESTOR-ID public hain, GitHub public repo me mila PAT turant cancel kar deta hai.

### Investor Account Watcher v1.07 — token fix (18 Nov 2026, main → VPS Helper)
- Dikkat: 434151546 par GhPut 401 "Bad credentials". Wajah: v1.06 pehle MQL5\Files\investor_token.txt (purana kharab token) padhta tha, Inputs ka naya token andekha; Inputs me file ka naam badalne par wapas aa jaata tha.
- v1.07: Inputs ka token PEHLE; bhara ho to file me bhi save. Start par GitHub token jaanch (OK / 401 / 403 / 404 / WebRequest band) Experts + chart Comment me. 401 par doosra token aazmata hai; har 60 sec file dobara padhta hai (file me naya token save = bina restart chalu). 401 log 5 min me 1 line.
- Compile: 0 errors, 0 warnings (INVESTOR-ID compile-mq5).
- Test: v1.06 chart se hatao → v1.07 lagao → Inputs me token → Experts: "token source=input, length 93" + "jaanch = OK" → 15 min me INVESTOR-ID data/434151546/report.json ka updatedAt naya.

### BTC Trailing Manager v1.01 (SHADOW test) + Investor Account Watcher v1.04 (17 Oct 2026)

- Doosra VPS band, is VPS par naye demo terminal ki jagah nahi → real 3099 par hi **zero-risk SHADOW test**.
- Manager v1.01 Mode=SHADOW (default): real SL nahi chhuta (Buster `UseTrailingStop = true` hi rahe). Har naye Buster trade (Magic 111111) ki 4 virtual copies: A 10000/8000, B 15000/12000, C 20000/15000, D 30000/20000 pts (start/doori), step 1000; virtual SL Buster ke initial SL se shuru; real band hone ke baad bhi virtual tab tak chalta hai jab tak virtual SL/TP na lage. Buster ka REAL result bhi. File: `MQL5\Files\IW_shadow_<acc>.jsonl`. Panel me har setting ka kul $.
- Mode=LIVE: shadow ke saath real SL bhi LIVE settings se (tab Buster me UseTrailingStop=false).
- Watcher v1.04 shadow lines trail.json me bhejta hai; app Trailing tab me "Shadow test — kaunsi setting best".
- Agla kadam: 10+ complete trades ke baad best setting ko LIVE settings me daal kar Mode=LIVE.

### BTC Trailing Manager v1.00 + Investor Account Watcher v1.03 (17 Oct 2026)

- **Problem (Ankush):** Buster BTC ("BTC Ea Tp Sl 1.23", sirf .ex5) me trailing ka sirf on/off hai; loss fix ~$1.50 (SL 15000 pts, 0.01 lot) par profit bahut chhota aata hai.
- **Hal:** `BTC Trailing Manager v1.00` — alag chart par chalta hai, Buster ke trades (Magic, default 111111) ka SL aapki settings se khiskata hai: TrailStart 15000 / TrailDistance 12000 / TrailStep 1000 points, optional Break-even. Naya trade nahi kholta, TP nahi chhedta, SL kabhi peeche nahi. **Buster me UseTrailingStop = false rakhna zaroori.**
- Defaults sirf shuruaat hain — Investor Watch app ke Trailing tab (watcher v1.03) ke data se tune karenge.
- **Investor Account Watcher** (repo INVESTOR-ID): v1.00 positions+history → v1.01 401 fix (token file) → v1.02 pending orders + order history → v1.03 trailing tracker (1 sec scan, SL move events, peak vs close give-back, exit reason; `data/<acc>/trail.json`).
- Apna clone `BTC EA v1.17` me trailing settings pehle se hain (InpTPMin $, InpTrailDist $, InpTrailing default OFF).
