# LCE PS4 12 Eye Seeds

Seeds for **Minecraft: PlayStation 4 Edition 1.95** (Legacy Console Edition) where the **End portal is already open** when you find it.

**Only for PS4 1.95, Classic world size.** Other versions and consoles may give different results.

| Biome scale | Main | Maybe | Unsure | Villages |
|---|---:|---:|---:|---:|
| Small | 24,021,705 | 43,173,000 | 30,624,443 | 936,572 |
| Medium | 24,092,891 | 43,516,226 | 30,696,359 | 909,299 |
| Large | 24,212,006 | 44,012,373 | 32,966,537 | 1,011,692 |

**Download the lists in [Releases](../../releases).**

- **Main:** should be open. Of 343 random seeds, 89% opened every time, 10% sometimes and 1% never (simulated with many chunk loading orders). The usual reason is water from a nearby chunk that deletes a stronghold room ([why it changes](docs/loading-order.md)).
- **Main with spawns:** the same seeds as Main, plus the spawn point and its distance to the portal.
- **Maybe:** mostly closed. Of 136 random lake and spring seeds near the spawn, about 1% opened every time, 15% sometimes and 85% never. Only opens if a lake, a spring or something else near the portal changes it in the right way.
- **Unsure:** can be open, but it depends on the way you come, or on something that could not be counted exactly. The [first two rules](docs/the-lists.md#unsure) open from at least one direction in about 83% of 1,200 simulated seeds. The other rules open [much less often](docs/the-lists.md#how-often-they-open).
- **Villages:** the count fits, but a village is in the way. Of 167 random seeds, 10% opened every time, 57% sometimes and 34% never.

### Corruption lists

Seeds with an open 12 eye portal in a **corrupted** world. You load one of 23 corruption seeds first, then the seed from the list. About 105 million lines per biome scale, with spawn points. Simulated, not tested in the game.

[How to use them](docs/corruption-seeds.md) · [Download](../../releases/tag/corruption-lists)

## Format

**Columns:** `seed,x,y,z,rule`

**Main with spawns:** `seed,x,y,z,rule,spawnx,spawnz,distance`

`x y z` is the middle of the portal, `y` is the height of the frames, `rule` says [why the seed is in the list](docs/the-lists.md).

`spawnx spawnz` is the spawn point. You appear up to 10 blocks away from it in each direction. `distance` is the straight line from there to the middle of the portal, without the height.

Example from the Small list: `-7778321126543051295,45,29,-59,usually-open`. Go to x 45, z -59 and dig down to about y 29. You should see an open portal with all 12 eyes.

Restart the game before you make the world. A warm ocean in a world you played before can [move the stronghold](docs/corrupted-worlds.md).

## What is accounted for

| | Accounted for | Not accounted for |
|---|---|---|
| **Rolls before the eyes** | 760 to 6,000 | More than 6,000 (extremely rare) |
| **Mineshafts and caves** | Easy, rare and very rare cases ([levels 0, 1 and 2](docs/how-the-search-works.md#levels)) | Cases that should be impossible, unless a neighbour chunk does something unusual ([level 3](docs/how-the-search-works.md#levels)) |
| **Lakes and springs** | Level 0 and most of level 1 | Level 2 (very roughly 1.9 million more seeds for "maybe") and a leftover group of [late cases](docs/known-gaps.md) |
| **Villages** | Portals with a village in the way | Villages changed by an ocean or mountain (about 6% of the village seeds), level 2 of the villages, village together with a lake or spring |
| **Loading order** | Part of the seeds that depend on it, in unsure and maybe | A complete search for seeds that only open from certain directions |
| **Corrupted worlds** | Level 0, 1 to 5,000 rolls, in [separate lists](docs/corruption-seeds.md) | Levels 1 and 2, villages, lakes and springs |

## Details

[The lists](docs/the-lists.md) · [Known gaps](docs/known-gaps.md) · [Tests](docs/tests.md) · [How the search works](docs/how-the-search-works.md) · [Game rules](docs/game-rules.md) · [Loading order](docs/loading-order.md) · [Corrupted worlds](docs/corrupted-worlds.md) · [Corruption seeds](docs/corruption-seeds.md) · [Ruled out](docs/ruled-out.md)

Parts of the search use the open source library Seedra.
