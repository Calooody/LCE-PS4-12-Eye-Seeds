# How the search works

There are 2^64 seeds, far too many to try one by one. The search goes backwards: it starts from "the portal has enough eyes" and works out which seeds can do that.

| Stage | What happens | Runs on |
|---|---|---|
| **A** | For every possible portal chunk and every possible number of random rolls before the eyes, find the lower 48 bits of the seed that give an open portal | Processor and graphics card |
| **B** | Keep only those where a stronghold really puts its portal room in that chunk. Work out how many rolls its rooms, mineshafts and caves can use | Processor and graphics card |
| **C** | Try all 65,536 values of the upper 16 bits. They decide the biomes, and the biomes decide where the stronghold goes | Graphics card |
| **Final check** | Build terrain, caves and rooms for each full seed and count the rolls | Processor |
| **Water checks** | Look for lakes and springs that delete a room or a mineshaft piece | Processor |

## Numbers

- Portal chunks looked at: 53 x 53 = 2,809, all chunks from -26 to 26. The outermost ones never had a portal in level 0.
- Rolls before the eyes: 760 to 5,000, plus an extra pass from 5,001 to 6,000. 760 is the smallest possible number because the portal room's own walls always use 760.
- 298 different states of the random generator give an open portal. Found by trying all 2^48.
- Level 0 had 98,489,436 candidates for the three biome scales together.

## Levels

A portal is open when the game uses exactly the right number of random rolls before it places the eyes. The levels say how easily a seed can reach that number. They only sort the work, nothing is thrown away between them.

- **Level 0:** the stronghold rooms and the known caves give exactly the right number. No mineshaft is in the way.
- **Level 1 and 2:** the number only fits if a mineshaft, a deleted room or an unusual cave changes it. Level 2 has the less likely cases.
- **Level 3:** the number should be impossible with the rooms, mineshafts, caves and water that are known. It could only fit if something unusual happens, for example a lake, a spring or a dungeon in a neighbour chunk. Very few open portals are expected here, so it was not searched.

In a test with 25,425 portal chunks of simulated worlds, 98.9% were level 0 and none was missed.

## Rule of the project

**No false negatives.** When a check could not decide, the seed stayed in and got a mark. That is why there are an unsure and a maybe list.
