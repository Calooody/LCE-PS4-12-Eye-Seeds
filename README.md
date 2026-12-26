# LCE PS4 12 Eye Seeds

Seeds for **Minecraft: PlayStation 4 Edition 1.95** (Legacy Console Edition) where the **End portal is already open** when you find it.

**Only for PS4 1.95, Classic world size.** Other versions and consoles may give different results.

| Biome scale | Main | Unsure | Maybe |
|---|---:|---:|---:|
| Small | 24,958,277 | 30,624,443 | 43,173,000 |
| Medium | 25,002,190 | 30,696,359 | 43,516,226 |
| Large | 25,223,698 | 32,966,537 | 44,012,373 |

**Download the lists in [Releases](../../releases).**

- **Main:** should be open. Of 360 random seeds, 85 % opened every time, 12 % sometimes and 3 % never (simulated with many chunk loading orders). Lines marked `village` (4 % of the list) are much worse: they opened in only about 28 % of the tries.
- **Unsure:** can be open, but it depends on the way you come, or on something that could not be counted exactly.
- **Maybe:** mostly closed. Only opens if a lake, a spring or something else near the portal changes it in the right way.

## Format

**Columns:** `seed,x,y,z,rule`

`x y z` is the middle of the portal, `y` is the height of the frames, `rule` says [why the seed is in the list](docs/the-lists.md).

Example from the Small list: `-7778321126543051295,45,29,-59,usually-open`. Go to x 45, z -59 and dig down to about y 29. You should see an open portal with all 12 eyes.

Restart the game before you make the world. A warm ocean in a world you played before can [move the stronghold](docs/corrupted-worlds.md).

## What is accounted for

| | Accounted for | Not accounted for |
|---|---|---|
| **Rolls before the eyes** | 760 to 6,000 | More than 6,000 (extremely rare) |
| **Mineshafts and caves** | Almost all cases (levels 0, 1 and 2) | The last very few cases (level 3) |
| **Lakes and springs** | Levels 0 and 1 | Level 2 (very roughly 1.9 million more seeds for "maybe") |
| **Villages** | Portals with a village in the way | Villages changed by an ocean or mountain (about 6 % of the village seeds), level 2 of the villages, village together with a lake or spring |
| **Loading order** | Part of the seeds that depend on it, in unsure and maybe | A complete search for seeds that only open from certain directions |
| **Corrupted worlds** | None | All of them |

## Details

[The lists](docs/the-lists.md) · [Known gaps](docs/known-gaps.md) · [Tests](docs/tests.md) · [How the search works](docs/how-the-search-works.md) · [Game rules](docs/game-rules.md) · [Loading order](docs/loading-order.md) · [Corrupted worlds](docs/corrupted-worlds.md) · [Ruled out](docs/ruled-out.md)

Parts of the search use the open source library Seedra.
