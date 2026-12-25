# Loading order

The same seed can be open in one world and closed in the next one. Both were seen in the game.

Coordinates are `x y z`. For a portal they are its middle, with `y` at the height of the frames. Use Classic size and a freshly started game.

## Why

A chunk is filled with structures, lakes and springs as soon as its neighbours at +x, +z and +x+z exist (`0xcdf6e0`). If the chunk with a spring is filled first, its water can delete a stronghold room. If the portal chunk is filled first, the room is still there and its rolls count.

## Far from the spawn: the way you come

The game loads chunks within 16 chunks of the player, **closest first** (`0xcbf030`). So the order depends on the direction you come from.

| Seed (Small) | Portal | Straight from spawn | Other way |
|---|---|---|---|
| `-7496320545886972168` | -21 29 -40 | 4 eyes, closed. The eyes are at x z: -23 -41, -23 -39, -21 -42, -21 -38 | First to x -350 z 250, then x -350 z -60, then east to the portal: 12 eyes, **open** |
| `6853533890343427929` | -101 31 -18 | 0 eyes, closed | From the west or northwest: 9 eyes, **open**. The 3 frames at z -16 are empty |

Make a new world for each try, because chunks that were loaded once stay as they are.

Seeds like these are **not in the lists yet**. The first check for them looked at too few chunks, so its results are not used.

## Near the spawn: luck

When a world is created, 25 x 25 chunks around the spawn are made at once. One thread builds chunks and another one fills them. Which one is ahead changes a little every time.

Example: `-8520537159692063482` (Small), portal at **-61 30 -66**. Make a few new worlds and look at the eyes. Five worlds were tried:

| Worlds | Eyes | Portal |
|---|---|---|
| 3 | 9, the 3 frames at z -64 are empty | open |
| 1 | 2, at x z: -63 -65 and -61 -64 | closed |
| 1 | 1, at x z: -63 -65 | closed |

The simulation gave exactly these three pictures.

Sometimes you can see the order: water that hangs in the air for a moment flowed there before the room below was cut out.

From ten worlds, filling a chunk seems to take about 1.2 to 1.4 times as long as building it. That is a rough number.

## How common is it?

Of 360 random seeds from the main list, 308 opened every time, 44 sometimes and 8 never.
