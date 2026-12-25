# Game rules

Read from the program of PS4 1.95. Numbers like `0x68c130` are places in the program's code, for people who want to check. "Seen in the game" means it was confirmed on a console.

Coordinates are `x y z`. For a portal they are its middle, with `y` at the height of the frames. Use Classic size and a freshly started game.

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

Try it yourself:

| Seed | Biome scale | Portal | What you should see |
|---|---|---|---|
| `-9222150349193320009` | Small | 1 42 4 | Open with 9 eyes. The 3 frames on the west side (x -1, z 3 to 5) are empty, they are in the next chunk |
| `250295790395262217` | Medium | 68 36 -127 | Open with 9 eyes. The 3 frames on the north side (z -129, x 67 to 69) are empty, they are in the next chunk |

## Where the stronghold goes

- PS4 1.95 makes up to **30 tries** to find a place in a good biome, each with a new angle (`0x68c130`).
- If all 30 fail, it uses the last chunk it tried. Seen in the game: seed `521`, Large, has its portal room at -38 53 45, which is where that rule puts it.
- The Wii U version uses 10 tries and a different rule for the angle. That is one reason why Wii U lists don't always work on PS4.

## Details that are easy to get wrong

A seed tool that misses one of these gets the wrong number of rolls for some portals.

### Caves

- Caves are **one block higher** than Seedra placed them for this version when this project started (`0x3deb80`).
- An ocean stops caves in two ways: a tunnel that **starts** under an ocean ends at once, and a part of a tunnel that **runs** under an ocean carves nothing.
- Underwater caves and ravines exist, and they reach strongholds.

This comes from the game's code, not from screenshots. The search's caves and ravines were compared block by block with the ones the game's own code makes: **0 of 5,335 chunks were different**.

### Biomes

- Warm and frozen oceans stay warm and frozen right up to the land (`0x4d8580`).
- Bamboo jungle changes where strongholds and jungle temples can be.

### Villages

The blocks of a village building don't touch the chunk's rolls, but the **foundation** under it does: one roll for each column whose lowest block is not air (`0x556910`). So a lamp post in the portal's chunk is enough to change the eyes.

To see it, go to these portals. A tool that leaves the foundations out predicts the last column:

| Seed | Biome scale | Portal | What you should see | Without foundations |
|---|---|---|---|---|
| `4005952574595332905` | Large | 79 30 6 | 5 eyes, and only 3 portal blocks lit: x 80, z 5 to 7 | 4 eyes, nothing lit |
| `-8136896783083900712` | Small | -47 29 78 | 6 eyes, all 9 portal blocks lit | 0 eyes, nothing lit |
