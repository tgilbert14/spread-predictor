_Generated file: written by scripts/refresh.R on 2026-12-09. Do not edit by hand; it is rewritten on every refresh._

# What we have learned about the playoff committee

Season 2026. The weights below start from what earlier committees did and are pulled toward this season's emphasis by its rankings (6 so far). The lessons come from this season's rankings alone.

## What it has done this season

- **A loss costs about 4 places.** 33 ranked teams have lost between rankings. The biggest fall: Kentucky, from No. 16 to unranked in week 13. 10 dropped out of the 25.
- **A close loss to a top team can cost nothing.** Arizona lost to No. 2 Utah by 1 and went from No. 23 to No. 19 in week 12.
- **Teams that do not lose move up about 1 place on average, mostly into gaps left by teams that lost.** The biggest climb without a loss: Oregon, from No. 23 to No. 16 in week 11.
- **A No. 1 that wins has stayed No. 1.** Georgia won and kept the top spot in week 12. Miami lost as No. 1 and fell to No. 7.
- **An unbeaten record does not settle it.** In week 15, unbeaten Utah is No. 2, behind 1 team with a loss, including Georgia.
- **Looking strong is not enough without the record.** We rate Ohio State No. 3 on who would win. With 4 losses, the committee has it No. 20 in week 15.
- **Head-to-head does not always decide it.** In week 15, No. 4 Wake Forest is ahead of No. 7 Miami, which beat it.
- **Most ranked teams move 1 place or fewer from one ranking to the next.** Of the teams ranked in back-to-back rankings, 59 of 115 did. In week 15, Georgia, Utah and BYU kept the exact same spot.

## The weights behind the prediction

A positive weight moves a team up. They are in each input's own units, so sizes do not compare directly.

### Week to week (once the committee has ranked)

Learned from 5 rankings.

| Input | Weight |
|---|---|
| total losses | -1.273 |
| strength of record | +0.657 |
| how strong the team looks | +0.089 |
| playing in a power conference | +2.620 |
| its place in the last ranking | +0.478 |
| being ranked last time at all | +1.960 |
| losing since the last ranking | -1.272 |
| the quality of its wins since the last ranking | +3.376 |
| being No. 1 last time and not losing since | +2.037 |
| winning its conference title game | -0.631 |
| wins over teams in the last ranking | +0.486 |

### From resumes alone (before its first ranking)

Learned from 6 rankings.

| Input | Weight |
|---|---|
| total losses | -1.255 |
| strength of record | +2.259 |
| how strong the team looks | +0.206 |
| playing in a power conference | +3.470 |

## Rules applied after the scores

- **Head-to-head in small groups.** A team goes above one it beat when both are within 3 places of each other and their scores are within 2.
- **Winners stay close to where they were.** A ranked team that played and won since the last ranking drops at most 1 place. A team on a bye can still drop.

## How our predictions have done

| Week | Places off | Exactly right | Their 25 | Their top 12 | Made |
|---|---|---|---|---|---|
| 10 | 2.6 | 2 | 22 of 25 | 10 of 12 | after the release |
| 11 | 1.8 | 4 | 24 of 25 | 11 of 12 | after the release |
| 12 | 1.6 | 6 | 23 of 25 | 12 of 12 | after the release |
| 13 | 1.2 | 9 | 23 of 25 | 12 of 12 | before the release |
| 14 | 0.8 | 13 | 24 of 25 | 12 of 12 | before the release |
| 15 | 1.0 | 10 | 25 of 25 | 12 of 12 | before the release |

**Week 10, biggest misses:** Texas (we said 14, they said 7); South Carolina (we said 27, they said 21); Oregon (we said 29, they said 23).

**Week 11, biggest misses:** South Carolina (we said 22, they said 17); Ole Miss (we said 14, they said 19); Indiana (we said 5, they said 9).

**Week 12, biggest misses:** Arizona (we said 27, they said 19); Oklahoma (we said 28, they said 22); Ole Miss (we said 20, they said 25).

**Week 13, biggest misses:** Washington (we said 29, they said 24); Texas Tech (we said 8, they said 11); Missouri (we said 26, they said 23).

**Week 14, biggest misses:** Wisconsin (we said 29, they said 25); Oregon (we said 20, they said 17); Washington (we said 19, they said 22).

**Week 15, biggest misses:** Miami (we said 10, they said 7); UCLA (we said 18, they said 15); Florida (we said 16, they said 19).

