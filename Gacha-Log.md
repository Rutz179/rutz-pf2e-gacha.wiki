# Gacha log

Every chance leaves one line on the character, so the GM can see who drew what, when, and how many tries it took.

## What gets logged
One line when a chance ends, or when the check found nothing:
- the real date and time (hover it to see who pressed the buttons)
- the character and the game
- the check: *crit*, *success*, *failure (one go)*, *from the GM* (with its result), or *crit failure* (*found nothing*)
- the number of tries and the coins paid for re-tries (hover to see every pull)
- what was taken, with its ★ tier and the coins it was cashed for, or *empty-handed* / *nothing taken*

Each character keeps its last 300 lines. The line is written from the player's own screen, so it is saved even when the GM is not online. Draws made before the log existed are not recorded.

## The window
GM: press the 🎁 button in the token controls → **Gacha log**. Or use the macro `game.rutzGacha.history()`.

- Pick a **character** and a **period** (*All*, *Today*, *Last 7 days*) at the top.
- The table shows each character's totals: **Chances**, **Failed**, **Tries**, **Paid**, and how many ★1 to ★5 finds were taken.
- Below it are the lines, newest first.
- Players have no button for it. A player who runs the macro sees only the lines of their own characters.
- The window redraws by itself when a new line arrives.

Next: [Prizes & item tables](Prizes-and-Item-Tables)
