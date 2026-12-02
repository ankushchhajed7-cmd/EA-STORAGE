# SamuSignal CopyTrade (Reader / Executor / Bridge)

| | |
|---|---|
| Latest version | **v1.07** |
| Symbol | XAUUSD filter |
| Status | 🟢 v1.07 / v1.03 (2 Dec 2026, COPY MANAGER ke saath) |
| Code files | 15 (folder `code/`) |

## Strategy (short me)
Dusre account (investor ID) se trades padh kar apne account par copy; source EA ka order/exit behaviour record.

## Zaroori baatein
- Purana version: CopyMaster + CopySlave (4-SIRF-CHAT-ME me).

## Sab versions

| File | Date | Kahan se mila |
|---|---|---|
| `SamuSignal CopyTrade Executor v1.07.mq5` | 2026-12-02 | Samusignal · main |
| `SamuSignal CopyTrade Executor v1.06.mq5` | 2026-09-30 | Samusignal · main |
| `SamuSignal CopyTrade Executor v1.05.mq5` | 2026-09-30 | Samusignal · sirf branch / purani history |
| `SamuSignal CopyTrade Executor v1.04.mq5` | 2026-09-29 | Samusignal · sirf branch / purani history |
| `SamuSignal CopyTrade Reader v1.03.mq5` | 2026-12-02 | Samusignal · main |
| `SamuSignal CopyTrade Executor v1.03.mq5` | 2026-09-28 | Samusignal · sirf branch / purani history |
| `SamuSignal CopyTrade Reader v1.02.mq5` | 2026-09-28 | Samusignal · main |
| `SamuSignal CopyTrade Executor v1.02.mq5` | 2026-09-28 | Samusignal · sirf branch / purani history |
| `SamuSignal CopyTrade Bridge v1.02.mq5` | 2026-09-30 | Samusignal · main |
| `SamuSignal CopyTrade Reader v1.01.mq5` | 2026-09-28 | Samusignal · sirf branch / purani history |
| `SamuSignal CopyTrade Executor v1.01.mq5` | 2026-09-28 | Samusignal · sirf branch / purani history |
| `SamuSignal CopyTrade Bridge v1.01.mq5` | 2026-09-28 | Samusignal · sirf branch / purani history |
| `SamuSignal CopyTrade Reader v1.00.mq5` | 2026-09-27 | Samusignal · sirf branch / purani history |
| `SamuSignal CopyTrade Executor v1.00.mq5` | 2026-09-27 | Samusignal · sirf branch / purani history |
| `SamuSignal CopyTrade Bridge v1.00.mq5` | 2026-09-27 | Samusignal · sirf branch / purani history |

## Code header — `SamuSignal CopyTrade Executor v1.07.mq5`

```
//+------------------------------------------------------------------+
//|  SamuSignal CopyTrade Executor v1.07                              |
//|  Ankush New Vision                                                |
//+------------------------------------------------------------------+
//  KAAM:
//   Ye EA APNE account (master password) wale MT5 terminal me lagta hai.
//   Reader EA jo file likhta hai (<Common>\Files\SamuCopy\master.txt)
//   usko padh kar wahi trades is account pe kholta / SL-TP badalta /
//   band karta hai. Internet ka koi kaam isme nahi — sab local file se,
//   isliye copy turant hoti hai.
//
//   Settings SamuSignal app ke COPY tab se aati hain (Bridge EA unhe
//   Firebase se <Common>\Files\SamuCopy\config.json me rakhta hai).
//   Status bhi yahi EA status.json me likhta hai, Bridge usko app tak
//   bhejta hai.
//
//  SURAKSHA NIYAM:
//   * Source ka data 6 sec se purana ho / source disconnected ho
//     -> kuch nahi karta (na khole, na band kare).
//   * Source account ka login badal jaye -> purane copied trades ko
//     khud band nahi karta, sirf warning deta hai.
//   * Apne account pe copied trade SL/TP/manual se band ho jaye ->
//     wo source trade dobara copy NAHI hota.
//   * Copy OFF -> naye trade nahi khulte, par pehle se copied trades
//     ka SL/TP aur close sync chalta rehta hai.
//   * Source trade band dikhne ke baad 3 alag snapshots me confirm
//     hone par hi yahan band hota hai (galti se close nahi).
//
//  CHANGELOG
//   v1.07  (02-Dec-2026)  SAMUSIGNAL AI Copy Manager ke liye: InpFolder (apna
//                         config/status folder) + InpMasterDir (master file =
//                         <MasterDir>\m_<srcLogin>\master.txt, srcLogin app se).
//                         Ek VPS pe kai master/slave saath. Login abhi 0 ho
//                         (terminal abhi connect ho raha) to login aane tak rukta.
//                         Default inputs = pehle jaisa, purane COPY tab par asar nahi.
//   v1.06  (30-Sep-2026)  FLOATING WATCH: source (equity-balance) aur mere copied
//                         trades ka floating har 0.5 sec dekha jata hai; din ka
//                         sabse bura floating + time yaad (restart-safe). Band hue
//                         copied trades (7 din) ka sabse bura / sabse accha
//                         floating M1 candles se — purane trades ka bhi. Har din
//                         ka "sab trades mila ke" sabse bura floating (lagbhag).
//                         Sab status.json ("fl", rows me smx/dmx) se app me.
//   v1.05  (30-Sep-2026)  1) Lot setting badle (ya EA start ho) to pehle se lage
//                         copied PENDING naye lot se dobara lagte hain — MT5 pending
//                         ka lot badalne nahi deta, isliye delete + same price pe
//                         naya. 2) Filter/symbol settings badle to pehle skip hue
//                         pending ki list saaf — ab allowed hon to turant lagenge.
//   v1.04  (29-Sep-2026)  FIX: "Max Positions" me ab sirf KHULE trades gine jaate
//                         hain. Pehle copied pending orders bhi gine jaate the —
//                         8 pending lage hon aur limit 3 ho to source ke naye
//                         trade "MAXPOS" skip ho jaate the.
//   v1.03  (28-Sep-2026)  SYMBOL FILTER: "Sirf ye copy" (allow) / "Ye mat copy"
//                         (block) list app se (symMode / symList). Naam ka base
//                         milta hai — XAUUSD likho to XAUUSD#, XAUUSD+, XAUUSDm,
//                         GOLD sab. Trades + pending dono pe. Filter se chhoote
//                         trade "SKIP:FILTER". Pehle se copied trades pe asar nahi.
//   v1.02  (28-Sep-2026)  PENDING ORDERS BHI COPY: source ka Buy/Sell Stop/Limit
//                         apne account pe same price/SL/TP se lagta hai. Source
//                         price/SL/TP badle -> yahan badle. Source hataye/expire
//                         -> yahan delete. Source trigger ho aur yahan na ho ->
//                         pending delete + market copy. Copy OFF / loss limit
//                         -> copied pending delete. App me "Pending bhi copy"
//                         switch (copyPend). Stop-Limit orders copy nahi hote.
//   v1.01  (28-Sep-2026)  Source ke pending orders (Reader v1.01 ki "O|" lines)
//                         padh kar status.json me "pend" list — app me dikhte
//                         hain. Pending copy NAHI hote; trigger ho kar position
//                         bante hi copy hote hain (pehle jaisa). Reader v1.00
//                         ki purani file bhi chalti hai.
//   v1.00  (27-Sep-2026)  Pehla build — open/close/partial/SL-TP sync,
//                         4 lot modes, reverse, symbol mapping + auto
//                         suffix, purane trades skip, price-deviation
//                         guard, max positions, copy-loss $ limit,
//                         CLOSEALL / RESETDD commands, restart-safe
//                         state file, status.json for app.
//+------------------------------------------------------------------+
```

## Build log (purani STATE.md files se)

### COPY MANAGER v1.00 (VPS) + Reader v1.03 + Executor v1.07 — SAMUSIGNAL AI ka naya 🔁 COPY page (2 Dec 2026)
- User: "VPS pe mere 2 account (10 / 11) hamesha lage rahenge; app ke COPY tab me koi bhi MASTER (14) aur uske neeche kai SLAVE (15, 16...) lagau to copy ho jaye, VPS pe kuch na badlu". MT5 ka niyam: jis account ka trade padhna / lagana hai wo kisi terminal me login hona chahiye -> faisla (user ne option 1 chuna): VPS pe Copy Manager har account ke liye ALAG portable MT5 khud banata hai. 10 / 11 wale MT5 ko kabhi nahi chhoota. Naya VPS (RAM kaafi).
- Faisla: naya system SAMUSIGNAL-AI repo me alag (`copy.html`); purana Samusignal COPY tab (Reader v1.02 / Executor v1.06 / Bridge, `/copytrade/*`) waise hi chalta rahe.
- `copy-manager/manager.mjs` + `rules.mjs` (Node, `C:\SamuCopy2`, Task Scheduler "SamuCopyManager" har 1 min jaanch, lock se ek hi chalta): Firebase `/copy2/acc/<login>` padhta -> har account `C:\SamuCopy2\t\<login>` (installed MT5 ki copy) `terminal64.exe /portable /config:samu_start.ini` (Login / Password / Server + [StartUp] EA + `samucopy2.set`). MASTER = Reader v1.03 (`InpFolder=SamuCopy2\m_<login>`), SLAVE = Executor v1.07 (`InpFolder=SamuCopy2\s_<login>`, `InpMasterDir=SamuCopy2`). Slave settings -> `Common\Files\SamuCopy2\s_<login>\config.json` (Bridge wala format + `srcLogin` = master). Status -> `/copy2/st/<login>`, VPS report -> `/copy2/vps` (har 15 sec).
- Password: VPS RSA-2048 chaabi (`key.pem`), public JWK `/copy2/vps/pub`; app RSA-OAEP-SHA256 se taala. App chaabi ki pehchaan (fingerprint) pin karta hai. Password wali ini 90 sec baad mitti.
- EA: manager GitHub `copytrade-ea` se mq5 le ke installed MT5 ki MetaEditor se compile -> har terminal ke `MQL5\Experts\SamuCopy2`.
- Suraksha: Firebase na mile to koi terminal band nahi. Sirf app se hatane par terminal band + folder saaf. Slave hatane se khule copied trade broker pe rehte (app pehle "सब बंद" deta).
- Reader v1.03 / Executor v1.07: sirf naye inputs (default = pehle jaisa). Executor login 0 ho (terminal abhi connect) to login aane tak rukta.
- Tests: `node --test copy-manager/test.mjs` (nakli Firebase + nakli MT5) 5 pass. MQL5 compile + asli MT5 /portable start yahan jaancha NAHI ja saka — VPS pe pehli baar dekhna.
- Install: `copy-manager/install.ps1` (main branch se download karta hai — merge ke baad).

### COPY MANAGER v1.05 — login na ho to asli wajah app me (2 Dec 2026)
- v1.04 ke baad master 434151546 LIVE (5 khule trade). Slave 414627008 (Exness-MT5Trial6) "login nahi" (3 baar). Ab EA report na ho to naye MT5 ke `logs` + `MQL5\Logs` ki aakhri lines + `logDiag` (password / server / chart / EA) -> app. Slave ka chart symbol khaali ho to master ka (Exness me EURUSD nahi, EURUSDm). Slave sandesh me MAIN password. Test 7 pass.

### COPY MANAGER v1.04 — servers.dat (2 Dec 2026)
- v1.03 ke baad master 434151546 ka MT5 (Doo ki copy) khula par "Login nahi hua 2 min se". Andaza: naye portable MT5 ko Exness-MT5Trial7 server pata nahi. Ab launch se pehle VPS ke us MT5 (AppData Terminal\<id>) ka `config\servers.dat` daalta jisme `bases\<server>` pehle se. 3 min login nahi -> terminal band + dobara (max 3), phir app me saaf sandesh. Test 6 pass.

### COPY MANAGER v1.03 — disk suraksha (2 Dec 2026)
- v1.02 ke baad EA compile ho gaye, par master ka MT5 copy karte waqt `ENOSPC` — purane VPS ki C: me sirf 143 MB khaali (49.4 GB). Ab: C: par 3 GB se kam ho to naya MT5 nahi (saaf sandesh), sirf zaroori files copy (MQL5 / logs / Bases / Tester / Sounds / Help / metaeditor / metatester / uninstall nahi), `samu.copied` nishaan — adhoori copy turant mit jaati, agli baar shuru se. Report me `disk` GB.

### COPY MANAGER v1.02 — compile fix (2 Dec 2026)
- Purane VPS pe pehli jaanch: app me "Compile ERROR SamuSignal CopyTrade Executor v1.07: ex5 nahi bani". Kaaran: EA ke naam me space — Node execFile `/compile:<path with space>` MetaEditor tak sahi nahi jaata. Ab compile `MQL5\Experts\SamuCopy2\SamuCopyReader.mq5 / SamuCopyExecutor.mq5` (bina space) -> ex5 asli naam se `C:\SamuCopy2\ea` + har terminal.
- SamuScanner config.json haath se likhi adhoori JSON (gKey bina quote) thi -> installer / manager fbAuth nahi utha paaye (HTTP 401). Ab regex se padhta. User ne haath se `C:\SamuCopy2\config.json` me fbAuth daala, chaabi 0939-C052-45C3-E1D6, app me VPS chuna, master 434151546 (Exness-MT5Trial7, Gold Killer demo) joda.
- Firebase error log ab 1 min me ek baar (pehle har 3 sec).
- Manager ne MT5 base "Doo Technology MetaTrader 5" chuna (VPS pe kai broker MT5).

### VPS Helper v1.08 + COPY MANAGER v1.01 — ek hi VPS chale + Helper se deploy (2 Dec 2026)
- User: "merge kar dena aur VPS Helper pe bhej dena"; pehle PURANE VPS pe jaanch, sahi chale to naya VPS.
- Khatra: Helper har VPS pe manager rakhe to do VPS ek hi account ka MT5 chala ke trade DO BAAR copy kar sakte the. Isliye Copy Manager v1.01: report `/copy2/vpsl/<chaabi>`, app `/copy2/pin` = chuna hua VPS ki chaabi; sirf wahi VPS terminal chalata hai, baaki chup + apne terminal band (Firebase na mile to kuch nahi badalta). Naya VPS chunne par purana khud band.
- VPS Helper v1.08: `Deploy-CopyManager` — har naye commit par `C:\SamuCopy2` me manager.mjs + rules.mjs (marker jaanch), pehli baar Node (SamuScanner se copy / download), config.json (SamuScanner ki fbUrl / fbAuth), Task "SamuCopyManager", chalu; manager chalu ho to `restart.flag`. Fail ho to agle run me dobara (`state['cm']`).
- SAMUSIGNAL AI copy page v1.1.0: chalu VPS ki list, "यही मेरा VPS" -> `/copy2/pin`.
- PowerShell (helper) yahan chala ke nahi jaancha ja saka (pwsh nahi) — VPS pe helper.log dekhna.
