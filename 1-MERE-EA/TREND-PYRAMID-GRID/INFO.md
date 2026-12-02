# Trend Pyramid Grid

| | |
|---|---|
| Latest version | **v1.00** |
| Symbol | XAUUSD ($10k, 0.03 lot) |
| Status | 🟡 Compile + paper forward test baaki |
| Code files | 1 (folder `code/`) |

## Strategy (short me)
Trend grid + pyramid (profit me add) combo; switch on karte hi trend direction me trade. Backtest (101 din real M1): +$1,602 (16%), DD 7%.

## Claude chats
- https://claude.ai/chat/667e9c5a-ba1a-4420-bfaa-2ed944207a6f

## Sab versions

| File | Date | Kahan se mila |
|---|---|---|
| `Trend Pyramid Grid v1.00.mq5` | 2026-11-19 | SAMU-BACKTEST-LAB · main |

## Code header — `Trend Pyramid Grid v1.00.mq5`

```
//+------------------------------------------------------------------+
//|                                  Trend Pyramid Grid v1.00.mq5    |
//|  SAMU Backtest Lab ki "Trend Pyramid" strategy (schema            |
//|  samu-strategy/4, docs/PYRAMID-RULES.md) ke bilkul same rules:    |
//|  H1 EMA 50/200 trend ki side turant entry (koi wait nahi),        |
//|  profit side har step pe add + trailing SL, combo loss grid,      |
//|  basket TP, daily $ target/loss (07:00 IST), trend flip,          |
//|  Friday close, news filter (sirf nayi basket).                    |
//|  Default = strategies/trend-pyramid-10k.json, preset COMBO_10:    |
//|  $10,000, lot 0.03, step $10, loss grid 2. PAPER mode default.    |
//+------------------------------------------------------------------+
```

## Build log (purani STATE.md files se)

### Trend Pyramid (19 Nov 2026)
- Ankush ne grid EA ke 4 plan mein se Plan 1 (trend grid) + Plan 4 (pyramid) mila ke chuna; shart: EA on hote hi trend ki side turant trade, koi wait nahi. Pure vs combo ka faisla data se
- Ankush (19 Nov): **aage se har backtest is Lab mein hi** (alag chat script nahi)
- 101 din, $1000, CSV spread: **COMBO_10 +$534 (+53%), DD 19%, PF 1.28, chaaro raaste same**; COMBO_8 +$205…+$377; PURE_10 +$242. Step $2–3: Auto ±, Worst −$1,600 se −$2,900 (M1 raasta tight trailing ko naap nahi sakta) → chhota step reject
- Pehle chat ka Twelve Data M5 test (Pure $2 = +$589) galat tha — candle raasta + spread model kamzor. Details: `research/trend-pyramid/REPORT.md`
- **Ankush (19 Nov): account $10,000, lot 0.03.** COMBO_10 (101 din, CSV spread): **+$1,602 (+16.0%), DD $780 (7.0%), worst din −$120, 51 green / 27 red din**, chaaro raaste same. Mahine: Aug −$160 · Sep +$947 · Oct +$261 · Nov +$554. Avg ~$20/din (target 1%/din = $100 se kaafi kam)
- Ankush (19 Nov): "Final karna" → naam **Trend Pyramid Grid v1.00**, EA bana (PAPER default). Agla: compile + PAPER forward test
