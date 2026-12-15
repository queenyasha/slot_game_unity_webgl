# Retro Arcade Slot Machine (Unity WebGL)

A classic 3-reel pixel-art slot machine built in Unity featuring weighted RNG outcomes, curve-driven cyclic reel animations, procedural WebGL-safe retro audio, and risk-reward bonus mechanics.

---

## Game Overview

Players begin each run with **100G** credits and spin a 3-reel slot machine populated with four symbols (**Red 7**, **Cherry**, **Bell**, and **BAR**). Landing three matching symbols across the center payline awards a payout determined by symbol rarity and the active bet (**10G**, **50G**, or **100G**).

### Controls
* **Pull Red Lever:** Deducts the active wager and spins all three reels.
* **Bet Button:** Opens the wager selection panel (`Bet 10G`, `Bet 50G`, `Bet 100G`, `Exit`).
* **Mute Button:** Toggles background lounge music, mechanical reel audio, and sound effects.
* **Quit Button:** Cleanly ends the current WebGL session (or exits Play Mode in the Unity Editor).

### Paytable & Symbol Weights
| Symbol | Relative RNG Weight | 3-of-a-Kind Multiplier | Payout (10G Bet) |
| :--- | :---: | :---: | :---: |
| **Cherry** | 35 | `2×` | `20G` |
| **Bell** | 30 | `3×` | `30G` |
| **BAR** | 25 | `5×` | `50G` |
| **Red 7 (Jackpot)** | 10 | `15×` | `150G` |

---

## Instructions to Run WebGL Build

Modern web browsers block WebGL builds opened directly via `file://` due to CORS security restrictions. Serve the `/Build/WebGL` folder over a local HTTP server using any of the methods below:

### Option 1: Using VS Code Live Server
1. Open the repository folder in Visual Studio Code.
2. Right-click `Build/WebGL/index.html` and select **Open with Live Server**.

### Option 2: Using Python HTTP Server
1. Open a terminal inside the `Build/WebGL` directory:
   ```bash
   cd Build/WebGL
   ```
2. Start a local server:
   ```bash
   python -m http.server 8000
   ```
   *(On Windows, run `py -m http.server 8000` if `python` is not added to your system `PATH`.)*
3. Open `http://localhost:8000` in your browser.

### Option 3: Using Node.js (`npx`)
1. Open a terminal inside `Build/WebGL` and run:
   ```bash
   npx http-server -p 8000
   ```
2. Open `http://localhost:8000` in your browser.

---

## Bonus Features

* **Near-Miss Tension Slow-Mo:** When Reels 1 and 2 land on matching symbols, Reel 3 extends its spin duration by `+0.9s` and displays a suspense prompt (`"ONE MORE FOR A MATCH...!"`).
* **2-Cherry Consolation Refund:** Landing any two Cherries on the center payline refunds `1×` the current wager.
* **BAR Lock Sticky Respin:** Landing two `BAR` symbols on Reels 1 and 2 locks both reels in place and triggers an automatic free respin on Reel 3.
* **Bell Fever (`2×` Free Spin):** Every third 3-Bell win awards a free `2×` multiplier spin on the next pull.
* **Capped Rescue Loans & Automatic Debt Repayment:** When credits fall below the `10G` minimum bet, players can take up to **2 Rescue Loans (`50G` each)** per run; subsequent winnings automatically repay active debt before adding net coins to the balance.
* **Procedural WebGL Audio & Mute Toggle:** Synthesizes warm electric-piano lounge BGM, mechanical reel-tick loops, rising-pitch reel stops, and win/loss chimes with instant audio muting.

---

## Thought Process & Approach

* **Decoupled OOP Architecture:** Game logic is separated into focused components—`SlotRNG` handles weighted random selection, `ReelController` manages cyclic UI scrolling, `SoundManager` controls procedural audio channels, and `SlotMachineManager` coordinates game state, payouts, rescue loans, and HUD updates.
* **Deterministic Outcome & Frame-Rate-Independent Snapping:** Spin results are rolled via `SlotRNG` before animation starts so frame-rate variations in WebGL never affect payout fairness. Each `ReelController` interpolates a continuous scroll offset along an `AnimationCurve` across multiple full rotations and snaps directly to the target symbol position.
* **WebGL UI & Viewport Reliability:** Each reel window uses `RectMask2D` with center-anchored transforms to avoid WebGL stencil-buffer clipping issues, and `Build/WebGL/index.html` includes responsive viewport CSS scaling so the cabinet fits cleanly inside browser windows without scrollbars.
* **Zero-Asset Procedural Audio:** `SoundManager` generates audio waveforms mathematically in C# via `AudioClip.Create`, eliminating external audio file overhead and keeping the WebGL build lightweight.

---

