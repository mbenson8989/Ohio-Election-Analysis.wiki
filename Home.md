# Ohio 2022 vs 2026 Governor Race: Delta-G Method

**Version 1, built Nov 19 2026 12:50 PM CST**

> **\*2026 figures are UNOFFICIAL.** They come from the Ohio Secretary of State (SOS) "November 3, 2026 General Unofficial Canvass" file on liveresults.ohiosos.gov, downloaded Nov 19, 2026 11:53 AM CST. The SOS states results are unofficial until it certifies them; it has not. 2022 figures are the SOS official canvass. Governor race. **Ohio has no party registration:** the "registration" share on these pages is the Democratic **party-affiliation** share from the SOS voter files (affiliation = the party whose primary ballot a voter last took, R.C. 3513.19); the 2022 figure is reconstructed from SOS voter history ([details](https://github.com/mbenson8989/Ohio-Election-Analysis/wiki/Home#registration-data-source-and-caveat)). Votes are votes for the Democratic candidate, not a count of affiliated Democrats who voted. These pages measure a pattern; they make no claim about intent, fraud or cause.

Method developed by Morissa Benson (CD3 Vice Chair, Nebraska GOP). It began with her [Cedar County Audit](https://github.com/mbenson8989/Nebraska-Election-Analysis-/wiki/Cedar-Audit) on the [Nebraska Election Analysis wiki](https://github.com/mbenson8989/Nebraska-Election-Analysis-/wiki): a small county where Democratic governor votes rose while Democratic registration fell. This wiki applies the same county-by-county arithmetic to all 88 Ohio counties using Ohio Secretary of State data only. The Ohio constant is computed from Ohio data only; no other state's constant is reused.

## Contents

- [Pages](#pages)
- [Statewide at a glance](#statewide-at-a-glance)
- [Key findings](#key-findings)
- [Registration data source and caveat](#registration-data-source-and-caveat)
- [Verification](#verification)
- [Sources](#sources)

## Pages

1. [Cedar County Audit](https://github.com/mbenson8989/Nebraska-Election-Analysis-/wiki/Cedar-Audit) (Nebraska wiki): where the method began
2. [Reverse Math](https://github.com/mbenson8989/Ohio-Election-Analysis/wiki/Reverse-Math): statewide, the reverse-factoring step, the Ohio constant, regional constants, then all 88 counties (largest to smallest population)
3. [Locked Ohio Formula](https://github.com/mbenson8989/Ohio-Election-Analysis/wiki/Locked-Ohio-Formula): the equation, how Ohio party affiliation is counted, a blank fill-in template and a worked example
4. [Floor and Ceiling](https://github.com/mbenson8989/Ohio-Election-Analysis/wiki/Floor-and-Ceiling): floor and ceiling counties, the Texas-style over-ballot check, counties to narrow out
5. [Graphs](https://github.com/mbenson8989/Ohio-Election-Analysis/wiki/Graphs): slope chart, stacked bars, Delta-G by population, constant scatter, forward fits, ceiling/floor bars, over-ballot check, control cycle
6. [Ohio County PDF Information](https://github.com/mbenson8989/Ohio-Election-Analysis/wiki/Ohio-County-PDF-Information): downloadable 88-county PDF table (Democratic affiliation, Democratic governor votes and total ballots, 2022 vs 2026\*) and what each column means

## Statewide at a glance

| Measure | 2022 (official) | 2026\* (unofficial) | Change |
|---|---|---|---|
| Democratic-affiliated voters (SOS voter files; 2022 reconstructed) | 1,053,909 | 967,399 | -86,510 (-8.2%) |
| Registered voters (SOS canvass) | 8,029,950 | 8,018,054 | -11,896 |
| Democratic governor votes (Whaley 2022, Acton 2026) | 1,545,489 | 2,404,178\* | +858,689\* (+55.6%) |
| Republican governor votes (DeWine 2022, Ramaswamy 2026) | 2,580,424 | 2,039,730\* | -540,694\* |
| Total ballots cast (SOS "Ballots Counted") | 4,201,368 | 4,658,250\* | +456,882\* |
| **S** = Dem votes / ballots cast | 36.79% | 51.61%\* | +14.83\* |
| **R** = Dem affiliation share of registered voters | 13.12% | 12.07% | -1.06 |
| **G** = S - R | +23.66 | +39.55\* | **Delta-G = +15.89\*** |

## Key findings

- **Delta-G is positive in all 88 counties** (Holmes +8.20\* lowest, Trumbull +21.98\* highest; median +12.94\*, mean +13.47\*). 60 of 88 counties are within 3 points of the median.
- Democratic affiliation **share** fell in 80 counties and the Democratic-affiliated **count** fell in 79. The 9 non-loss counties are Butler, Lorain, Delaware, Medina, Fairfield, Richland, Miami, Madison, Jackson.
- **Residual after the reverse-factoring step** (Delta-G minus the affiliation-share loss = vote-share change): median +11.85\*, positive in all 88. Solved backward, the county residuals add up to **667,977\* implied extra votes** (hypothesis; see [Reverse Math](https://github.com/mbenson8989/Ohio-Election-Analysis/wiki/Reverse-Math)).
- **Ohio constant (Ohio data only):** Delta-G = +12.86 + 0.51 x affiliation-share drop (n = 88, slope 95% CI 0.06 to 0.96, R² 0.06). With 10 influential counties narrowed out: Delta-G = +12.71 + 0.36 x drop (n = 78, R² 0.02).
- **Forward-fit constants** (G = m x R/100 + b): 2022 m = 122.0, b = +3.70 (R² 0.42); 2026\* m = 213.5, b = +10.97 (R² 0.73).
- **Regional constants:** SOS regions do not share one line (different intercepts p = 1.0e-04; different slopes p = 0.008). Northwest sits highest (common-slope intercept +14.75), Southeast lowest (+10.49). Appalachian counties sit 1.90 points below the rest (p = 0.0016); large metros (population 300,000+) sit 3.17 points above (p = 0.0006).
- **Ceiling (top 5 Delta-G):** Trumbull +21.98\*, Mahoning +21.47\*, Ottawa +17.75\*, Cuyahoga +17.61\*, Seneca +17.59\*. **Floor (most Republican baseline, 5 lowest 2022 Democratic affiliation share):** Holmes 4.40%, Highland 4.95%, Auglaize 5.05%, Adams 5.38%, Jackson 5.40%.
- **Texas-style over-ballot check:** 2022: no county. 2026\*: **1 county, Wyandot**, where Democratic + Republican governor votes (9,170) exceed SOS ballots counted (8,739) by 431; all governor votes exceed ballots by 1,101. Every statewide race in Wyandot exceeds its ballots-counted figure in the unofficial file. See [Floor and Ceiling](https://github.com/mbenson8989/Ohio-Election-Analysis/wiki/Floor-and-Ceiling).

## Registration data source and caveat

**Ohio has no formal party registration.** A voter is affiliated with a party by voting that party's primary ballot. Under R.C. 3513.19 and the SOS's own definition, a voter is a member of the party whose primary they voted in during the current year or the two preceding calendar years; otherwise they are unaffiliated. The SOS does not publish county party-affiliation totals for either election, so these pages count them from the SOS voter files:

| Year | Democratic-affiliated count | Source | Status |
|---|---|---|---|
| 2026 | 967,399 | SOS weekly statewide voter file (SWVF, 4 files, "Last Updated 14-NOV-26"), PARTY_AFFILIATION = D | Direct SOS field |
| 2026 cross-check | 968,606 | SOS DATA Act daily voter-registration snapshot, Nov 3, 2026 (election day), all 88 county files | Within 1% of the SWVF in 83 of 88 counties; not used in the math |
| 2022 | 1,053,909 | Reconstructed from the same SWVF voter-history columns with the statutory rule (last party primary ballot, Jan 1 2020 to Nov 8 2022), calibrated for removed voters (below) | Derived estimate |

- **No 2022 voter file is still published.** The SOS posts only the current weekly file, and DATA Act snapshots go back only to Jan 19, 2025. So 2022 affiliation has to be rebuilt from voter history. The rule was tested on 2026: rebuilding 2026 affiliation from history reproduces the SOS PARTY_AFFILIATION field for 99.6% of all records.
- **Survivor calibration.** Voters removed from the rolls after 2022 are not in today's file (14.3% of 2022 registrants are gone). For each county the rebuilt count is scaled by the SOS official count of May 3, 2022 Democratic primary ballots divided by the number of those voters still in the file (statewide 92.7% survive). Uncalibrated, the 2022 share among surviving records would be 14.20% instead of 13.12%.
- **Outside check:** for Cuyahoga the calibrated 2022 count is 182,437; the Cuyahoga County Board of Elections voter-control report of Dec 1, 2022 lists 183,502 Democrats (-0.6%).
- The denominator in both years is the SOS canvass "Registered Voters" figure for that election.
- The 2022 affiliation figure is an estimate built from SOS data, not a number the SOS published. Treat 2022 R, G and Delta-G as carrying that uncertainty.

## Verification

Every figure for all 88 counties was checked in **two independent passes** against the raw SOS files before anything was published:

| Pass | Method | Figures checked | Matched | Mismatched |
|---|---|---|---|---|
| Pass 1 | openpyxl on the "Master" sheets, the separate SOS 2022 turnout file, Python csv module over every voter-file record | 3,528 | 3,528 | 0 |
| Pass 2 | separately written: raw OOXML parsing (no spreadsheet library), the SOS NIST 1500-100 XML results feed for 2026 (a second SOS file), DuckDB SQL over the voter files | 3,454 | 3,454 | 0 |

**Discrepancies:** none in the final runs. The first run of Pass 2 reported 2 mismatches, both in a cross-check column not used in any calculation (election-day snapshot Democratic count: Mahoning 24,034 vs 24,073, Clark 8,609 vs 8,610). The cause was Pass 2's own CSV reader guessing the wrong escape character; with explicit quoting it matches. The 2026 SOS spreadsheet and the SOS XML feed agree on every county figure. Reports: [verification folder](https://github.com/mbenson8989/Ohio-Election-Analysis/tree/main/verification).

## Sources

| Data | Source | Status |
|---|---|---|
| 2022 governor results, ballots, registered voters by county | SOS "November 8, 2022 General Election Official Canvass", statewide-races-summary.xlsx and 11-8-22-voter-turnout-summary.xlsx (ohiosos.gov, via Wayback id_ copies whose SHA-1 equals the archive digest) | Official |
| 2026 governor results, ballots, registered voters by county | SOS liveresults.ohiosos.gov "November 3, 2026 General Unofficial Canvass" (11032026GenUnTotCanSumm11192026-1753.xlsx) and NIST XML feed, Nov 19 2026 11:53 AM CST | **Unofficial**\* |
| Party affiliation 2026 and 2022 | SOS statewide voter files SWVF_1_22, SWVF_23_44, SWVF_45_66, SWVF_67_88 (14-NOV-26); SOS DATA Act snapshots DS20261103 (88 counties) | 2026 direct; 2022 derived |
| May 3, 2022 primary ballots by party | SOS ballotscastsummaryofficialresults_2022-05-03_primaryelection.xlsx | Official |
| 2018 control cycle | SOS 2018 Official Canvass, as amended by the Miami County BOE | Official |
| Population (sort order) | U.S. Census Bureau Vintage 2025 county estimates (co-est2025-alldata.csv) | Official |

Data, scripts and both pass reports: [https://github.com/mbenson8989/Ohio-Election-Analysis](https://github.com/mbenson8989/Ohio-Election-Analysis).

---
**Related:** [Reverse Math](https://github.com/mbenson8989/Ohio-Election-Analysis/wiki/Reverse-Math) · [Locked Ohio Formula](https://github.com/mbenson8989/Ohio-Election-Analysis/wiki/Locked-Ohio-Formula) · [Floor and Ceiling](https://github.com/mbenson8989/Ohio-Election-Analysis/wiki/Floor-and-Ceiling) · [Graphs](https://github.com/mbenson8989/Ohio-Election-Analysis/wiki/Graphs) · [Ohio County PDF Information](https://github.com/mbenson8989/Ohio-Election-Analysis/wiki/Ohio-County-PDF-Information) · [Cedar County Audit (Nebraska)](https://github.com/mbenson8989/Nebraska-Election-Analysis-/wiki/Cedar-Audit)
