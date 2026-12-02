# COT1 (geraked/metatrader5 open source)

| | |
|---|---|
| Latest version | **v1.2** |
| Symbol | Forex |
| Status | ⚪ Review hua, $100 account par chalane ka plan |
| Code files | 1 (folder `code/`) |

## Strategy (short me)
geraked ke open-source EA collection se; fork repo ankushchhajed7-cmd/metatrader5.

## Sab versions

| File | Date | Kahan se mila |
|---|---|---|
| `COT1 v1.2.mq5` | 2026-11-08 | Samusignal · sirf branch / purani history |

## Code header — `COT1 v1.2.mq5`

```

```

## Build log (purani STATE.md files se)

### COT1 v1.2 (geraked/metatrader5, single-file VPS build)
- Weekly CFTC COT pair EA (Mon/Tue 03:00+), original MIT code by geraked, review: ankushchhajed7-cmd/metatrader5 STATE.md.
- Include files + COT1 ek hi file me jod diye (VPS Helper sirf .mq5 deploy karta hai). SuperTrend filter hata diya (default me off tha).
- Defaults demo-safe: Risk 0.5, Grid=false, IgnoreTP=false.
- Compile VPS Helper se check karna. Allow DLL imports ON (WinINet). Strategy Tester me nahi chalta.
