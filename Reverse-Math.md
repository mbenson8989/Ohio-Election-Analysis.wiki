# Reverse Math

> **\*2026 figures are UNOFFICIAL.** They come from the Ohio Secretary of State (SOS) "November 3, 2026 General Unofficial Canvass" file on liveresults.ohiosos.gov, downloaded Nov 19, 2026 11:53 AM CST. The SOS states results are unofficial until it certifies them; it has not. 2022 figures are the SOS official canvass. Governor race. **Ohio has no party registration:** the "registration" share on these pages is the Democratic **party-affiliation** share from the SOS voter files (affiliation = the party whose primary ballot a voter last took, R.C. 3513.19); the 2022 figure is reconstructed from SOS voter history ([details](https://github.com/mbenson8989/Ohio-Election-Analysis/wiki/Home#registration-data-source-and-caveat)). Votes are votes for the Democratic candidate, not a count of affiliated Democrats who voted. These pages measure a pattern; they make no claim about intent, fraud or cause.

The same arithmetic used in Nebraska's [Cedar County Audit](https://github.com/mbenson8989/Nebraska-Election-Analysis-/wiki/Cedar-Audit), run on all 88 Ohio counties with the ballots denominator (Democratic governor votes / total ballots cast).

## Contents

- [Step 1: the locked gap](#step-1-the-locked-gap)
- [Step 2: the reverse-factoring step](#step-2-the-reverse-factoring-step)
- [Step 3: Ohio constant](#step-3-ohio-constant)
- [Step 4: regional constants](#step-4-regional-constants)
- [Solving backward: implied extra votes](#solving-backward-implied-extra-votes)
- [What the arithmetic cannot tell you](#what-the-arithmetic-cannot-tell-you)
- [All 88 counties](#all-88-counties)

## Step 1: the locked gap

G = S - R, where S is the Democratic share of ballots cast and R is the Democratic affiliation share of registered voters. Statewide, G went from +23.66 (2022) to +39.55\* (2026), so **Delta-G = +15.89\***.

| Step | Statewide value |
|---|---|
| Democratic share of ballots (S) | 36.79% (2022) → 51.61%\* (2026): **+14.83 points\*** |
| Democratic affiliation share (R) | 13.12% → 12.07%: **-1.06 points** |
| Delta-G = vote-share change - affiliation-share change | +14.83 - (-1.06) = **+15.89\*** |

## Step 2: the reverse-factoring step

If Democratic affiliation fell, subtract that expected loss from Delta-G. What is left (the residual) is the vote-share change that the affiliation change does not explain. Worked example, Cuyahoga (the county with the most Democratic-affiliated voters):

| Line | Cuyahoga |
|---|---|
| Democratic share of ballots | 56.22% (2022) → 71.42%\* (2026): +15.19 points\* |
| Democratic affiliation share | 20.72% → 18.30%: -2.42 points |
| Delta-G | +17.61\* |
| Reverse step: Delta-G - affiliation-share loss | 17.61 - 2.42 = **+15.19\*** (the residual) |
| Implied extra votes = D 2026 - S 2022 x ballots 2026 | 344,236\* - 56.22% x 482,011\* = **+73,238\*** |
| Registration-scaled gap (Nebraska "gap in votes" line) | 344,236\* - 234,076 x (160,698 / 182,437) = +138,052\* |

Statewide offset need for the 1.06-point affiliation-share decline: switched votes = s x N, added votes = s x N / (1 - p + s), where s is the decline (plus any cushion), N is 2026 ballots and p the 2026 Democratic share of ballots.

| Cushion | Switched votes | Added votes |
|---|---|---|
| none | 49,353 | 99,807 |
| 1 point | 95,935 | 190,165 |
| 2 points | 142,518 | 277,011 |

## Step 3: Ohio constant

Fit from Ohio data only, each county weighted equally (ordinary least squares).

| Fit | Intercept | Slope | R² | n |
|---|---|---|---|---|
| Delta-G on affiliation-share drop (**Ohio constant**) | +12.86 | 0.51 (95% CI 0.06 to 0.96) | 0.06 | 88 |
| Same, narrowed | +12.71 | 0.36 | 0.02 | 78 |
| Forward fit 2022: G on R/100 | +3.70 | 122.0 (SE 15.5) | 0.42 | 88 |
| Forward fit 2026\*: G on R/100 | +10.97 | 213.5 (SE 14.0) | 0.73 | 88 |
| Forward fit 2022, narrowed | +2.93 | 131.6 | 0.56 | 78 |
| Forward fit 2026\*, narrowed | +11.63 | 206.4 | 0.71 | 78 |

Narrowed fits drop the 10 counties with Cook's distance above 4/n (0.045) in the constant fit or either forward fit: Athens, Cuyahoga, Franklin, Hamilton, Lorain, Lucas, Mahoning, Monroe, Noble, Trumbull. See [Floor and Ceiling](https://github.com/mbenson8989/Ohio-Election-Analysis/wiki/Floor-and-Ceiling). The affiliation-share drop explains little of Delta-G (R² 0.06): the intercept, about 12.9 points, is a statewide shift that every county shares.

## Step 4: regional constants

Regions are the SOS's own "Region Name" column, plus two tests the brief asked for: Appalachian Ohio (the 32 ARC counties) and large metro counties. "Common-slope intercept" is each group's Delta-G at zero drop when all groups share one slope (0.74 for SOS regions).

| Group | Counties | Mean Delta-G\* | Common-slope intercept | Own constant slope | Forward fit 2022 m / b / R² | Forward fit 2026\* m / b / R² |
|---|---|---|---|---|---|---|
| Central | 20 | +13.34\* | +12.61 | -0.07 | 235.4 / -4.58 / 0.78 | 269.9 / +8.34 / 0.79 |
| Northeast | 20 | +14.35\* | +13.56 | 1.87 | 103.0 / +5.51 / 0.47 | 200.1 / +10.10 / 0.84 |
| Northwest | 12 | +15.55\* | +14.75 | 0.44 | 216.8 / -5.46 / 0.64 | 298.9 / +5.66 / 0.84 |
| Southeast | 14 | +12.10\* | +10.49 | 0.45 | 32.7 / +9.85 / 0.03 | 173.0 / +11.44 / 0.55 |
| Southwest | 8 | +12.93\* | +12.31 | 1.66 | 224.3 / -1.08 / 0.87 | 363.2 / +3.96 / 0.96 |
| West | 14 | +12.32\* | +11.55 | -1.97 | 220.5 / -4.03 / 0.93 | 269.6 / +7.43 / 0.92 |
| Appalachia (ARC, 32 counties) | 32 | +12.59\* | +11.41 | 0.79 | 33.7 / +9.92 / 0.06 | 157.0 / +13.19 / 0.63 |
| Rest of Ohio (56) | 56 | +13.98\* | +13.31 | 0.53 | 185.9 / -1.06 / 0.78 | 232.7 / +10.63 / 0.82 |
| Metro (population 300,000+) | 9 | +15.95\* | +15.56 | n/a | 130.9 / +9.97 / 0.45 | 155.9 / +23.25 / 0.35 |
| Non-metro | 79 | +13.19\* | +12.39 | n/a | 72.7 / +7.28 / 0.23 | 181.2 / +12.98 / 0.65 |

- **SOS regions:** different intercepts p = 1.0e-04, different slopes p = 0.008. One statewide line does not fit every region.
- **Appalachia:** intercepts differ (p = 0.0016), slopes do not (p = 0.59). In 2022 the forward fit inside Appalachia is nearly flat (R² 0.06) while the rest of Ohio fits well (R² 0.78); Appalachian counties distort the statewide 2022 fit.
- **Metro:** intercepts differ (p = 0.0006), slopes do not (p = 0.83).

## Solving backward: implied extra votes

For each county, implied extra votes = 2026 Democratic votes - (2022 Democratic share of ballots x 2026 ballots): how many more Democratic votes the county cast than it would have at its 2022 share on 2026 turnout.

| Measure | Votes |
|---|---|
| Sum of the 88 county figures | 667,977\* |
| Statewide, pooled: (51.61% - 36.79%) x 4,658,250 ballots | 690,623\* |
| Raw rise in Democratic votes | +858,689\* = 690,623 share gain + 168,066 from more ballots at the 2022 share |
| Offset need, no cushion: switched / added | 49,353 / 99,807 |
| Pooled gain as a multiple of the offset need | 2.49 to 13.99 times |

> **Hypothesis label.** Turning the residual into "implied extra votes" and calling them injected, switched or offset votes is a hypothesis the arithmetic cannot test. The same number reflects candidate choice, crossover voting, turnout changes and any other cause.

## What the arithmetic cannot tell you

- **The control cycle is just as tight.** The same residual (vote-share change) on 2018 → 2022, official both years, has SD 2.73 against 2.70\* now (Brown-Forsythe p = 0.44); in that cycle it was negative in all 88 counties (median -9.01). A tight, one-direction residual is what a statewide swing looks like.
- **County size matters somewhat:** R² = 0.33 for Delta-G against log population.
- **2022 affiliation is reconstructed** from SOS voter history (see [Home](https://github.com/mbenson8989/Ohio-Election-Analysis/wiki/Home#registration-data-source-and-caveat)).
- **Wyandot's 2026\* ballots figure is below its votes cast** in every statewide race, which inflates its S 2026. See the over-ballot check.

## All 88 counties

Largest to smallest population (Census V2025).

| County | Population | SOS region | Dem affiliated 2022 → 2026 | R % 2022 → 2026 | Dem gov votes 2022 → 2026\* | Ballots 2022 → 2026\* | S % 2022 → 2026\* | G 2022 → 2026\* | Delta-G\* | Residual\* | Implied extra votes\* |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Franklin | 1,361,536 | Central | 144,344 → 142,857 | 16.42 → 15.77 | 242,332 → 363,745\* | 430,020 → 511,532\* | 56.35 → 71.11\* | +39.94 → +55.34\* | +15.41\* | +14.76\* | +75,478\* |
| Cuyahoga | 1,232,925 | Northeast | 182,437 → 160,698 | 20.72 → 18.30 | 234,076 → 344,236\* | 416,339 → 482,011\* | 56.22 → 71.42\* | +35.50 → +53.11\* | +17.61\* | +15.19\* | +73,238\* |
| Hamilton | 838,418 | Southwest | 89,859 → 79,800 | 15.06 → 12.94 | 148,023 → 216,201\* | 307,380 → 345,799\* | 48.16 → 62.52\* | +33.10 → +49.58\* | +16.48\* | +14.37\* | +49,677\* |
| Montgomery | 539,598 | West | 48,837 → 47,363 | 13.30 → 12.96 | 76,154 → 116,335\* | 189,091 → 204,603\* | 40.27 → 56.86\* | +26.98 → +43.90\* | +16.92\* | +16.59\* | +33,934\* |
| Summit | 538,376 | Northeast | 59,809 → 57,803 | 16.08 → 15.37 | 92,205 → 138,467\* | 203,174 → 228,013\* | 45.38 → 60.73\* | +29.30 → +45.36\* | +16.06\* | +15.35\* | +34,989\* |
| Lucas | 423,347 | Northwest | 39,779 → 38,237 | 13.47 → 13.07 | 60,516 → 95,956\* | 134,534 → 155,454\* | 44.98 → 61.73\* | +31.51 → +48.65\* | +17.14\* | +16.74\* | +26,030\* |
| Butler | 400,128 | Southwest | 19,647 → 20,479 | 7.69 → 8.22 | 38,186 → 65,509\* | 130,048 → 148,257\* | 29.36 → 44.19\* | +21.67 → +35.97\* | +14.29\* | +14.82\* | +21,976\* |
| Stark | 373,771 | Northeast | 31,572 → 31,289 | 12.67 → 12.62 | 43,082 → 68,025\* | 135,640 → 146,486\* | 31.76 → 46.44\* | +19.09 → +33.81\* | +14.72\* | +14.68\* | +21,498\* |
| Lorain | 323,219 | Northeast | 33,397 → 34,548 | 15.22 → 15.90 | 44,314 → 71,675\* | 113,927 → 131,571\* | 38.90 → 54.48\* | +23.67 → +38.58\* | +14.91\* | +15.58\* | +20,498\* |
| Warren | 257,181 | Southwest | 16,477 → 13,421 | 9.58 → 7.57 | 27,070 → 45,903\* | 102,911 → 114,078\* | 26.30 → 40.24\* | +16.73 → +32.67\* | +15.94\* | +13.93\* | +15,896\* |
| Delaware | 242,032 | Central | 20,868 → 21,615 | 13.33 → 12.70 | 35,942 → 62,013\* | 100,033 → 118,305\* | 35.93 → 52.42\* | +22.60 → +39.71\* | +17.11\* | +16.49\* | +19,506\* |
| Lake | 232,217 | Northeast | 23,195 → 20,433 | 14.30 → 12.54 | 33,098 → 53,646\* | 95,794 → 107,608\* | 34.55 → 49.85\* | +20.26 → +37.31\* | +17.05\* | +15.30\* | +16,466\* |
| Mahoning | 224,706 | Northeast | 29,333 → 24,070 | 17.95 → 15.50 | 29,444 → 47,879\* | 86,859 → 90,475\* | 33.90 → 52.92\* | +15.94 → +37.42\* | +21.47\* | +19.02\* | +17,209\* |
| Clermont | 216,977 | Southwest | 11,651 → 10,955 | 8.01 → 7.30 | 20,888 → 35,208\* | 81,178 → 90,233\* | 25.73 → 39.02\* | +17.73 → +31.72\* | +13.99\* | +13.29\* | +11,990\* |
| Trumbull | 198,972 | Northeast | 26,554 → 20,173 | 19.46 → 15.34 | 24,163 → 38,197\* | 73,878 → 75,531\* | 32.71 → 50.57\* | +13.25 → +35.23\* | +21.98\* | +17.86\* | +13,493\* |
| Licking | 185,564 | Central | 12,662 → 11,045 | 10.10 → 8.76 | 19,143 → 32,437\* | 67,345 → 74,969\* | 28.43 → 43.27\* | +18.33 → +34.51\* | +16.18\* | +14.84\* | +11,127\* |
| Medina | 185,025 | Northeast | 14,761 → 15,817 | 11.21 → 11.94 | 24,034 → 38,701\* | 79,440 → 86,541\* | 30.25 → 44.72\* | +19.04 → +32.78\* | +13.73\* | +14.47\* | +12,519\* |
| Greene | 174,322 | West | 13,160 → 11,604 | 11.00 → 9.69 | 20,367 → 34,310\* | 66,885 → 74,823\* | 30.45 → 45.85\* | +19.45 → +36.17\* | +16.72\* | +15.40\* | +11,526\* |
| Fairfield | 169,752 | Central | 10,321 → 10,923 | 9.39 → 9.74 | 17,842 → 31,929\* | 60,113 → 68,988\* | 29.68 → 46.28\* | +20.29 → +36.54\* | +16.25\* | +16.60\* | +11,453\* |
| Portage | 163,404 | Northeast | 15,519 → 15,175 | 14.34 → 14.02 | 22,665 → 33,784\* | 61,249 → 66,771\* | 37.00 → 50.60\* | +22.67 → +36.58\* | +13.91\* | +13.59\* | +9,076\* |
| Clark | 135,340 | West | 9,340 → 8,606 | 10.56 → 10.16 | 12,559 → 20,382\* | 45,034 → 49,364\* | 27.89 → 41.29\* | +17.33 → +31.13\* | +13.80\* | +13.40\* | +6,615\* |
| Wood | 134,176 | Northwest | 10,824 → 10,231 | 11.63 → 11.52 | 17,060 → 28,632\* | 49,132 → 55,276\* | 34.72 → 51.80\* | +23.09 → +40.28\* | +17.19\* | +17.08\* | +9,439\* |
| Richland | 124,893 | Northeast | 6,826 → 7,157 | 8.37 → 9.19 | 10,429 → 15,626\* | 42,397 → 44,623\* | 24.60 → 35.02\* | +16.23 → +25.83\* | +9.60\* | +10.42\* | +4,649\* |
| Wayne | 116,758 | Northeast | 6,368 → 5,551 | 8.66 → 8.04 | 9,824 → 15,259\* | 39,126 → 41,877\* | 25.11 → 36.44\* | +16.45 → +28.40\* | +11.95\* | +11.33\* | +4,744\* |
| Miami | 112,634 | West | 5,279 → 5,473 | 6.92 → 7.05 | 8,452 → 15,391\* | 42,736 → 46,122\* | 19.78 → 33.37\* | +12.86 → +26.32\* | +13.47\* | +13.59\* | +6,269\* |
| Allen | 100,881 | West | 5,211 → 4,161 | 7.82 → 6.49 | 6,835 → 11,485\* | 33,031 → 35,570\* | 20.69 → 32.29\* | +12.87 → +25.80\* | +12.92\* | +11.60\* | +4,125\* |
| Columbiana | 99,377 | Northeast | 5,620 → 4,584 | 8.58 → 7.18 | 7,169 → 11,561\* | 36,003 → 35,214\* | 19.91 → 32.83\* | +11.33 → +25.65\* | +14.32\* | +12.92\* | +4,549\* |
| Ashtabula | 96,713 | Northeast | 7,374 → 6,828 | 12.07 → 11.57 | 9,621 → 14,375\* | 31,310 → 33,439\* | 30.73 → 42.99\* | +18.66 → +31.42\* | +12.76\* | +12.26\* | +4,100\* |
| Geauga | 95,676 | Northeast | 7,228 → 6,789 | 10.64 → 10.10 | 13,344 → 19,985\* | 43,189 → 45,854\* | 30.90 → 43.58\* | +20.26 → +33.48\* | +13.23\* | +12.69\* | +5,818\* |
| Tuscarawas | 92,373 | Northeast | 6,511 → 5,475 | 11.08 → 9.68 | 7,685 → 11,867\* | 30,954 → 32,678\* | 24.83 → 36.31\* | +13.75 → +26.63\* | +12.88\* | +11.49\* | +3,754\* |
| Muskingum | 87,014 | Central | 4,265 → 3,345 | 7.80 → 6.29 | 6,230 → 10,213\* | 27,865 → 29,129\* | 22.36 → 35.06\* | +14.56 → +28.77\* | +14.21\* | +12.70\* | +3,700\* |
| Ross | 76,429 | Central | 4,364 → 3,996 | 9.50 → 8.83 | 6,037 → 9,468\* | 22,973 → 24,858\* | 26.28 → 38.09\* | +16.78 → +29.26\* | +12.48\* | +11.81\* | +2,936\* |
| Hancock | 75,034 | Northwest | 4,194 → 3,329 | 8.13 → 6.67 | 6,127 → 10,871\* | 27,641 → 29,241\* | 22.17 → 37.18\* | +14.03 → +30.51\* | +16.48\* | +15.01\* | +4,389\* |
| Union | 73,446 | Central | 3,489 → 3,395 | 8.01 → 6.84 | 6,918 → 13,446\* | 25,756 → 31,495\* | 26.86 → 42.69\* | +18.85 → +35.85\* | +17.00\* | +15.83\* | +4,987\* |
| Erie | 73,296 | Northeast | 7,584 → 6,096 | 14.07 → 11.61 | 10,236 → 15,920\* | 29,332 → 32,357\* | 34.90 → 49.20\* | +20.83 → +37.59\* | +16.76\* | +14.30\* | +4,628\* |
| Scioto | 71,365 | Southeast | 3,651 → 3,077 | 8.06 → 7.20 | 5,048 → 7,741\* | 21,345 → 21,782\* | 23.65 → 35.54\* | +15.59 → +28.34\* | +12.75\* | +11.89\* | +2,590\* |
| Marion | 65,115 | Central | 3,737 → 2,945 | 9.46 → 7.61 | 4,818 → 7,595\* | 19,483 → 20,221\* | 24.73 → 37.56\* | +15.27 → +29.95\* | +14.68\* | +12.83\* | +2,594\* |
| Belmont | 64,434 | Southeast | 4,953 → 3,862 | 11.05 → 9.12 | 5,546 → 7,544\* | 22,875 → 22,332\* | 24.24 → 33.78\* | +13.20 → +24.66\* | +11.47\* | +9.54\* | +2,130\* |
| Knox | 64,002 | Central | 3,265 → 3,182 | 7.72 → 7.57 | 5,525 → 8,044\* | 23,398 → 24,455\* | 23.61 → 32.89\* | +15.90 → +25.32\* | +9.43\* | +9.28\* | +2,269\* |
| Jefferson | 63,597 | Southeast | 6,446 → 3,964 | 13.78 → 9.22 | 5,855 → 7,707\* | 23,214 → 22,467\* | 25.22 → 34.30\* | +11.44 → +25.08\* | +13.64\* | +9.08\* | +2,040\* |
| Athens | 63,197 | Southeast | 7,007 → 6,262 | 17.97 → 17.39 | 10,155 → 13,308\* | 19,331 → 20,572\* | 52.53 → 64.69\* | +34.56 → +47.30\* | +12.74\* | +12.16\* | +2,501\* |
| Pickaway | 62,978 | Central | 3,052 → 2,882 | 8.29 → 7.46 | 4,289 → 7,569\* | 19,868 → 22,379\* | 21.59 → 33.82\* | +13.30 → +26.36\* | +13.06\* | +12.23\* | +2,738\* |
| Sandusky | 58,655 | Northwest | 4,333 → 3,885 | 10.85 → 10.03 | 5,631 → 9,518\* | 21,807 → 22,936\* | 25.82 → 41.50\* | +14.98 → +31.47\* | +16.49\* | +15.68\* | +3,595\* |
| Washington | 58,389 | Southeast | 3,883 → 3,555 | 9.12 → 8.61 | 5,625 → 8,290\* | 23,075 → 23,083\* | 24.38 → 35.91\* | +15.26 → +27.31\* | +12.05\* | +11.54\* | +2,663\* |
| Huron | 58,250 | Northeast | 3,468 → 2,657 | 9.48 → 7.45 | 4,464 → 7,083\* | 18,806 → 19,947\* | 23.74 → 35.51\* | +14.26 → +28.06\* | +13.80\* | +11.77\* | +2,348\* |
| Lawrence | 55,710 | Southeast | 2,878 → 2,159 | 6.75 → 5.51 | 3,815 → 6,162\* | 17,699 → 18,321\* | 21.55 → 33.63\* | +14.80 → +28.12\* | +13.32\* | +12.08\* | +2,213\* |
| Seneca | 54,522 | Northwest | 3,471 → 2,684 | 10.11 → 7.91 | 4,319 → 7,380\* | 18,449 → 19,022\* | 23.41 → 38.80\* | +13.30 → +30.89\* | +17.59\* | +15.39\* | +2,927\* |
| Ashland | 52,523 | Northeast | 2,356 → 2,102 | 6.79 → 6.26 | 3,729 → 6,259\* | 18,827 → 20,233\* | 19.81 → 30.93\* | +13.02 → +24.67\* | +11.66\* | +11.13\* | +2,252\* |
| Darke | 51,520 | West | 1,905 → 1,510 | 5.54 → 4.44 | 2,464 → 4,379\* | 20,113 → 20,253\* | 12.25 → 21.62\* | +6.71 → +17.18\* | +10.47\* | +9.37\* | +1,898\* |
| Shelby | 48,065 | West | 1,843 → 1,394 | 5.64 → 4.33 | 2,291 → 4,217\* | 18,292 → 19,145\* | 12.52 → 22.03\* | +6.89 → +17.70\* | +10.81\* | +9.50\* | +1,819\* |
| Madison | 46,985 | Central | 1,853 → 1,881 | 7.13 → 6.85 | 3,244 → 5,872\* | 14,368 → 16,451\* | 22.58 → 35.69\* | +15.45 → +28.84\* | +13.40\* | +13.12\* | +2,158\* |
| Logan | 46,302 | West | 1,905 → 1,621 | 5.92 → 5.15 | 2,777 → 4,980\* | 16,737 → 18,069\* | 16.59 → 27.56\* | +10.67 → +22.41\* | +11.74\* | +10.97\* | +1,982\* |
| Auglaize | 45,909 | West | 1,632 → 1,168 | 5.05 → 3.66 | 2,474 → 4,244\* | 18,897 → 19,407\* | 13.09 → 21.87\* | +8.04 → +18.21\* | +10.17\* | +8.78\* | +1,703\* |
| Holmes | 44,970 | Northeast | 796 → 623 | 4.40 → 3.55 | 1,115 → 1,813\* | 8,825 → 9,071\* | 12.63 → 19.99\* | +8.23 → +16.43\* | +8.20\* | +7.35\* | +667\* |
| Brown | 44,397 | Southwest | 1,845 → 1,479 | 6.38 → 5.12 | 2,372 → 4,104\* | 14,385 → 15,129\* | 16.49 → 27.13\* | +10.11 → +22.01\* | +11.90\* | +10.64\* | +1,609\* |
| Highland | 43,823 | Southwest | 1,346 → 1,219 | 4.95 → 4.50 | 2,114 → 3,675\* | 13,340 → 14,459\* | 15.85 → 25.42\* | +10.90 → +20.92\* | +10.02\* | +9.57\* | +1,384\* |
| Mercer | 42,737 | West | 1,758 → 1,208 | 5.95 → 4.16 | 2,230 → 3,710\* | 18,102 → 18,239\* | 12.32 → 20.34\* | +6.37 → +16.18\* | +9.81\* | +8.02\* | +1,463\* |
| Clinton | 42,301 | Southwest | 1,606 → 1,408 | 5.87 → 5.14 | 2,583 → 4,465\* | 14,325 → 15,623\* | 18.03 → 28.58\* | +12.16 → +23.43\* | +11.27\* | +10.55\* | +1,648\* |
| Crawford | 41,896 | Central | 2,041 → 1,519 | 7.28 → 5.55 | 2,949 → 4,483\* | 15,161 → 14,865\* | 19.45 → 30.16\* | +12.17 → +24.61\* | +12.44\* | +10.71\* | +1,592\* |
| Fulton | 41,853 | Northwest | 2,432 → 2,106 | 8.26 → 7.28 | 3,324 → 6,165\* | 16,602 → 17,637\* | 20.02 → 34.95\* | +11.76 → +27.67\* | +15.92\* | +14.93\* | +2,634\* |
| Preble | 40,664 | West | 1,666 → 1,317 | 5.83 → 4.73 | 2,504 → 4,169\* | 15,960 → 15,514\* | 15.69 → 26.87\* | +9.86 → +22.14\* | +12.29\* | +11.18\* | +1,735\* |
| Ottawa | 39,481 | Northwest | 3,963 → 3,198 | 12.98 → 10.71 | 5,171 → 8,378\* | 18,752 → 19,458\* | 27.58 → 43.06\* | +14.60 → +32.35\* | +17.75\* | +15.48\* | +3,012\* |
| Champaign | 38,820 | West | 2,019 → 1,857 | 7.62 → 7.04 | 2,962 → 4,913\* | 14,721 → 15,807\* | 20.12 → 31.08\* | +12.51 → +24.04\* | +11.54\* | +10.96\* | +1,732\* |
| Guernsey | 38,379 | Southeast | 2,081 → 1,590 | 8.54 → 6.69 | 2,530 → 4,059\* | 12,433 → 12,904\* | 20.35 → 31.46\* | +11.81 → +24.77\* | +12.96\* | +11.11\* | +1,433\* |
| Defiance | 38,292 | Northwest | 2,394 → 1,910 | 9.08 → 7.37 | 3,139 → 5,341\* | 13,668 → 14,795\* | 22.97 → 36.10\* | +13.89 → +28.73\* | +14.84\* | +13.13\* | +1,943\* |
| Coshocton | 37,188 | Central | 1,879 → 1,500 | 8.40 → 6.93 | 2,369 → 3,786\* | 11,536 → 11,908\* | 20.54 → 31.79\* | +12.14 → +24.86\* | +12.72\* | +11.26\* | +1,341\* |
| Williams | 36,549 | Northwest | 1,741 → 1,542 | 6.92 → 6.34 | 2,543 → 4,302\* | 13,147 → 13,741\* | 19.34 → 31.31\* | +12.42 → +24.96\* | +12.54\* | +11.96\* | +1,644\* |
| Morrow | 36,305 | Central | 1,766 → 1,498 | 7.01 → 6.22 | 2,475 → 4,050\* | 13,552 → 14,327\* | 18.26 → 28.27\* | +11.25 → +22.05\* | +10.80\* | +10.01\* | +1,433\* |
| Perry | 35,918 | Central | 1,957 → 1,609 | 8.64 → 7.14 | 2,515 → 3,960\* | 12,205 → 12,678\* | 20.61 → 31.24\* | +11.96 → +24.09\* | +12.13\* | +10.63\* | +1,348\* |
| Putnam | 34,380 | Northwest | 1,389 → 1,036 | 5.86 → 4.38 | 1,550 → 2,996\* | 15,254 → 15,545\* | 10.16 → 19.27\* | +4.30 → +14.89\* | +10.59\* | +9.11\* | +1,416\* |
| Jackson | 32,817 | Southeast | 1,120 → 1,148 | 5.40 → 5.77 | 1,749 → 3,049\* | 9,024 → 9,883\* | 19.38 → 30.85\* | +13.98 → +25.08\* | +11.09\* | +11.47\* | +1,134\* |
| Hardin | 30,072 | Central | 1,125 → 848 | 6.28 → 4.88 | 1,717 → 2,721\* | 9,199 → 9,202\* | 18.67 → 29.57\* | +12.38 → +24.69\* | +12.31\* | +10.90\* | +1,003\* |
| Gallia | 29,072 | Southeast | 1,298 → 907 | 6.87 → 5.01 | 1,677 → 2,424\* | 9,279 → 8,795\* | 18.07 → 27.56\* | +11.20 → +22.56\* | +11.35\* | +9.49\* | +834\* |
| Van Wert | 29,013 | West | 1,175 → 776 | 5.80 → 3.89 | 1,702 → 2,701\* | 10,266 → 10,635\* | 16.58 → 25.40\* | +10.78 → +21.51\* | +10.73\* | +8.82\* | +938\* |
| Fayette | 28,552 | Central | 1,005 → 853 | 5.90 → 5.05 | 1,476 → 2,666\* | 8,542 → 9,213\* | 17.28 → 28.94\* | +11.38 → +23.89\* | +12.51\* | +11.66\* | +1,074\* |
| Adams | 27,865 | Southwest | 931 → 928 | 5.38 → 5.43 | 1,395 → 2,292\* | 9,038 → 9,169\* | 15.43 → 25.00\* | +10.05 → +19.56\* | +9.51\* | +9.56\* | +877\* |
| Henry | 27,598 | Northwest | 1,442 → 1,361 | 7.31 → 7.18 | 1,949 → 3,674\* | 10,595 → 11,351\* | 18.40 → 32.37\* | +11.09 → +25.18\* | +14.10\* | +13.97\* | +1,586\* |
| Hocking | 27,512 | Central | 1,845 → 1,565 | 10.00 → 8.89 | 2,405 → 3,554\* | 9,693 → 9,846\* | 24.81 → 36.10\* | +14.81 → +27.20\* | +12.39\* | +11.28\* | +1,111\* |
| Pike | 27,061 | Central | 1,380 → 1,179 | 7.75 → 6.89 | 1,842 → 2,811\* | 7,963 → 8,693\* | 23.13 → 32.34\* | +15.39 → +25.45\* | +10.06\* | +9.20\* | +800\* |
| Carroll | 26,475 | Northeast | 1,573 → 1,298 | 8.59 → 7.32 | 1,969 → 2,945\* | 10,331 → 10,449\* | 19.06 → 28.18\* | +10.47 → +20.86\* | +10.39\* | +9.13\* | +954\* |
| Meigs | 21,587 | Southeast | 980 → 858 | 6.55 → 6.00 | 1,519 → 2,238\* | 7,599 → 7,699\* | 19.99 → 29.07\* | +13.44 → +23.07\* | +9.63\* | +9.08\* | +699\* |
| Wyandot | 21,567 | Northwest | 1,072 → 912 | 7.11 → 6.33 | 1,558 → 2,966\* | 8,314 → 8,739\* | 18.74 → 33.94\* | +11.63 → +27.61\* | +15.98\* | +15.20\* | +1,328\* |
| Paulding | 18,727 | West | 929 → 730 | 7.31 → 5.97 | 1,285 → 2,655\* | 6,629 → 9,100\* | 19.38 → 29.18\* | +12.07 → +23.20\* | +11.13\* | +9.79\* | +891\* |
| Noble | 14,276 | Southeast | 1,205 → 536 | 14.95 → 6.85 | 778 → 1,113\* | 4,734 → 4,598\* | 16.43 → 24.21\* | +1.48 → +17.36\* | +15.88\* | +7.77\* | +357\* |
| Harrison | 14,070 | Southeast | 1,037 → 779 | 10.33 → 8.25 | 1,072 → 1,494\* | 5,267 → 5,108\* | 20.35 → 29.25\* | +10.02 → +21.00\* | +10.98\* | +8.90\* | +454\* |
| Morgan | 13,626 | Central | 754 → 620 | 8.16 → 7.08 | 958 → 1,503\* | 4,925 → 4,925\* | 19.45 → 30.52\* | +11.29 → +23.44\* | +12.15\* | +11.07\* | +545\* |
| Monroe | 12,994 | Southeast | 1,375 → 816 | 14.84 → 9.44 | 1,022 → 1,330\* | 4,986 → 4,933\* | 20.50 → 26.96\* | +5.66 → +17.52\* | +11.87\* | +6.46\* | +319\* |
| Vinton | 12,645 | Southeast | 687 → 555 | 8.10 → 6.89 | 832 → 1,144\* | 4,115 → 3,992\* | 20.22 → 28.66\* | +12.12 → +21.77\* | +9.65\* | +8.44\* | +337\* |

![Vote-share change above the line, affiliation-share change below, population order](https://raw.githubusercontent.com/mbenson8989/Ohio-Election-Analysis/main/OH_governor_stacked_share_with_Dem_registration_loss_by_population.png)

*Vote-share change (orange) and Democratic affiliation-share change (blue) for all 88 counties, largest to smallest population; black dots are Delta-G\*.*

---
**Related:** [Home](https://github.com/mbenson8989/Ohio-Election-Analysis/wiki/Home) · [Locked Ohio Formula](https://github.com/mbenson8989/Ohio-Election-Analysis/wiki/Locked-Ohio-Formula) · [Floor and Ceiling](https://github.com/mbenson8989/Ohio-Election-Analysis/wiki/Floor-and-Ceiling) · [Graphs](https://github.com/mbenson8989/Ohio-Election-Analysis/wiki/Graphs) · [Ohio County PDF Information](https://github.com/mbenson8989/Ohio-Election-Analysis/wiki/Ohio-County-PDF-Information) · [Cedar County Audit (Nebraska)](https://github.com/mbenson8989/Nebraska-Election-Analysis-/wiki/Cedar-Audit)
