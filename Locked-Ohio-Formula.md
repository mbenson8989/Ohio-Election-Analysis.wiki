# Locked Ohio Formula

> **\*2026 figures are UNOFFICIAL.** They come from the Ohio Secretary of State (SOS) "November 3, 2026 General Unofficial Canvass" file on liveresults.ohiosos.gov, downloaded Nov 19, 2026 11:53 AM CST. The SOS states results are unofficial until it certifies them; it has not. 2022 figures are the SOS official canvass. Governor race. **Ohio has no party registration:** the "registration" share on these pages is the Democratic **party-affiliation** share from the SOS voter files (affiliation = the party whose primary ballot a voter last took, R.C. 3513.19); the 2022 figure is reconstructed from SOS voter history ([details](https://github.com/mbenson8989/Ohio-Election-Analysis/wiki/Home#registration-data-source-and-caveat)). Votes are votes for the Democratic candidate, not a count of affiliated Democrats who voted. These pages measure a pattern; they make no claim about intent, fraud or cause.

## Contents

- [Statewide Fitted Equation (all 88 counties)](#statewide-fitted-equation-all-88-counties)
- [The equation](#the-equation)
- [How Ohio party affiliation is counted](#how-ohio-party-affiliation-is-counted)
- [Blank template](#blank-template)
- [Rules for using this formula](#rules-for-using-this-formula)
- [Worked example: Trumbull (ceiling county)](#worked-example-trumbull-ceiling-county)

## Statewide Fitted Equation (all 88 counties)

```
Ohio equation:   Delta-G = +12.86 + 0.51 x (Dem affiliation-share drop 2022 -> 2026, points)
Four decimals:   Delta-G = +12.8582 + 0.5143 x (Dem affiliation-share drop 2022 -> 2026, points)
```

| Item | Rounded | 4 decimals |
|---|---|---|
| Constant (intercept) | +12.86 | +12.8582 |
| Constant standard error | 0.39 | 0.3910 |
| Multiplier (slope) | 0.51 | 0.5143 |
| Multiplier standard error | 0.23 | 0.2261 |
| Multiplier 95% confidence interval | 0.06 to 0.96 | 0.0648 to 0.9639 |
| R² | 0.06 | 0.0567 |
| n (counties) | 88 | 88 |

Fitted by ordinary least squares across all 88 Ohio counties, each county weighted equally, using Ohio data only (no other state's numbers): 2022 to 2026\* governor race, ballots denominator, SOS Democratic party-affiliation share. The shift is Delta-G (G 2026 - G 2022); the registration-share drop is R 2022 - R 2026, in points. The fit was computed in the data build (scipy) and recomputed independently in verification Pass 2 (DuckDB regression functions); the two agree to at least 9 decimal places.

**What it means:** across Ohio's counties, each 1-point drop in Democratic affiliation share goes with about 0.51 points of extra Delta-G, starting from about +12.86 points when the share does not fall. The fit explains about 6% of the county-to-county differences in Delta-G; most of Ohio's shift is the constant that every county shares. (The line-11 residual below is Delta-G minus the drop, so the same fit written for the residual is residual = +12.86 - 0.49 x drop.)

**Worked example: Franklin** (largest county by population):

| Step | Calculation | Result |
|---|---|---|
| 1. R 2022 | 144,344 Democratic-affiliated / 879,228 registered x 100 | 16.4171 |
| 2. R 2026 | 142,857 / 906,080 x 100 | 15.7665 |
| 3. Affiliation-share drop | 16.4171 - 15.7665 | 0.6506 points |
| 4. Predicted Delta-G | +12.8582 + 0.5143 x 0.6506 | +13.1928 |
| 5. S 2022 and S 2026 | 242,332 / 430,020 x 100; 363,745\* / 511,532\* x 100 | 56.3537; 71.1089\* |
| 6. Actual Delta-G | (71.1089 - 15.7665) - (56.3537 - 16.4171) | +15.4059\* |
| 7. Difference from the fitted line | 15.4059 - 13.1928 (actual - predicted) | +2.2131\* |

Each step is computed from unrounded values, so redoing it with the 4-decimal figures shown can differ in the last digit. This difference from the fitted line is not the line-11 residual in the template below (Franklin: +14.76\*), which is Delta-G minus the affiliation-share drop. The line describes the county pattern; it does not prove anything.

## The equation

- **S** (Democratic vote share) = Democratic governor votes / total ballots cast x 100. Ballots cast is the SOS "Ballots Counted" column.
- **R** (Democratic affiliation share) = Democratic-affiliated voters / registered voters (SOS canvass) x 100
- **G** = S - R
- **Delta-G** = G(2026) - G(2022) = (S2026 - S2022) - (R2026 - R2022)
- **Reverse step (affiliation-loss subtraction):** residual = Delta-G - (R2022 - R2026) = S2026 - S2022
- **Solved backward, implied extra votes:** D2026 - (S2022 / 100) x ballots2026
- **Registration-scaled gap** (Nebraska "gap in votes" line): D2026 - D2022 x (DemAff2026 / DemAff2022)
- **Ohio constant (Ohio data only):** Delta-G = +12.86 + 0.51 x (R2022 - R2026); narrowed: +12.71 + 0.36 x drop
- **Forward-fit constants:** G = m x R/100 + b; 2022 m = 122.0, b = +3.70; 2026\* m = 213.5, b = +10.97

## How Ohio party affiliation is counted

Ohio voters do not pick a party when they register. A voter is affiliated with the party whose primary ballot they voted in the current year or the two preceding calendar years (R.C. 3513.19); issues-only primary ballots do not count. 2026 uses the SOS voter-file PARTY_AFFILIATION field; 2022 applies the same rule to SOS voter history, calibrated for voters removed since 2022. Full detail: [Home](https://github.com/mbenson8989/Ohio-Election-Analysis/wiki/Home#registration-data-source-and-caveat).

## Blank template

| Line | Item | 2022 | 2026\* |
|---|---|---|---|
| 1 | Democratic governor votes | ______ | ______ |
| 2 | Total ballots cast (SOS "Ballots Counted") | ______ | ______ |
| 3 | S = line 1 / line 2 x 100 | ______ | ______ |
| 4 | Democratic-affiliated voters | ______ | ______ |
| 5 | Registered voters (SOS canvass) | ______ | ______ |
| 6 | R = line 4 / line 5 x 100 | ______ | ______ |
| 7 | G = line 3 - line 6 | ______ | ______ |
| 8 | Delta-G = G 2026 - G 2022 |  | ______ |
| 9 | Affiliation-share change = R 2026 - R 2022 |  | ______ |
| 10 | Did Democratic affiliation fall? (line 4: 2026 < 2022) |  | Yes / No |
| 11 | If yes: residual = line 8 - (line 6 2022 - line 6 2026) |  | ______ |
| 12 | Implied extra votes = line 1 (2026) - line 3 (2022) / 100 x line 2 (2026) |  | ______ |
| 13 | Registration-scaled gap = line 1 (2026) - line 1 (2022) x (line 4 2026 / line 4 2022) |  | ______ |
| 14 | Over-ballot check: Democratic + Republican votes > line 2? | Yes / No | Yes / No |

## Rules for using this formula

1. **If a county lost Democratic affiliation, run the residual step** (line 11) and solve backward (line 12). In Ohio 79 of 88 counties lost Democratic-affiliated voters. The 9 **non-loss counties** (Butler, Lorain, Delaware, Medina, Fairfield, Richland, Miami, Madison, Jackson) get raw numbers only.
2. **The starting point is different in every state.** Ohio's statewide Delta-G is +15.89\* and its county median +12.94\*. Compare Ohio counties with Ohio's own range, not another state's.
3. **Always pull out the ceiling and floor counties.** Ceiling: Trumbull, Mahoning, Ottawa, Cuyahoga, Seneca. Floor (most Republican baseline): Holmes, Highland, Auglaize, Adams, Jackson. See [Floor and Ceiling](https://github.com/mbenson8989/Ohio-Election-Analysis/wiki/Floor-and-Ceiling).
4. **Check the denominator.** Run line 14 for every county; Wyandot fails it in 2026\*.

## Worked example: Trumbull (ceiling county)

| Line | Item | 2022 | 2026\* |
|---|---|---|---|
| 1 | Democratic governor votes | 24,163 | 38,197\* |
| 2 | Total ballots cast | 73,878 | 75,531\* |
| 3 | S | 32.71 | 50.57\* |
| 4 | Democratic-affiliated voters | 26,554 | 20,173 |
| 5 | Registered voters | 136,464 | 131,521 |
| 6 | R | 19.46 | 15.34 |
| 7 | G | +13.25 | +35.23\* |
| 8 | Delta-G |  | +21.98\* |
| 9 | Affiliation-share change |  | -4.12 |
| 10 | Affiliation fell? |  | Yes |
| 11 | Residual |  | +17.86\* |
| 12 | Implied extra votes |  | +13,493\* |
| 13 | Registration-scaled gap |  | +19,840\* |
| 14 | Over-ballot? | No | No |

---
**Related:** [Home](https://github.com/mbenson8989/Ohio-Election-Analysis/wiki/Home) · [Reverse Math](https://github.com/mbenson8989/Ohio-Election-Analysis/wiki/Reverse-Math) · [Floor and Ceiling](https://github.com/mbenson8989/Ohio-Election-Analysis/wiki/Floor-and-Ceiling) · [Graphs](https://github.com/mbenson8989/Ohio-Election-Analysis/wiki/Graphs) · [Ohio County PDF Information](https://github.com/mbenson8989/Ohio-Election-Analysis/wiki/Ohio-County-PDF-Information) · [Cedar County Audit (Nebraska)](https://github.com/mbenson8989/Nebraska-Election-Analysis-/wiki/Cedar-Audit)
