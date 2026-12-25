# LCE PS4 12 Eye Seeds

Seeds for **Minecraft: PlayStation 4 Edition 1.95** (Legacy Console Edition) where the **End portal is already open** when you find it.

> **Only for PS4 version 1.95, Classic world size.** Other versions, other consoles and other world sizes give different results.

"12 eye" is the usual name for these seeds. What counts here is that the portal is lit. Some portals show fewer than 12 eyes and are still open, see [game rules](docs/game-rules.md#why-a-portal-can-be-open-without-12-eyes).

## Progress

This table only changes when a whole step is finished.

| Step | What it adds | Status |
|---|---|---|
| **Level 0** | Seeds where the simple count already fits. By far the biggest part | ✅ **Done: 70,673,445 seeds** + 1,619,140 [unsure](#what-does-unsure-mean) |
| **Level 1** | Seeds that need a mineshaft or an unusual cave to fit | 🔄 Running |
| **Level 2** | Rarer cases of the same kind | 🔄 Running |
| **Villages** | Portals that share a chunk with a village | 🔄 Running |
| **Final list** | All steps together, no seed twice, random seeds checked again | ⏳ After the steps above |

## Download

The lists are too big for the normal file view, so they are under **[Releases](https://github.com/Calooody/LCE-PS4-12-Eye-Seeds/releases/tag/level-0)**.

| Biome scale | Main list | [Unsure list](#what-does-unsure-mean) |
|---|---:|---:|
| Small | 23,441,166 | 581,568 |
| Medium | 23,550,922 | 530,091 |
| Large | 23,681,357 | 507,481 |
| **Total** | **70,673,445** | **1,619,140** |

Want a quick look first? [`samples/`](samples) has 1,000 random seeds from each main list.

## Format

```
seed,x,y,z,rule
-7778321126543051295,45,29,-59,usually-open
```

This example is from the **Small** list: go to x 45, z -59 and dig down to about y 29. You should see an open portal with all 12 eyes.

- `x y z` is the middle of the portal. `y` is the height of the portal frames.
- `rule` says what the portal needs:

| Rule | List | Meaning |
|---|---|---|
| `usually-open` | Main | The simple count opens it. **Not a promise**, see below |
| `portal-chunk-first` | Unsure | Opens if the portal's chunk loads before water deletes a nearby room |
| `water-removes-room` | Unsure | Opens only if water deletes a room before the portal's chunk loads |
| `iceberg-nearby`, `mineshaft-nearby`, `not-confirmed` | Unsure | An early check said open, a better one could not confirm it |

## What does "unsure" mean?

There are two kinds.

**1. It can open, but not every time: 1,603,734 seeds (99 % of the unsure list).**
These are `portal-chunk-first` and `water-removes-room`. Whether the portal is open depends on which chunk loads first, so on the direction you come from, or on luck near the spawn. **Not known for each seed:** which directions work and how often it opens.

159 of them were simulated from 8 directions:

| Result | Seeds |
|---|---:|
| Open from some directions | 145 (91 %) |
| Open from all 8 | 2 (1 %) |
| Open from none of the 8 | 12 (8 %) |

**2. It may not open at all: 15,406 seeds (1 %).**
These are `iceberg-nearby`, `mineshaft-nearby` and `not-confirmed`. They were kept so that no open portal gets lost.

If you just want a seed that works, use the main list.

## How sure is the main list?

Not every seed was simulated completely. **360 random seeds** from the main list were:

| Result | Seeds |
|---|---:|
| Open every time | 308 (86 %) |
| Open sometimes, depending on the world or the way you come | 44 (12 %) |
| Never open | 8 (2 %) |

On average a seed from the main list was open in about **94 %** of the simulated tries. So check a seed in the game before you use it for a run.

## How to use a seed

1. **Close the game completely and start it again.** A world you played before can change the next one, see [corrupted worlds](docs/corrupted-worlds.md).
2. Make a new world: **Classic** size, the biome scale of the list, the seed.
3. Go to `x z` and dig down to about `y`.

If the portal is close to the spawn, it can be open in one world and closed in the next one **with the same seed**. See [loading order](docs/loading-order.md).

## Not searched

Corrupted worlds, seeds that only open from certain directions, very rare counts, and villages changed by an ocean or mountain. The full list is in [known gaps](docs/known-gaps.md).

## Research

| Page | What it is about |
|---|---|
| [How the search works](docs/how-the-search-works.md) | From 2^64 seeds to this list |
| [Game rules](docs/game-rules.md) | What decides the eyes, with the places in the game's code |
| [Loading order](docs/loading-order.md) | Why one seed can be open and closed |
| [Corrupted worlds](docs/corrupted-worlds.md) | The bug that moves strongholds |
| [Tests](docs/tests.md) | What was checked, in the game and by computer |
| [Known gaps](docs/known-gaps.md) | What is missing or not certain |
| [Ruled out](docs/ruled-out.md) | Ideas that turned out wrong |

No game files and no game code are in this repository. Parts of the search use the open source library Seedra.
