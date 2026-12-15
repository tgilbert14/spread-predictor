_Generated file: written by scripts/disagreement.R on 2026-12-15. Do not edit by hand; rerun the script._

# When a model and the sportsbooks disagree, which side covers?

This is a record of what happened in past games. It is not betting advice.

## How to read it

Say a model has Utah by 4.5 at Arizona and the sportsbook has Utah by 2.5. The gap is 2 points.
The model's side is Utah giving 2.5. The sportsbook's side is Arizona getting 2.5.
Each table counts how often the sportsbook's side covered in games with a gap that size.

- **Games.** 6,265 FBS games with a closing line, 2018, 2019 and 2021 to 2025 and 2026. Each game is predicted by a model fitted without that game's season (the 2026 season by a fit on the earlier ones), so no number here has seen the result.
- **Closing line.** The median spread across sportsbooks.
- **Break-even.** At the usual price of -110 you need to win 52.4% to break even. "Return per $100" is the average profit or loss per $100 risked at that price.
- **95% interval.** The range the true rate plausibly sits in, given the number of games. If it includes 50%, the result is not distinguishable from a coin flip.
- **Pushes** (the result lands exactly on the line) are left out of the percentages.

## The short answer

When our testable model and the closing line were 3 or more points apart, the sportsbook's side covered 50.7% of the time (2,574 games, 95% interval 48.8% to 52.7%). That is below the 52.4% needed to break even at -110.

## 1. Each model against the closing line

| Model | Gap (points) | Games | Book side W-L-push | Book side covers | 95% interval | Model side covers | Book side return per $100 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Elo and Power average (our testable model) | 2 or more | 3,667 | 1839-1772-56 | 50.9% | 49.3% to 52.6% | 49.1% | -2.8 |
| Elo and Power average (our testable model) | 3 or more | 2,574 | 1285-1248-41 | 50.7% | 48.8% to 52.7% | 49.3% | -3.2 |
| Elo and Power average (our testable model) | 4 or more | 1,753 | 882-843-28 | 51.1% | 48.8% to 53.5% | 48.9% | -2.4 |
| Elo and Power average (our testable model) | 5 or more | 1,166 | 598-547-21 | 52.2% | 49.3% to 55.1% | 47.8% | -0.3 |
| Elo and Power average (our testable model) | 7 or more |   448 | 226-214-8 | 51.4% | 46.7% to 56.0% | 48.6% | -1.9 |
| Elo and Power average (our testable model) | 10 or more |    99 | 56-42-1 | 57.1% | 47.3% to 66.5% | 42.9% | +9.1 |
| Elo | 2 or more | 4,076 | 2021-1992-63 | 50.4% | 48.8% to 51.9% | 49.6% | -3.9 |
| Elo | 3 or more | 3,126 | 1548-1531-47 | 50.3% | 48.5% to 52.0% | 49.7% | -4.0 |
| Elo | 4 or more | 2,325 | 1146-1142-37 | 50.1% | 48.0% to 52.1% | 49.9% | -4.4 |
| Elo | 5 or more | 1,672 | 849-797-26 | 51.6% | 49.2% to 54.0% | 48.4% | -1.5 |
| Elo | 7 or more |   806 | 406-385-15 | 51.3% | 47.8% to 54.8% | 48.7% | -2.0 |
| Elo | 10 or more |   231 | 116-109-6 | 51.6% | 45.1% to 58.0% | 48.4% | -1.6 |
| Power | 2 or more | 3,906 | 1958-1883-65 | 51.0% | 49.4% to 52.6% | 49.0% | -2.7 |
| Power | 3 or more | 2,897 | 1443-1402-52 | 50.7% | 48.9% to 52.6% | 49.3% | -3.2 |
| Power | 4 or more | 2,058 | 1033-990-35 | 51.1% | 48.9% to 53.2% | 48.9% | -2.5 |
| Power | 5 or more | 1,466 | 736-706-24 | 51.0% | 48.5% to 53.6% | 49.0% | -2.6 |
| Power | 7 or more |   678 | 358-310-10 | 53.6% | 49.8% to 57.3% | 46.4% | +2.3 |
| Power | 10 or more |   213 | 105-103-5 | 50.5% | 43.7% to 57.2% | 49.5% | -3.6 |

## 2. The same games in separate bands (our testable model)

Section 1 counts every game at or past each gap. This table splits them so each game is in one row.

| Gap band (points) | Games | Book side W-L-push | Book side covers | 95% interval | Model side covers | Book side return per $100 |
| --- | --- | --- | --- | --- | --- | --- |
| Under 1 | 1,362 | 684-646-32 | 51.4% | 48.7% to 54.1% | 48.6% | -1.8 |
| 1 to 2 | 1,236 | 590-626-20 | 48.5% | 45.7% to 51.3% | 51.5% | -7.4 |
| 2 to 3 | 1,093 | 554-524-15 | 51.4% | 48.4% to 54.4% | 48.6% | -1.9 |
| 3 to 4 |   821 | 403-405-13 | 49.9% | 46.4% to 53.3% | 50.1% | -4.8 |
| 4 to 5 |   587 | 284-296-7 | 49.0% | 44.9% to 53.0% | 51.0% | -6.5 |
| 5 to 7 |   718 | 372-333-13 | 52.8% | 49.1% to 56.4% | 47.2% | +0.7 |
| 7 or more |   448 | 226-214-8 | 51.4% | 46.7% to 56.0% | 48.6% | -1.9 |

## 3. Against each sportsbook's own closing line (our testable model)

| Sportsbook (seasons) | Gap (points) | Games | Book side W-L-push | Book side covers | 95% interval | Model side covers | Book side return per $100 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| DraftKings (2023 to 2026) | 2 or more | 1,739 | 858-851-30 | 50.2% | 47.8% to 52.6% | 49.8% | -4.2 |
| DraftKings (2023 to 2026) | 3 or more | 1,221 | 602-595-24 | 50.3% | 47.5% to 53.1% | 49.7% | -4.0 |
| DraftKings (2023 to 2026) | 4 or more |   817 | 394-405-18 | 49.3% | 45.9% to 52.8% | 50.7% | -5.9 |
| DraftKings (2023 to 2026) | 5 or more |   537 | 262-262-13 | 50.0% | 45.7% to 54.3% | 50.0% | -4.5 |
| Bovada (2019 to 2026) | 2 or more | 2,931 | 1458-1414-59 | 50.8% | 48.9% to 52.6% | 49.2% | -3.1 |
| Bovada (2019 to 2026) | 3 or more | 2,080 | 1032-1006-42 | 50.6% | 48.5% to 52.8% | 49.4% | -3.3 |
| Bovada (2019 to 2026) | 4 or more | 1,424 | 722-671-31 | 51.8% | 49.2% to 54.4% | 48.2% | -1.1 |
| Bovada (2019 to 2026) | 5 or more |   953 | 491-443-19 | 52.6% | 49.4% to 55.8% | 47.4% | +0.4 |
| ESPN Bet (2023 to 2025) | 2 or more | 1,063 | 549-514-0 | 51.6% | 48.6% to 54.6% | 48.4% | -1.4 |
| ESPN Bet (2023 to 2025) | 3 or more |   736 | 375-361-0 | 51.0% | 47.3% to 54.5% | 49.0% | -2.7 |
| ESPN Bet (2023 to 2025) | 4 or more |   507 | 254-253-0 | 50.1% | 45.8% to 54.4% | 49.9% | -4.4 |
| ESPN Bet (2023 to 2025) | 5 or more |   332 | 168-164-0 | 50.6% | 45.2% to 55.9% | 49.4% | -3.4 |

## 4. Each model against the opening line

The opening line is the first number a book posted, usually early in the week. Here the bet is graded against that opening number, as if it were placed then. Openers are in the data from 2021 (Bovada), 2023 (DraftKings) and 2024 (ESPN Bet): 4,701 games.

| Model | Gap (points) | Games | Book side W-L-push | Book side covers | 95% interval | Model side covers | Book side return per $100 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Elo and Power average (our testable model) | 2 or more | 2,594 | 1257-1303-34 | 49.1% | 47.2% to 51.0% | 50.9% | -6.3 |
| Elo and Power average (our testable model) | 3 or more | 1,848 | 908-921-19 | 49.6% | 47.4% to 51.9% | 50.4% | -5.2 |
| Elo and Power average (our testable model) | 4 or more | 1,220 | 582-625-13 | 48.2% | 45.4% to 51.0% | 51.8% | -7.9 |
| Elo and Power average (our testable model) | 5 or more |   795 | 379-407-9 | 48.2% | 44.7% to 51.7% | 51.8% | -7.9 |
| Elo | 2 or more | 3,011 | 1466-1508-37 | 49.3% | 47.5% to 51.1% | 50.7% | -5.9 |
| Elo | 3 or more | 2,256 | 1097-1127-32 | 49.3% | 47.3% to 51.4% | 50.7% | -5.8 |
| Elo | 4 or more | 1,624 | 789-814-21 | 49.2% | 46.8% to 51.7% | 50.8% | -6.0 |
| Elo | 5 or more | 1,165 | 572-582-11 | 49.6% | 46.7% to 52.4% | 50.4% | -5.4 |
| Power | 2 or more | 2,807 | 1385-1377-45 | 50.1% | 48.3% to 52.0% | 49.9% | -4.3 |
| Power | 3 or more | 2,069 | 1003-1030-36 | 49.3% | 47.2% to 51.5% | 50.7% | -5.8 |
| Power | 4 or more | 1,497 | 730-743-24 | 49.6% | 47.0% to 52.1% | 50.4% | -5.4 |
| Power | 5 or more | 1,056 | 514-525-17 | 49.5% | 46.4% to 52.5% | 50.5% | -5.6 |

## 5. Does the line move toward the model?

If a model knows something the opening line does not, the line should drift toward the model by kickoff.

| Gap from the opening line (points) | Games | Lines that moved toward the model, of those that moved | Average move toward the model (points) |
| --- | --- | --- | --- |
| 2 or more | 2,594 | 59.3% | +0.44 |
| 3 or more | 1,848 | 60.9% | +0.52 |
| 4 or more | 1,220 | 61.1% | +0.61 |
| 5 or more |   795 | 63.8% | +0.76 |

## 6. Gaps of 3 or more, sliced (our testable model, closing line)

| Slice | Games | Book side W-L-push | Book side covers | 95% interval | Model side covers | Book side return per $100 |
| --- | --- | --- | --- | --- | --- | --- |
| All games | 2,574 | 1285-1248-41 | 50.7% | 48.8% to 52.7% | 49.3% | -3.2 |
| Weeks 1 to 4 |   808 | 406-389-13 | 51.1% | 47.6% to 54.5% | 48.9% | -2.5 |
| Week 5 on, and bowls | 1,766 | 879-859-28 | 50.6% | 48.2% to 52.9% | 49.4% | -3.4 |
| Model likes the favorite more than the book does |   770 | 386-372-12 | 50.9% | 47.4% to 54.5% | 49.1% | -2.8 |
| Model likes the underdog more than the book does | 1,804 | 899-876-29 | 50.6% | 48.3% to 53.0% | 49.4% | -3.3 |
| Model likes the home team more | 1,319 | 643-651-25 | 49.7% | 47.0% to 52.4% | 50.3% | -5.1 |
| Model likes the away team more | 1,255 | 642-597-16 | 51.8% | 49.0% to 54.6% | 48.2% | -1.1 |
| Elo and Power both 3 or more off, same side | 1,396 | 709-666-21 | 51.6% | 48.9% to 54.2% | 48.4% | -1.6 |
| 2018 |   303 | 154-145-4 | 51.5% | 45.9% to 57.1% | 48.5% | -1.7 |
| 2019 |   347 | 175-167-5 | 51.2% | 45.9% to 56.4% | 48.8% | -2.3 |
| 2021 |   305 | 153-147-5 | 51.0% | 45.4% to 56.6% | 49.0% | -2.6 |
| 2022 |   326 | 151-171-4 | 46.9% | 41.5% to 52.3% | 53.1% | -10.5 |
| 2023 |   332 | 173-153-6 | 53.1% | 47.6% to 58.4% | 46.9% | +1.3 |
| 2024 |   337 | 160-170-7 | 48.5% | 43.1% to 53.9% | 51.5% | -7.4 |
| 2025 |   307 | 167-134-6 | 55.5% | 49.8% to 61.0% | 44.5% | +5.9 |
| 2026 |   317 | 152-161-4 | 48.6% | 43.1% to 54.1% | 51.4% | -7.3 |

## 7. All five systems, from the predictions saved each week

SP+, FPI and SRS cannot be tested on past seasons: the only past ratings available are end-of-season ones, which already include the results. So they are graded from the predictions the app saves every week before kickoff, against the line saved with them. This table grows through the season.

213 games played so far, out of 213 saved. With this few games every row is noise.

| Model | Gap (points) | Games | Book side W-L-push | Book side covers | 95% interval | Model side covers | Book side return per $100 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Five-system blend (the app's number) | 2 or more |  88 | 44-41-3 | 51.8% | 41.3% to 62.1% | 48.2% | -1.2 |
| Five-system blend (the app's number) | 3 or more |  43 | 22-20-1 | 52.4% | 37.7% to 66.6% | 47.6% | +0.0 |
| Five-system blend (the app's number) | 4 or more |  20 | 11-8-1 | 57.9% | 36.3% to 76.9% | 42.1% | +10.5 |
| Five-system blend (the app's number) | 5 or more |   8 | 3-5-0 | 37.5% | 13.7% to 69.4% | 62.5% | -28.4 |
| SP+ | 2 or more | 124 | 59-61-4 | 49.2% | 40.4% to 58.0% | 50.8% | -6.1 |
| SP+ | 3 or more |  90 | 44-44-2 | 50.0% | 39.8% to 60.2% | 50.0% | -4.5 |
| SP+ | 4 or more |  64 | 36-26-2 | 58.1% | 45.7% to 69.5% | 41.9% | +10.9 |
| SP+ | 5 or more |  43 | 25-17-1 | 59.5% | 44.5% to 73.0% | 40.5% | +13.6 |
| FPI | 2 or more |  87 | 44-40-3 | 52.4% | 41.8% to 62.7% | 47.6% | +0.0 |
| FPI | 3 or more |  51 | 30-21-0 | 58.8% | 45.2% to 71.2% | 41.2% | +12.3 |
| FPI | 4 or more |  22 | 12-10-0 | 54.5% | 34.7% to 73.1% | 45.5% | +4.1 |
| FPI | 5 or more |  14 | 7-7-0 | 50.0% | 26.8% to 73.2% | 50.0% | -4.5 |
| SRS | 2 or more | 117 | 62-50-5 | 55.4% | 46.1% to 64.2% | 44.6% | +5.7 |
| SRS | 3 or more |  79 | 39-38-2 | 50.6% | 39.7% to 61.5% | 49.4% | -3.3 |
| SRS | 4 or more |  43 | 23-20-0 | 53.5% | 38.9% to 67.5% | 46.5% | +2.1 |
| SRS | 5 or more |  27 | 14-13-0 | 51.9% | 34.0% to 69.3% | 48.1% | -1.0 |
| Elo | 2 or more | 124 | 57-62-5 | 47.9% | 39.1% to 56.8% | 52.1% | -8.6 |
| Elo | 3 or more |  89 | 38-47-4 | 44.7% | 34.6% to 55.3% | 55.3% | -14.7 |
| Elo | 4 or more |  60 | 26-33-1 | 44.1% | 32.2% to 56.7% | 55.9% | -15.9 |
| Elo | 5 or more |  42 | 16-25-1 | 39.0% | 25.7% to 54.3% | 61.0% | -25.5 |
| Power | 2 or more | 102 | 60-38-4 | 61.2% | 51.3% to 70.3% | 38.8% | +16.9 |
| Power | 3 or more |  59 | 34-22-3 | 60.7% | 47.6% to 72.4% | 39.3% | +15.9 |
| Power | 4 or more |  38 | 19-16-3 | 54.3% | 38.2% to 69.5% | 45.7% | +3.6 |
| Power | 5 or more |  24 | 13-10-1 | 56.5% | 36.8% to 74.4% | 43.5% | +7.9 |
