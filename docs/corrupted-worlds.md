# Corrupted worlds

Sometimes a world has its stronghold rooms in the wrong place, although the seed is right. It is a bug in the game, and it follows clear rules.

## What happens

The game keeps **one shared list of the four directions**. Many parts of the game read it. Hanging coral, which grows in **warm oceans**, shuffles this list itself instead of a copy (`0x1d1a50`). The list stays shuffled **until the game is closed**.

The stronghold uses the list once, for the direction of its first staircase (`0x6b2d00`). With a shuffled list the staircase points another way, so the whole stronghold comes out different.

## What that means

- Each seed normally has the usual stronghold and **3 other ones**.
- Corruption belongs to the world, not to the seed. A new world after a restart is normal again.
- A seed with a warm ocean near the spawn can corrupt itself.

## How to avoid it

Close the game completely and start it again before you make the world.

## Evidence

- `-8560337101245623921` (Small): the corrupted world had its portal at 4 -1, exactly where one of the turned strongholds puts it. The normal world had it at -4 -4, as predicted.
- `-9222572416879413560` (Small): a library stood where the turned stronghold has one, and there was no portal room.

Not tested on purpose yet: load a world with a warm ocean first and then a known seed without closing the game.

The seeds in this repository are for **normal** worlds. Corrupted ones were not searched.
