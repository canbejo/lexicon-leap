[![make.fun · u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01](https://make.fun/badge/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01.svg)](https://make.fun/bounty/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01?utm_source=github&utm_medium=readme&utm_campaign=u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01)
[![rank](https://make.fun/badge/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01/canbejo/lexicon-leap/rank.svg)](https://make.fun/bounty/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01)
[![reward](https://make.fun/badge/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01/canbejo/lexicon-leap/reward.svg)](https://make.fun/bounty/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01?utm_source=github&utm_medium=readme&utm_campaign=u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01)

Built for [make.fun](https://make.fun/bounty/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01).

# LEXICON LEAP

**Lexicon Leap** is a fast-paced browser word-ladder race against a 90-second clock. Transform each starting word into the target word one letter at a time, climb through six handcrafted 4- and 5-letter ladders, and build streak multipliers for clean, par-efficiency clears.

Everything runs offline in a single static HTML file (`game/index.html`) with vanilla HTML, CSS, JavaScript, an embedded 4,286-word English dictionary, and synthesized WebAudio feedback.

## Rules

1. **One Letter Per Leap**: Each round displays a **Start Word** and a **Target Word** of equal length (4 or 5 letters). Select one letter tile and swap it to form a new valid English word.
2. **Beat the 90-Second Clock**: Reach the target word before the timer hits zero. Every rung is checked against the built-in offline dictionary—an invalid word shakes the board and deducts **3 seconds**.
3. **Target Lock Visuals**: Letters that match the target word's position glow in teal, while your staged replacement letter highlights in amber so you can read progress at a glance.
4. **Hints**: Stuck on a rung? Click **HINT** to run an instant breadth-first shortest-path search from your current word and reveal an optimal next step (costs **75 points**).
5. **Scoring & Streaks**:
   - **Base Clear**: +300 pts
   - **Time Left Bonus**: +10 pts per remaining second
   - **Par Efficiency Bonus**: +250 pts for matching or beating Par (scales down for extra steps)
   - **Streak Multiplier**: Clean clears increase your multiplier (`x1.0` -> `x1.25` -> `x1.5` -> `x2.0` -> `x2.5` -> `x3.0`)

## Handcrafted Ladders

| Round | Ladder | Length | Par |
| --- | --- | --- | --- |
| 1 | `COLD` -> `WARM` | 4 letters | 4 steps |
| 2 | `HEAD` -> `TAIL` | 4 letters | 5 steps |
| 3 | `MIND` -> `SOUL` | 4 letters | 6 steps |
| 4 | `STONE` -> `SHADE` | 5 letters | 4 steps |
| 5 | `FLOUR` -> `BREAD` | 5 letters | 6 steps |
| 6 | `SLEEP` -> `DREAM` | 5 letters | 6 steps |

## Controls

- **Mouse / Touch**: Click a letter tile to select a slot, click a letter on the on-screen keyboard, then click **LEAP** (or use **HINT**, **UNDO STEP**, **CLEAR**, and **SFX ON/OFF**).
- **Physical Keyboard**:
  - `Left` / `Right` arrows, `Tab`, or `1`–`5`: Select letter slot
  - `A`–`Z`: Stage a replacement letter in the active slot
  - `Enter`: Submit your leap (or advance to the next puzzle)
  - `Backspace` / `Escape`: Clear the staged letter

## Running Locally

Open `game/index.html` directly in any modern browser. To package the output directory and generate `dossier.json`:

```bash
MAKEFUN_OUTPUT_DIR=/tmp/out-word node main.ts
```
