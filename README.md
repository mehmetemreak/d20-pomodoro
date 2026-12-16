# d20 pomodoro

**Randomized focus for people who hate timers.** Write the one thing you're working on, roll a die, focus that many minutes. Log what you got done, roll your break.

**▶ Live:** https://mehmetemreak.github.io/d20-pomodoro/

![d20 pomodoro: start, roll, focus](screenshot.png)

## How it works
1. Write the one concrete thing you'll focus on.
2. Roll. The die sets your focus minutes. 3 rerolls per session, shared between focus and break.
3. When time's up, log one line of what you got done (blank counts as *unlogged*), then roll your break.

## Modes
- **pomodoro** (default): separate focus and break dice, each with a base you choose. Default `10+d20` focus / `2+d6` break (≈3.7:1).
- **pure random**: one die for both.

Dice: d4, d6, d8, d10, d12, d20, 2d6, 2d10, 2d12.

## Details
- A ring around the die shows the time left; everything else dims while you focus.
- Keyboard: `Enter` rolls, `Space` starts, `R` rerolls, `Esc` closes settings.
- Chime when time's up, plus optional desktop notifications (asked only when you turn them on).
- `+5 min` to keep going, `skip break`; both are marked in the log.
- Session log with markdown export. Everything stays in your browser (localStorage). No account, no server, no tracking.

Single `index.html`, vanilla JS, no build, no dependencies. Built by someone with ADHD, for himself first. It's a timer, not a treatment.

## License
MIT
