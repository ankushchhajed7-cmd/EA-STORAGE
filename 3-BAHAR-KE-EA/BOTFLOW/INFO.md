# BotFlow (bahar ka, sirf .ex5)

| | |
|---|---|
| Latest version | **—** |
| Symbol | ? |
| Status | ⚪ Demo par check |
| Code files | 1 (folder `code/`) |

## Strategy (short me)
Compiled EA, source code nahi. Inputs / behaviour abhi samajhna baaki.

## Sab versions

| File | Date | Kahan se mila |
|---|---|---|
| `BotFlow.ex5` | 2026-11-12 | Samusignal · main |

## Build log (purani STATE.md files se)

### VPS Helper v1.03 + BotFlow.ex5 (12 Nov 2026)
- User ne `BotFlow.ex5` (compiled EA, source nahi) VPS par bhejne ko kaha. Helper ab tak sirf `.mq5` uthata tha -> v1.03: `vps-ea/` aur `copytrade-ea/` ki `.ex5` bhi har MT5 terminal ke `MQL5\Experts` me **seedha copy** (compile nahi). COPY tab "VPS Helper" card me "ex5 copy hui" dikhega.
- Helper ka naya version aate hi agli baari ek baar poora deploy dobara jaanchta hai (`state.hv`), taaki usi commit ki .ex5 chhoot na jaaye. Isliye merge ke baad BotFlow pahunchne me ~4-6 min lag sakte hain (pehle helper khud update, phir copy).
- Faisla: repo PUBLIC hai — user ne kaha phir bhi public repo me hi daalo.
- Helper chart pe EA nahi lagata — BotFlow chart pe lagana manual. Ex5 ke andar ka code dekha nahi ja sakta -> pehle DEMO, "Allow DLL imports" band.
- **Baaki:** BotFlow ki inputs / behaviour samajhna (demo / Strategy Tester se).
