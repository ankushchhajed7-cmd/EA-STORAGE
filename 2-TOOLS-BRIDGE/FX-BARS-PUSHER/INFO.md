# FX Bars Pusher

| | |
|---|---|
| Latest version | **v1.00** |
| Symbol | XAUUSD M5 |
| Status | ⚪ |
| Code files | 1 (folder `code/`) |

## Strategy (short me)
Band M5 candles GitHub 'data' branch par (FX TRADER SKILL ke liye). Trade nahi karta.

## Zaroori baatein
- Repo: ankushchhajed7-cmd/FX-TRADER-SKILL-

## Sab versions

| File | Date | Kahan se mila |
|---|---|---|
| `FX Bars Pusher v1.00.mq5` | 2026-11-04 | Samusignal · main |

## Code header — `FX Bars Pusher v1.00.mq5`

```
//+------------------------------------------------------------------+
//| FX Bars Pusher v1.00.mq5                                         |
//| Ankush New Vision                                                |
//|                                                                  |
//| CHANGELOG                                                        |
//| v1.00 (2026-11-04)                                               |
//|  - First build. Reads closed M5 bars of one symbol (XAUUSD) and  |
//|    pushes them to GitHub as one JSON file per UTC day:           |
//|    data/XAUUSD/M5/YYYY-MM-DD.json on the "data" branch.         |
//|  - On start: fills the last HistoryDays days (only missing days),|
//|    then re-writes yesterday and today in full.                   |
//|  - After that: every new closed M5 bar re-writes that day's file.|
//|  - NEVER trades. No orders, no position changes.                 |
//|                                                                  |
//| SETUP (once)                                                     |
//|  1. MT5: Tools > Options > Expert Advisors > tick "Allow         |
//|     WebRequest for listed URL" and add https://api.github.com    |
//|  2. GitHub token: fine-grained, ONLY this repo, Contents =       |
//|     Read and write. Type it in the EA inputs. Never in chat.     |
//|  3. Branch "data" must exist in the repo.                        |
//+------------------------------------------------------------------+
```
