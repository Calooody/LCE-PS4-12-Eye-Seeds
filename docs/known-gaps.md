# Known gaps

What is missing or not certain. If you want to continue this project, start here.

## The lists

- **Not every seed was simulated completely.** In a test of 343 random seeds from the main list 89% opened every time, 10% sometimes and 1% never. The seeds are not sorted by this.
- **The village lists** are much less certain: 167 of their seeds were open in about 28% of the tries, 56 never opened.
- Springs and lakes of neighbour chunks can still close a portal of the main list.
- Some seeds have a warm ocean near the spawn and may corrupt themselves. They are not marked.

## Not searched

| What | How much |
|---|---|
| Lakes and springs for level 2 | In a test 37 of 24,000 rejected candidates opened this way in one loading order. That would be very roughly 1.9 million more seeds for the maybe lists |
| Candidates of level 1 and 2 that only a late lake or spring can explain | About 340 million candidates, not checked. For level 1 that is about 8% of its candidates |
| A room deleted in a way the lake check does not know | Very rare: none of 3,447 such level 0 candidates opened in 4 loading orders. Not listed for level 1 and 2 |
| Seeds that open only from certain directions | Partly in the unsure and maybe lists. The rest needs a check with a wider area and more directions |
| A neighbour chunk changes a single block in a room wall, for example with a mushroom or a dungeon | Rare: 2 of 39,535 rejected candidates in a test. |
| Chain reactions over several chunks | Rare: 1 of 24,000 rejected level 2 candidates in a test. Example: `-1476372173297425` (Medium). Water deletes rooms in one chunk, that changes the random numbers of the next chunk, and a new spring there deletes another room. It opened in 1 of 4 test orders, but in none of 32 simulated straight ways to the portal |
| Level 3 | Very few seeds for a lot of work |
| More than 6,000 rolls before the eyes | Extremely rare |
| Villages changed by an ocean or mountain | About 6% of all village seeds. The lower 48 bits of the seed can't show them, so they need another search |
| Level 2 of the village seeds | Not measured |
| Village together with a spring, lake or dungeon | Not measured |

## Corruption lists

The [corruption lists](corruption-seeds.md) cover level 0 and 1 to 5,000 rolls before the eyes. Not searched:

| What | How much |
|---|---|
| Levels 1 and 2 (rare caves and mineshafts) | About 2% more seeds |
| Villages in the way | Not measured |
| A lake or spring of a neighbour chunk that deletes a room | In a test 4 of 315 rejected strongholds opened this way in some loading orders |
| More than 5,000 rolls before the eyes | For level 0 probably none |
| Level 3 | Not measured |

Seeds with their own warm ocean near the spawn are not marked.

## Not simulated

Temples, ruins, shipwrecks, outposts and mansions don't change the eyes themselves, because they are built after the stronghold. But one in a neighbour chunk can move the lakes and springs there, and that water can delete a stronghold room. This rare case is not part of all checks.

## Open questions

- How exactly filling and building chunks overlap on a real console. The number 1.2 to 1.4 comes from ten worlds.
- `-3197353226585123080` (Small), portal at -21 29 -40. An early model said it opens when you first go to x -200 z 400 and then to the portal. In the game it stayed closed with 3 eyes, at x z: -22 -42, -20 -42 and -23 -41. A better model says only 4 of 32 directions open it. Nobody has seen it open yet. It is in the maybe list.
