# Corruption seeds

Lists of seeds with an **open portal with all 12 eyes in a corrupted world**. First you load a corruption seed, then you make the seed from the list. [Why this works](corrupted-worlds.md).

**Only for PS4 1.95, Classic world size.**

| Biome scale | Main | Unsure |
|---|---:|---:|
| Small | 105,423,325 | 5,563,546 |
| Medium | 105,589,059 | 5,367,711 |
| Large | 105,768,701 | 5,271,884 |

A seed can be in a list more than once, because different corruption seeds can give it different strongholds. All files together have 290,201,846 different strongholds from 280,338,878 different seeds.

## How to use

1. Close the game completely and start it again.
2. Pick **one** number from the `load` column. Find it in the [table below](#the-23-corruption-seeds) and create that seed as a new world: Classic, biome scale **Small**.
3. Wait about a minute. You don't have to go anywhere.
4. Leave the world. **Do not close the game.**
5. Create the seed from the list as a new world: Classic, with the biome scale of the file.

Load only one corruption seed per game start. A second one shuffles the list again.

## Columns

Main: `seed,x,y,z,rule,load,spawnx,spawnz,distance`

Unsure: `seed,x,y,z,rule,load`

| Column | Meaning |
|---|---|
| `x y z` | Middle of the portal, `y` is the height of the frames |
| `rule` | [Why the seed is in the list](#unsure) |
| `load` | The corruption seeds that work, as numbers from 1 to 23. You only need one of them |
| `spawnx spawnz` | The spawn point. You appear up to 10 blocks away from it in each direction |
| `distance` | Straight line from the spawn point to the middle of the portal, without the height |

Example from the Small list: `-9223344631749227671,-30,28,144,usually-open,10 11,-16,140,14.6`. Load corruption seed 10 or 11 first. Then the portal is at x -30, z 144, about y 28, and the spawn point is about 15 blocks away.

The files are very big (about 7 GB each after unpacking). Notepad and Excel can't open them. The main lists are `.7z` files, which you can open with [7-Zip](https://www.7-zip.org).

## The 23 corruption seeds

A structure that normally faces north faces the direction in the "North" column instead, and so on.

| Number | Seed (Small) | North | East | South | West | Tested on a PS4 |
|---:|---|---|---|---|---|---|
| 1 | `59398` | North | East | West | South | Yes |
| 2 | `8645` | North | South | East | West | Yes |
| 3 | `246854` | North | South | West | East | No |
| 4 | `96569` | North | West | East | South | No |
| 5 | `97462` | North | West | South | East | No |
| 6 | `871538` | East | North | South | West | No |
| 7 | `401202` | East | North | West | South | No |
| 8 | `610236` | East | South | North | West | No |
| 9 | `295372` | East | South | West | North | No |
| 10 | `272617` | East | West | North | South | No |
| 11 | `849023` | East | West | South | North | No |
| 12 | `86677` | South | North | East | West | No |
| 13 | `240090` | South | North | West | East | No |
| 14 | `83560` | South | East | North | West | No |
| 15 | `8966` | South | East | West | North | No |
| 16 | `311391` | South | West | North | East | Yes |
| 17 | `565176` | South | West | East | North | No |
| 18 | `234487` | West | North | East | South | No |
| 19 | `89078` | West | North | South | East | No |
| 20 | `510586` | West | East | North | South | No |
| 21 | `15804` | West | East | South | North | No |
| 22 | `317806` | West | South | North | East | No |
| 23 | `17309` | West | South | East | North | Yes |

All 23 were simulated with many loading orders and always shuffled the list in the same way.

## How sure are the lists

Simulated with many loading orders, not tested in the game:

| Rule | Seeds | Opened at least once |
|---|---:|---:|
| `usually-open` (Main) | 330 | 318 (272 of them every time) |
| `portal-chunk-first` | 90 | 82 |
| `water-removes-room` | 60 | 60 |
| `iceberg-nearby` | 60 | 2 |
| `mineshaft-nearby` | 60 | 0 |

If a seed from the list has its own warm ocean near the spawn, it can shuffle the list again and move the stronghold. These seeds are not marked.

The spawn points are calculated, including trees, lakes and most buildings. Mansions and outposts were not checked. The spawn point is for the first number in `load`. In 486 lines another number gives another spawn point.

## Unsure

[What the rules mean](the-lists.md#unsure).

| Rule | Small | Medium | Large |
|---|---:|---:|---:|
| `portal-chunk-first` | 2,184,650 | 2,011,053 | 1,892,353 |
| `water-removes-room` | 439,208 | 387,733 | 348,530 |
| `mineshaft-nearby` | 2,665,773 | 2,698,189 | 2,752,479 |
| `iceberg-nearby` | 259,295 | 258,860 | 269,597 |
| `village-decoration` | 14,620 | 11,876 | 8,925 |
| **Total** | **5,563,546** | **5,367,711** | **5,271,884** |

## Not searched

See [known gaps](known-gaps.md#corruption-lists).
