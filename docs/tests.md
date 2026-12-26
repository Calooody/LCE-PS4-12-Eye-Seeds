# Tests

## In the game (PS4 1.95, Classic)

Coordinates are `x y z`. For a portal they are its middle, with `y` at the height of the frames. Use Classic size and a freshly started game.

Open portals from the main list:

| Seed | Biome scale | Portal | Seen |
|---|---|---|---|
| `-7778321126543051295` | Small | 45 29 -59 | 12 eyes |
| `-9222784558816543127` | Small | 11 36 4 | 12 eyes |
| `-9222150349193320009` | Small | 1 42 4 | 9 eyes, open |
| `-6440522136940880701` | Small | 28 35 258 | 12 eyes, 5 of 5 worlds |
| `250295790395262217` | Medium | 68 36 -127 | 9 eyes, open |
| `-9112305645594555231` | Medium | 108 20 -4 | open |
| `7444475275558471126` | Large | -6 34 -141 | 12 eyes |
| `7971623428540616069` | Large | 55 14 -110 | 12 eyes |
| `9014708956015509693` | Large | 98 35 -10 | open |
| `6151868253958129684` | Large | -123 28 125 | 12 eyes |

**A seed from the main list that was closed:** `-8783380524135940406` (Medium, portal at 92 21 28) had 0 eyes. Water deleted the staircase next to the portal room. The brick pattern in the screenshot shows it: 31 of 31 bricks in the portal chunk match a count without that staircase. It stays in the list as an example of the "not always" seeds.

Other tests that failed and led to a better simulation:

| Seed | Biome scale | Portal | Seen | What was missing |
|---|---|---|---|---|
| `-5874953203393263891` | Medium | -124 29 119 | closed | underwater caves |
| `-8798955219640754308` | Medium | 53 35 100 | closed | caves were one block too low |
| `4709164088675943829` | Medium | 96 16 0 | closed, 0 eyes | cave and terrain rules |
| `-974422623411405867` | Small | 11 33 5 | closed, 0 eyes (1 was predicted) | a lake that deletes a mineshaft piece. The lake is on the surface at x 0 z -6 |

## Against the game's own code

Parts of the search were compared with results of the game's own program:

| Part | Compared | Different |
|---|---:|---:|
| Mineshaft layouts | 12,730 | 0 |
| Chunks with mineshafts, every block and roll | 50,920 | 0 |
| Stronghold rooms | over 100,000 | 0 |
| Stronghold positions | 241,318 | 0 |
| Village pieces, height | 32,220 | 0 |
| Chunks with caves and ravines, every block | 5,335 | 0 |

## Against an older list

A public Wii U list for Small biomes has 13,659,219 seeds, all with exactly 760 rolls.

- The first stage was compared where it was finished at that time: 51,278 of 51,278 found.
- Nine later cases were not kept. On all nine the first try for the stronghold fails, and the Wii U and the PS4 go on differently from there.

## Rejected seeds

Random rejected candidates were built with the game's own code to see if the search throws away open portals.

| Part | Rejected candidates | Open | Reason |
|---|---:|---:|---|
| Level 0 | 10,451 | 203 | 22 were already in a list, 181 open because of a lake or spring |
| Level 1 | 39,535 | 56 | 43 were already in a list, 11 open because of a lake or spring, 2 because of single blocks from a neighbour chunk |
| Level 2 | 24,000 | 39 | 1 was already in a list, 37 open because of a lake or spring, 1 not explained |
| Villages | 24,000 | 0 | |

The lake and spring check was run for level 0 and level 1, but not for level 2. See [known gaps](known-gaps.md).

## The published files

- Every line was read again: right order, no seed twice in the same list, valid numbers.
- The portal position was worked out again for every seed. It was in the expected chunk for all of them.
- No seed is in two lists of the same biome scale.
- All 72,292,585 seeds of the older level 0 lists are in the new lists, at the same position.
- 360 random main list seeds were simulated with many loading orders: 305 always open, 45 sometimes, 10 never.
