# Game rules

Read from the program of PS4 1.95. Numbers like `0x68c130` are places in the program's code, for people who want to check. "Seen in the game" means it was confirmed on a console.

## What decides the eyes

Every chunk has one random generator. Structures are built in this order: mineshaft, village, stronghold, temples, then lakes, dungeons and decoration (`0x508bb0`).

The portal room first uses **760 rolls** for its walls (`0x6b8830`) and then **12 rolls** for the eyes. Each frame has a 10 % chance. Whatever used rolls earlier in the same chunk moves the eyes to other numbers, so one small change gives a completely different portal.

### What uses rolls before the eyes

| Thing | Rolls |
|---|---|
| Straight corridor | walls + 4 |
| Prison | walls + 12 |
| Five-way crossing | walls + 109 |
| Library | walls + 520, plus its chests |
| Chest | 2 |
| Mineshaft corridor | 3 per block of length, 6 more per block with spiders, plus supports, webs, rails and chests |
| Village decoration | from 1 to 768 |
| Village building | one per column of the foundation that is not air |

- Walls only roll where there is **no air**, so a cave through a room changes the count (`0x6bf340`).
- Prison bars, the five-way crossing's extras and the portal room always roll, air or not.

### Water deletes rooms

If a room touches water or lava when it is built, the game **removes the room for good** (`0x6b2950`, `0x6c7c20`). Its rolls are gone in every chunk built after that. Mineshaft pieces work the same way.

The liquid can come from an ocean, a flooded cave, a lake or a single spring in a **neighbour chunk**. This is the main reason why the order of the chunks matters. Seen in the game several times.

## Why a portal can be open without 12 eyes

A portal room can lie across a chunk border. Every chunk rolls its own eyes and lights its own part of the portal. If one chunk gets a full set, its part is lit, even when the frames in the next chunk are empty.

Seen in the game: `-9222150349193320009` (Small) and `250295790395262217` (Medium) are open with 9 eyes.

## Where the stronghold goes

- PS4 1.95 makes up to **30 tries** to find a place in a good biome, each with a new angle (`0x68c130`).
- If all 30 fail, it uses the last chunk it tried. Seen in the game with seed 521 (Large).
- The Wii U version uses 10 tries and a different rule for the angle. That is one reason why Wii U lists don't always work on PS4.

## Differences to common seed tools

Found while comparing with the game's code:

- Caves of 1.95 are one block higher than usually simulated, and they stop when their start is in an ocean.
- Underwater caves and ravines exist and reach strongholds.
- Oceans: 1.95 does not turn warm or frozen ocean into lukewarm or cold next to land. Java 1.13 does.
- Bamboo jungle changes where strongholds and jungle temples can be.
- Village buildings use the chunk's rolls for their foundation (`0x556910`). Seen in the game with `4005952574595332905` (Large) and `-8136896783083900712` (Small).
