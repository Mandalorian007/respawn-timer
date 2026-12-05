# Respawn Timer

A big, colour-coded countdown for timing repeating respawns. It's a single HTML file with no dependencies.

**Live:** https://mandalorian007.github.io/respawn-timer/

The background stays green while you're safe, then fades yellow → orange → red in the last few seconds before each respawn, so you can read it out of the corner of your eye. The countdown loops on its own; hit **Sync** when a respawn actually happens to line it back up.

## Controls

| Key | Action |
| --- | --- |
| `Space` | Start / stop |
| `←` / `→` (or `-` / `+`) | Nudge the timer back / forward (hold `Shift` for a fine nudge) |
| `Enter` / `S` | Sync: a respawn just happened, so restart the cycle now |
| `,` | Open settings |

## Settings

Click **⚙** (or press `,`) to change the cycle length (default 25 s), the warning window, when the RESPAWNING label shows, the nudge step sizes, and the safe colour. Settings are saved in your browser.

## Running locally

Open `index.html` in any browser.
