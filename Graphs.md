# Graphs

> **\*2026 figures are UNOFFICIAL.** They come from the Ohio Secretary of State (SOS) "November 3, 2026 General Unofficial Canvass" file on liveresults.ohiosos.gov, downloaded Nov 19, 2026 11:53 AM CST. The SOS states results are unofficial until it certifies them; it has not. 2022 figures are the SOS official canvass. Governor race. **Ohio has no party registration:** the "registration" share on these pages is the Democratic **party-affiliation** share from the SOS voter files (affiliation = the party whose primary ballot a voter last took, R.C. 3513.19); the 2022 figure is reconstructed from SOS voter history ([details](https://github.com/mbenson8989/Ohio-Election-Analysis/wiki/Home#registration-data-source-and-caveat)). Votes are votes for the Democratic candidate, not a count of affiliated Democrats who voted. These pages measure a pattern; they make no claim about intent, fraud or cause.

All charts use the ballots denominator and list counties largest to smallest population unless the title says otherwise. Image files are in the [repository](https://github.com/mbenson8989/Ohio-Election-Analysis).

## Contents

- [1. County slope chart](#1-county-slope-chart)
- [2. Stacked bars](#2-stacked-bars)
- [3. Affiliation loss below the line](#3-affiliation-loss-below-the-line)
- [4. Delta-G by population order](#4-delta-g-by-population-order)
- [5. Ohio constant](#5-ohio-constant)
- [6. Forward fits](#6-forward-fits)
- [7. Ceiling and floor counties](#7-ceiling-and-floor-counties)
- [8. Texas-style over-ballot check](#8-texas-style-over-ballot-check)
- [9. Control cycle](#9-control-cycle)

## 1. County slope chart

![County slope chart, G 2022 to G 2026](https://raw.githubusercontent.com/mbenson8989/Ohio-Election-Analysis/main/OH_Slope_G2022_to_G2026_County_Slope_Chart.png)

*Each line is one county, G 2022 to G 2026\*. Orange: ceiling counties; green: floor counties; others colored by SOS region.*

## 2. Stacked bars

![2022 Democratic share of ballots plus 2026 change, population order](https://raw.githubusercontent.com/mbenson8989/Ohio-Election-Analysis/main/OH_governor_stacked_share_by_population.png)

*2022 Democratic share of ballots (blue) plus the 2022 to 2026\* gain (orange), largest to smallest population.*

## 3. Affiliation loss below the line

![Vote-share change above the line, affiliation-share change below](https://raw.githubusercontent.com/mbenson8989/Ohio-Election-Analysis/main/OH_governor_stacked_share_with_Dem_registration_loss_by_population.png)

*Vote-share change (orange) above the line, Democratic affiliation-share change (blue) below; black dots: Delta-G\*.*

## 4. Delta-G by population order

![Delta-G for all 88 counties in population order](https://raw.githubusercontent.com/mbenson8989/Ohio-Election-Analysis/main/OH_deltaG_by_county_population_order_-_floor_Holmes_ceiling_Trumbull.png)

*All 88 counties, largest to smallest population. Lowest: Holmes; highest: Trumbull.*

## 5. Ohio constant

![Delta-G against the affiliation-share drop with the Ohio constant line](https://raw.githubusercontent.com/mbenson8989/Ohio-Election-Analysis/main/OH_DeltaG_vs_Registration_Share_Drop_OH_Constant.png)

*Delta-G\* against the Democratic affiliation-share drop, colored by SOS region, marker size by population. Line: Delta-G = +12.86 + 0.51 x drop (R² 0.06, n = 88).*

## 6. Forward fits

![Forward fit of G on R, 2022 and 2026](https://raw.githubusercontent.com/mbenson8989/Ohio-Election-Analysis/main/OH_Forward_Fit_G_on_R_2022_2026.png)

*G against R for 2022 and 2026\*, with the Ohio forward-fit lines.*

## 7. Ceiling and floor counties

![Ceiling and floor counties, population order](https://raw.githubusercontent.com/mbenson8989/Ohio-Election-Analysis/main/OH_Ceiling_and_Floor_Counties_DeltaG_by_Population.png)

*Ceiling (top 5 Delta-G, orange) and floor (5 lowest 2022 Democratic affiliation share, green) counties.*

## 8. Texas-style over-ballot check

![Democratic plus Republican votes as a percent of ballots cast](https://raw.githubusercontent.com/mbenson8989/Ohio-Election-Analysis/main/OH_over_ballot_check_dem_plus_rep_vs_ballots.png)

*(D + R) / ballots cast for every county, 2022 and 2026\*. Only Wyandot 2026\* crosses 100%.*

## 9. Control cycle

![Residual spread 2022 to 2026 versus 2018 to 2022](https://raw.githubusercontent.com/mbenson8989/Ohio-Election-Analysis/main/OH_Residual_Strip_2022_2026_vs_2018_2022_Control.png)

*Residual (vote-share change) for all 88 counties, 2022 to 2026\* against the 2018 to 2022 control cycle (official both years).*

---
**Related:** [Home](https://github.com/mbenson8989/Ohio-Election-Analysis/wiki/Home) · [Reverse Math](https://github.com/mbenson8989/Ohio-Election-Analysis/wiki/Reverse-Math) · [Locked Ohio Formula](https://github.com/mbenson8989/Ohio-Election-Analysis/wiki/Locked-Ohio-Formula) · [Floor and Ceiling](https://github.com/mbenson8989/Ohio-Election-Analysis/wiki/Floor-and-Ceiling) · [Ohio County PDF Information](https://github.com/mbenson8989/Ohio-Election-Analysis/wiki/Ohio-County-PDF-Information) · [Cedar County Audit (Nebraska)](https://github.com/mbenson8989/Nebraska-Election-Analysis-/wiki/Cedar-Audit)
