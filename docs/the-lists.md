# The lists

There are 12 files, one per list and biome scale, and 3 more for [Main with spawns](#main-with-spawns). Each line is `seed,x,y,z,rule`. The `rule` says why the seed is in its list.

## Main

| Rule | Meaning | Small | Medium | Large |
|---|---|---:|---:|---:|
| `usually-open` | The simple count opens it. **Not a promise** | 24,021,705 | 24,092,891 | 24,212,006 |

343 random seeds were simulated with many loading orders: 304 always open, 35 sometimes, 4 never. On average open in about 96% of the tries.

### Main with spawns

The same seeds in the same order as Main, with 3 more columns: `spawnx,spawnz,distance`.

Example from the Small list: `-7778321126543051295,45,29,-59,usually-open,-132,256,361.3`. The spawn point is x -132, z 256, about 361 blocks from the portal.

The spawn points are calculated, not tested in the game. Trees and lakes can move a spawn point, so 637,579 worlds were checked for that, and 4,876 spawn points changed. Temples, shipwrecks and some other buildings were not checked.

## Maybe

| Rule | Meaning | Small | Medium | Large |
|---|---|---:|---:|---:|
| `lake` | Opens if a lake is made in the right order | 165,649 | 152,299 | 143,145 |
| `spring` | Opens if water or lava from a spring deletes or changes the right part | 40,367,782 | 40,423,001 | 40,474,827 |
| `many-cases` | So many possible cases that they were not all tried | 1,424,086 | 1,745,908 | 2,197,245 |
| `lake-other` | A lake has another effect that could fit | 62,444 | 53,527 | 44,111 |
| `very-unlikely` | A fitting case exists, but it is very unlikely | 1,153,039 | 1,141,491 | 1,153,045 |
| **Total** | | **43,173,000** | **43,516,226** | **44,012,373** |

Most of these portals are closed. 136 random `lake` and `spring` seeds near the spawn were simulated in 25 worlds each:

| Result | Seeds |
|---|---:|
| Always open | 1 (about 1%) |
| Sometimes open | 20 (about 15%) |
| Never open | 115 (about 85%) |

Seeds far from the spawn and the other three rules were not measured.

## Unsure

| Rule | Meaning | Small | Medium | Large |
|---|---|---:|---:|---:|
| `portal-chunk-first` | Opens if the portal's chunk loads before water deletes a nearby room | 588,899 | 540,750 | 520,721 |
| `water-removes-room` | Opens only if water deletes a room before the portal's chunk loads | 609,032 | 557,822 | 534,586 |
| `village-portal-chunk-first` | Like `portal-chunk-first`, with a village in the way | 26,876 | 28,307 | 28,289 |
| `village-water` | Like `water-removes-room`, with a village in the way | 13,870 | 9,566 | 8,064 |
| `not-confirmed` | An early check said open, a better one could not confirm it | 4,140 | 5,810 | 7,253 |
| `iceberg-nearby` | An iceberg may change the count | 3,696,275 | 3,553,788 | 3,587,360 |
| `mineshaft-nearby` | A mineshaft may change the count | 597,124 | 583,949 | 588,918 |
| `village-decoration` | Opens only if the decoration of the village uses a fitting number of rolls | 4,618,252 | 4,979,096 | 5,529,025 |
| `village-iceberg` | A village and an iceberg | 20,211 | 12,243 | 9,470 |
| `village-mineshaft` | A village and a mineshaft | 7,969,544 | 7,668,031 | 8,194,455 |
| `village-building-near` | A village building close to the portal may change the count | 44,615 | 34,334 | 32,923 |
| `village-plants-few` | Plants of the village may change the count, few possible cases | 7,298,646 | 7,572,310 | 8,257,933 |
| `village-plants-many` | The same with many possible cases | 5,136,959 | 5,150,353 | 5,667,540 |
| **Total** | | **30,624,443** | **30,696,359** | **32,966,537** |

### How often they open

600 random seeds of each rule were simulated, from 32 directions, or in 25 different worlds if the portal is near the spawn.

| Rule | Always | Sometimes | Never | Average open tries |
|---|---:|---:|---:|---:|
| `portal-chunk-first` | 7% | 82% | 11% | 44% |
| `water-removes-room` | 1% | 75% | 24% | 37% |
| `village-portal-chunk-first` | 0.3% | 52% | 48% | 8% |
| `village-water` | 0% | 11% | 89% | 3% |
| `village-plants-few` | 0% | 5% | 95% | 0.8% |
| `village-decoration` | 0.5% | 4% | 96% | 2% |
| `mineshaft-nearby` | 0% | 2% | 98% | 0.8% |
| `village-plants-many` | 0.2% | 2% | 98% | 0.3% |
| `not-confirmed` | 0% | 0.6% | 99.4% | 0.2% |
| `iceberg-nearby` | 0% | 0.2% | 99.8% | less than 0.1% |
| `village-iceberg` | 0% | 0.2% | 99.8% | less than 0.1% |
| `village-building-near` | 0% | 0.2% | 99.8% | 0.1% |
| `village-mineshaft` | 0% | 0% | 100% (0 of 600 opened) | 0% |

**The first two rules are the best ones here.** About 83% of their seeds open from at least one direction. It is not known for each seed which directions work.

Simulated, not tested in the game. The numbers for the rarest rules are rough, because only a few seeds opened.

## Villages

| Rule | Meaning | Small | Medium | Large |
|---|---|---:|---:|---:|
| `village` | A village is in the way and the count still fits | 936,572 | 909,299 | 1,011,692 |

167 random seeds were simulated: 16 always open, 95 sometimes, 56 never. On average open in about 28% of the tries.
