# Gamble Crown Caps — Nintendo DSi starter project

This is **source code**, not a compiled `.nds` ROM. It requires devkitPro/devkitARM
with libnds to build.

## Current prototype
- Name-entry screen (simple alphabetic input; A adds a random letter, B deletes).
- A basic two-screen-style console layout.
- A harmless random-symbol mini-game and a `Kinji Hakari` easter egg.
- A prize screen that returns to the title after roughly six seconds.

## Important limitations
This is an early scaffold, not the finished game. The DSi dual-screen graphics,
touchscreen buttons, exact supplied star image, HyperCam overlay artwork, audio
playback, and a proper 60-second cooldown still need implementation and testing.
The current input uses physical buttons as placeholders. The cooldown logic is
also only a placeholder and must be replaced with a frame-counter timer.

The casino betting/wager mechanic is intentionally not included. This starter
uses a non-wagering luck mini-game instead.

## Build
On a computer with devkitPro installed and the Nintendo DS development tools:
1. Open a devkitPro/MSYS2 terminal.
2. Enter this project directory.
3. Run `make`.
4. The output should be `Gamble_Crown_Caps.nds`.

For Android-only work, you can edit the source files in a code editor and use
a GitHub Actions workflow configured with a devkitPro build environment. A
successful online build still needs to be set up and tested; this archive does
not claim to contain a compiled ROM.
