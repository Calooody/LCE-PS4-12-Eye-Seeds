# Loading order

The same seed can be open in one world and closed in the next one. Both were seen in the game.

## Why

A chunk is filled with structures, lakes and springs as soon as its neighbours at +x, +z and +x+z exist (`0xcdf6e0`). If the chunk with a spring is filled first, its water can delete a stronghold room. If the portal chunk is filled first, the room is still there and its rolls count.

## Far from the spawn: the way you come

The game loads chunks within 16 chunks of the player, **closest first** (`0xcbf030`). So the order depends on the direction you come from.

| Seed (Small) | Straight from spawn | Other way |
|---|---|---|
| `-7496320545886972168` | 4 eyes, closed | over -350,250 and -350,-60, then east: 12 eyes, **open** |
| `6853533890343427929` | 0 eyes, closed | from the west or northwest: **open** |

Seeds like these are **not in the lists yet**. The first check for them looked at too few chunks, so its results are not used.

## Near the spawn: luck

When a world is created, 25 x 25 chunks around the spawn are made at once. One thread builds chunks and another one fills them. Which one is ahead changes a little every time.

`-8520537159692063482` (Small) in five new worlds: open, closed, open, open, closed. The simulation gave exactly these pictures and no others.

Sometimes you can see the order: water that hangs in the air for a moment flowed there before the room below was cut out.

From ten worlds, filling a chunk seems to take about 1.2 to 1.4 times as long as building it. That is a rough number.

## How common is it?

Of 360 random seeds from the main list, 308 opened every time, 44 sometimes and 8 never.
