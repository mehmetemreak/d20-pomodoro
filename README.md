# d20 pomodoro

Randomized-duration focus timer. Write the one thing you're working on, roll a die, work that many minutes, roll again for your break.

- **pomodoro mode** (default): separate work and break dice, each with a user-set base (e.g. 10+d20 work / 2+d6 break)
- **pure random mode**: one die for both work and break
- d4, d6, d8, d10, d12, d20, 2d6, 2d10, 2d12
- 3 rerolls per session, shared between work and break
- one-line "what did you get done?" log after every sprint; blank counts as *unlogged*
- session log with markdown export, stored only in your browser (localStorage)

Single `index.html`, vanilla JS, no build, no dependencies, no server. Open the file or serve it statically.
