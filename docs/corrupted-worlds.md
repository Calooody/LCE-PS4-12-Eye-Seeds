# Corrupted worlds

Sometimes a world has its stronghold rooms in the wrong place, although the seed is right. It is a bug in the game, and it follows clear rules.

## What happens

The game keeps **one shared list of the four directions**. Many parts of the game read it. Hanging coral, which grows in **warm oceans**, shuffles this list itself instead of a copy (`0x1d1a50`). The list stays shuffled **until the game is closed**.

The stronghold uses the list once, for the direction of its first staircase (`0x6b2d00`). With a shuffled list the staircase points another way, so the whole stronghold comes out different.

## What that means

- Each seed normally has the usual stronghold and **at least 3 other ones**.
- Corruption belongs to the world, not to the seed. A new world after a restart is normal again.
- A seed with a warm ocean near the spawn can corrupt itself.

## How to avoid it

Close the game completely and start it again before you make the world.

## How to use it

If you corrupt a world on purpose with a known seed, you always get the same other stronghold. See [corruption seeds](corruption-seeds.md).

## Evidence

Coordinates are `x y z`. For a portal they are its middle, with `y` at the height of the frames. Use Classic size and a freshly started game.

| Seed (Small) | Normal world | Corrupted world that was seen |
|---|---|---|
| `-8560337101245623921` | Portal at -4 39 -4, 0 eyes | Portal at 4 42 -1, 1 eye. One of the turned strongholds has it exactly there |
| `-9222572416879413560` | Portal should be at 2 24 1 | A library stands there. The turned stronghold has its portal room at x 58 to 73, z 42 to 52 instead (predicted, not visited) |

So if the portal isn't where it should be, the world is probably corrupted.

The normal lists are for **normal** worlds. For corrupted worlds there are [separate lists](corruption-seeds.md).
