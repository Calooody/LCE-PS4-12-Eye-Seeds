# Known gaps

What is missing or not certain. If you want to continue this project, start here.

## The lists

- **Not every seed was simulated completely.** About 86 % of the main list opened every time in a test of 360 random seeds, 12 % sometimes, 2 % never. The seeds are not sorted by this yet.
- The main list only looks at water that is part of the terrain. Springs and lakes of neighbour chunks can still close a portal.
- Some seeds have a warm ocean near the spawn and may corrupt themselves. They are not marked.

## Not searched

| What | Why |
|---|---|
| Seeds that open only from certain directions | The first check looked at too few chunks and has to be done again. In one sample of closed seeds about 1 % opened that way |
| Corrupted worlds | Three more strongholds per seed. Probably as many open portals as in the normal lists, for each of the three |
| Level 3 | Weeks of work for very few seeds |
| More than 6,000 rolls before the eyes | Extremely rare |
| Villages changed by an ocean or mountain | The lower 48 bits of the seed can't show them, so they need another search |
| Village and spring in the same place | The village check does not know springs |

## Not simulated

Temples, ruins, shipwrecks, outposts and mansions close to the portal are not part of all checks.

## Open questions

- How exactly filling and building chunks overlap on a real console. The number 1.2 to 1.4 comes from ten worlds.
- `-3197353226585123080` (Small), portal at -21 29 -40. An early model said it opens when you first go to x -200 z 400 and then to the portal. In the game it stayed closed with 3 eyes, at x z: -22 -42, -20 -42 and -23 -41. A better model says only 4 of 32 directions open it. Nobody has seen it open yet.
