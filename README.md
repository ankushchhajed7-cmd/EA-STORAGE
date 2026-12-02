# EA-STORAGE — Ankush ke saare Forex / Gold EA ek jagah

Ankush New Vision · Version **v1.1.0** · Banaya: 2 Dec 2026

- **23 apne EA** jinka code mila  ·  **17 apne EA** jo sirf Claude chat me hain  ·  **8 tools / bridge EA**  ·  **4 bahar ke EA** (file ke saath)
- Kul **228 code files** (.mq5 / .mq4 / .ex5) — har EA ke **saare versions**, sab repos ki branches aur purani history se nikale
- Har EA ke folder me `INFO.md`: strategy, latest version, status, sab versions ki list, code ka header (changelog), build log, chat links

## Folder kaise bane hain

| Folder | Kya hai |
|---|---|
| `1-MERE-EA/` | Mere banaye EA — code `code/` folder me |
| `2-TOOLS-BRIDGE/` | Trade na karne wale / helper EA: watcher, copy trade, data feed, bridge |
| `3-BAHAR-KE-EA/` | Khareede / demo / open-source EA (`README.md` me poori list) |
| `4-SIRF-CHAT-ME/` | Mere EA jinka code GitHub par nahi mila — sirf jaankari + chat link |
| `5-IDEAS/` | Adhure / soche hue EA |
| `6-BACKTEST-LAB/` | SAMU Backtest Lab ki strategy JSON + rules ki copy |
| `7-IDEA-BANK/` | Naye / behtar EA ke ideas (apne EA + researchers), score ke saath — plan pakka ho tab message |

Status: 🟢 chal raha · 🟡 test / demo / merge baaki · ⚪ ruka hua / purana · 🔴 fail / band · 🔒 lock

## 1. Mere EA (code ke saath)

| # | EA | Latest | Symbol | Status | Files |
|---|---|---|---|---|---|
| 1 | [PERSONAL FX](1-MERE-EA/PERSONAL-FX/INFO.md) | v10.7 | Multi-pair forex + XAUUSD | 🟢 VPS par chal raha (Strategy 4 / 5 / 6) | 47 |
| 2 | [SAMU GOLD KILLER](1-MERE-EA/SAMU-GOLD-KILLER/INFO.md) | v1.13 | XAUUSD | 🟡 Exness demo (…1546) par, GK Command app se START | 14 |
| 3 | [SUPERTREND HEDGE](1-MERE-EA/SUPERTREND-HEDGE/INFO.md) | v1.19 | XAUUSD | ⚪ Band — v2.00 me SUPERTREND GRID ne iski jagah li | 20 |
| 4 | [SUPERTREND GRID](1-MERE-EA/SUPERTREND-GRID/INFO.md) | v2.08 | XAUUSD | ⚪ 30 Oct 2026 ke baad update nahi | 9 |
| 5 | [SAMUSIGNAL CANDLE EA](1-MERE-EA/SAMUSIGNAL-CANDLE-EA/INFO.md) | v1.12 | Forex pairs (1 min) | 🟡 VPS par test | 13 |
| 6 | [SAMUSIGNAL AI AUTO](1-MERE-EA/SAMUSIGNAL-AI-AUTO/INFO.md) | v1.13 | Forex pairs | 🟡 Demo par | 14 |
| 7 | [SamuSignal EA](1-MERE-EA/SAMUSIGNAL-EA/INFO.md) | v1.00 | Forex pairs (15m) | ⚪ Purana | 1 |
| 8 | [ARADHAYA SCALPER](1-MERE-EA/ARADHAYA-SCALPER/INFO.md) | v2.05 | XAUUSD (cent account) | 🟡 VPS par (v2.04 main par; v2.05 sirf branch par) | 7 |
| 9 | [AMC GOLD MASTER](1-MERE-EA/AMC-GOLD-MASTER/INFO.md) | v1.01 | XAUUSD | 🔴 Pehli shaam ke baad 'successful nahi' (bade loss) | 2 |
| 10 | [AMC Last Candle](1-MERE-EA/AMC-LAST-CANDLE/INFO.md) | v1.00 | Forex (M1) | 🟡 Sirf branch par (feature-amc-last-candle-v1.00), main me merge nahi dikha | 1 |
| 11 | [Tithi Gold (pehle 'Basket Grid 3USD')](1-MERE-EA/TITHI-GOLD/INFO.md) | v2.06 | XAUUSD | ⚪ 16 Oct 2026 ke baad update nahi | 13 |
| 12 | [BTC EA (Buster BTC clone)](1-MERE-EA/BTC-EA/INFO.md) | v1.18 | BTCUSD (M30) | ⚪ v1.18 final trailing ke saath (28 Oct) | 8 |
| 13 | [BTCGOLD EA](1-MERE-EA/BTCGOLD-EA/INFO.md) | v1.02 | XAUUSD | ⚪ | 3 |
| 14 | [BTC Trailing Manager](1-MERE-EA/BTC-TRAILING-MANAGER/INFO.md) | v1.03 | BTCUSD | 🔴 Test band — 28 Oct faisla: Buster ka apna trailing hi chalega | 4 |
| 15 | [GridTrend EA Strategy 2 (+ Gridstartagy10k)](1-MERE-EA/GRIDTREND-STRATEGY-2/INFO.md) | v1.06 | XAUUSD (cent live) | 🟢 Live cent account par (Oct 2026: 'mahine bhar se badhiya') | 6 |
| 16 | [SMC Liquidity Sweep](1-MERE-EA/SMC-LIQUIDITY-SWEEP/INFO.md) | v1.01 | XAUUSD | ⚪ v1.01 main par | 2 |
| 17 | [EMA20 M5 SCALPING](1-MERE-EA/EMA20-M5-SCALPING/INFO.md) | v1.02 | Forex (sab pairs, M5) | 🟡 v1.01 main par, v1.02 sirf branch par | 3 |
| 18 | [GOLD 1 HOUR](1-MERE-EA/GOLD-1-HOUR/INFO.md) | v1.00 | Sab pairs | 🟡 Sirf branch par (feature-gold-1-hour-v1.00) | 1 |
| 19 | [AurumX Clone](1-MERE-EA/AURUMX-CLONE/INFO.md) | v1.01 | XAUUSD (M1) | 🔴 Exness par nahi chal sakta (25 Nov) — naya AurumX-style EA chahiye (200–300 trade/din) | 2 |
| 20 | [SAMU Universal EA (Step Basket)](1-MERE-EA/SAMU-UNIVERSAL-EA/INFO.md) | v1.04 | XAUUSD | 🟡 PAPER mode default (Backtest Lab ke saath) | 5 |
| 21 | [Trend Pyramid Grid](1-MERE-EA/TREND-PYRAMID-GRID/INFO.md) | v1.00 | XAUUSD ($10k, 0.03 lot) | 🟡 Compile + paper forward test baaki | 1 |
| 22 | [UT Bot Dual](1-MERE-EA/UT-BOT-DUAL/INFO.md) | v1.00 | Multi-pair | 🟡 Sirf branch par (feature-utbot-dual-v1.00) | 1 |
| 23 | [MEXA SCALP Trade EA](1-MERE-EA/MEXA-SCALP-TRADE-EA/INFO.md) | v1.02 | Forex | ⚪ v1.02 (20 Oct) | 3 |

## 2. Mere EA — sirf chat me (code GitHub par nahi)

| # | EA | Latest | Symbol | Status | Files |
|---|---|---|---|---|---|
| 1 | [GridTrend EA (SAMUGOLDFX) — Strategy 1](4-SIRF-CHAT-ME/GRIDTREND-EA-SAMUGOLDFX/INFO.md) | v3.31 | XAUUSD | 🔒 v3.31 'Strategy 1' lock (aage badlaav nahi) | — |
| 2 | [SamuGrid Alternating Recovery](4-SIRF-CHAT-ME/SAMUGRID-ALTERNATING/INFO.md) | v1.41 | XAUUSD | ⚪ | — |
| 3 | [GRIDHEDGEEA](4-SIRF-CHAT-ME/GRIDHEDGEEA/INFO.md) | v3.1 (bridge v1.17, dashboard v2.1.0) | XAUUSDm demo 433468654 / XAUUSDc live 160123652 | ⚪ Sep 2026 tak live | — |
| 4 | [DGEA (DUALGOLD_EA)](4-SIRF-CHAT-ME/DGEA-DUALGOLD/INFO.md) | v1.21 (dashboard v1.3.2) | XAUUSD + XAUAUD | ⚪ | — |
| 5 | [AMCALGO](4-SIRF-CHAT-ME/AMCALGO/INFO.md) | v1.10 | XAUUSD | ⚪ | — |
| 6 | [Gold Hacker 2.1 / v3 / StraddleBreakout](4-SIRF-CHAT-ME/GOLD-HACKER-STRADDLE/INFO.md) | 2.1 (2.2 rebuild tay hua tha) | XAUUSD | 🔴 Lagatar loss | — |
| 7 | [CapitalProtect_30000](4-SIRF-CHAT-ME/CAPITALPROTECT/INFO.md) | v1.04 | XAUUSDm M15 | ⚪ | — |
| 8 | [DualStop Grid](4-SIRF-CHAT-ME/DUALSTOP-GRID/INFO.md) | v2.11 | XAUUSD 0.01 | 🔴 Har backtest minus | — |
| 9 | [AK_Sekigahara](4-SIRF-CHAT-ME/AK-SEKIGAHARA/INFO.md) | v1.03 | XAUUSD (Exness) | ⚪ | — |
| 10 | [StopCycle SplitVault](4-SIRF-CHAT-ME/STOPCYCLE-SPLITVAULT/INFO.md) | v1.11 | XAUUSDm | ⚪ | — |
| 11 | [MobileForex_9_to_800_EA](4-SIRF-CHAT-ME/MOBILEFOREX-9-TO-800/INFO.md) | v1.01 | 5 forex pairs | ⚪ 5 din zero trade (D1 trend filter) | — |
| 12 | [DailyLevelSweep_Gold](4-SIRF-CHAT-ME/DAILYLEVELSWEEP-GOLD/INFO.md) | v1.2 | XAUUSD M1 | ⚪ | — |
| 13 | [CardwellNW_EA](4-SIRF-CHAT-ME/CARDWELLNW/INFO.md) | v1.10 | XAUUSD M1 | ⚪ | — |
| 14 | [SMA200_Rejection_EA](4-SIRF-CHAT-ME/SMA200-REJECTION/INFO.md) | v1.0 | XAUUSD + forex | ⚪ | — |
| 15 | [CopyMaster + CopySlave](4-SIRF-CHAT-ME/COPYMASTER-COPYSLAVE/INFO.md) | v1 | XAUUSD (Vantage → Exness) | ⚪ Baad me SamuSignal CopyTrade ne jagah li | — |
| 16 | [SupertrendEMA_XAUUSD](4-SIRF-CHAT-ME/SUPERTRENDEMA-XAUUSD/INFO.md) | v5.00 | XAUUSD M15/M30 | ⚪ Jun 2026 | — |
| 17 | [SUPERTREND v10 (GoldGhaziland rebuild)](4-SIRF-CHAT-ME/SUPERTREND-V10/INFO.md) | v10.2 CLEAN | XAUUSD M1 | ⚪ Jul 2026 | — |

## 3. Tools / Bridge EA

| # | EA | Latest | Symbol | Status | Files |
|---|---|---|---|---|---|
| 1 | [Investor Account Watcher (+ MT4 scripts)](2-TOOLS-BRIDGE/INVESTOR-ACCOUNT-WATCHER/INFO.md) | v1.11 | Koi bhi | 🟢 VPS par (dusre EA ke account record karta hai) | 14 |
| 2 | [SamuSignal CopyTrade (Reader / Executor / Bridge)](2-TOOLS-BRIDGE/COPYTRADE-EAS/INFO.md) | v1.07 | XAUUSD filter | 🟢 v1.07 / v1.03 (2 Dec 2026, COPY MANAGER ke saath) | 15 |
| 3 | [FXBridgeEA](2-TOOLS-BRIDGE/FXBRIDGE-EA/INFO.md) | v3.53 | — | ⚪ | 5 |
| 4 | [SamuSignal Data Feed](2-TOOLS-BRIDGE/SAMUSIGNAL-DATA-FEED/INFO.md) | v1.01 | — | 🟢 | 2 |
| 5 | [SamuSignal News Pusher](2-TOOLS-BRIDGE/SAMUSIGNAL-NEWS-PUSHER/INFO.md) | v1.03 | — | 🟢 | 4 |
| 6 | [FX Bars Pusher](2-TOOLS-BRIDGE/FX-BARS-PUSHER/INFO.md) | v1.00 | XAUUSD M5 | ⚪ | 1 |
| 7 | [SignalBridge](2-TOOLS-BRIDGE/SIGNALBRIDGE/INFO.md) | v1.0 | — | ⚪ Purana (Jul 2026) | 1 |
| 8 | [MEXA SCALP Signal EA](2-TOOLS-BRIDGE/MEXA-SCALP-SIGNAL/INFO.md) | v1.00 | Forex | ⚪ | 2 |

## 4. Bahar ke EA (file ke saath)

| # | EA | Latest | Symbol | Status | Files |
|---|---|---|---|---|---|
| 1 | [BotFlow (bahar ka, sirf .ex5)](3-BAHAR-KE-EA/BOTFLOW/INFO.md) | — | ? | ⚪ Demo par check | 1 |
| 2 | [Gold_Sl_Tp (Alox Software v1.03, sirf .ex5)](3-BAHAR-KE-EA/GOLD-SL-TP-ALOX/INFO.md) | — | XAUUSD | ⚪ | 1 |
| 3 | [Btc_V1_Licence (sirf .ex5)](3-BAHAR-KE-EA/BTC-V1-LICENCE/INFO.md) | — | BTCUSD | ⚪ | 1 |
| 4 | [COT1 (geraked/metatrader5 open source)](3-BAHAR-KE-EA/COT1-GERAKED/INFO.md) | v1.2 | Forex | ⚪ Review hua, $100 account par chalane ka plan | 1 |

Baaki bahar ke EA (Buster BTC, GrowthMasters, VELOCYX, CHENTO, GOLD KILLER, AurumX …): [3-BAHAR-KE-EA/README.md](3-BAHAR-KE-EA/README.md)

## Dhyan dene wali baatein

- **Main me merge nahi hue (sirf branch par):** AMC Last Candle v1.00, GOLD 1 HOUR v1.00, UT Bot Dual v1.00, ARADHAYA SCALPER v2.05, EMA20 M5 SCALPING v1.02, MEXA SCALP Trade EA v1.02, COT1 v1.2, Basket Grid 3USD v1.00. Isliye ye VPS Helper se VPS tak shayad nahi pahunche — inki files yahan safe hain.
- **Code missing:** `4-SIRF-CHAT-ME` ke 17 EA ka .mq5 kisi repo me nahi hai. Agar unki file phone / VPS (MQL5\Experts) me hai to wahan se upload kar do, ya chat se nikalwa lo.
- **Bahar ke .ex5** (BotFlow, Gold_Sl_Tp, Btc_V1_Licence) sirf compiled hain — andar ka code dekha nahi ja sakta.
- Ye repo sirf **record / backup** hai. VPS par deploy pehle jaisa `Samusignal/vps-ea` se hi hoga.

## Naya EA aaye to

1. `1-MERE-EA/<NAAM>/code/` me file (poora naam + version, jaise `SAMU GOLD KILLER v1.13.mq5`)
2. Usi folder ka `INFO.md` update (latest version, status)
3. Is README ki table + `STATE.md` update
