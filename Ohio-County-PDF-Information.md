# Ohio County PDF Information

> **\*2026 figures are UNOFFICIAL.** They come from the Ohio Secretary of State (SOS) "November 3, 2026 General Unofficial Canvass" file on liveresults.ohiosos.gov, downloaded Nov 19, 2026 11:53 AM CST. The SOS states results are unofficial until it certifies them; it has not. 2022 figures are the SOS official canvass. Governor race. **Ohio has no party registration:** the "registration" share on these pages is the Democratic **party-affiliation** share from the SOS voter files (affiliation = the party whose primary ballot a voter last took, R.C. 3513.19); the 2022 figure is reconstructed from SOS voter history ([details](https://github.com/mbenson8989/Ohio-Election-Analysis/wiki/Home#registration-data-source-and-caveat)). Votes are votes for the Democratic candidate, not a count of affiliated Democrats who voted. These pages measure a pattern; they make no claim about intent, fraud or cause.

One PDF with all 88 Ohio counties on 3 landscape pages, modeled on the Nebraska 93-county PDF (Nebraska_93_County_Democratic_Registration_and_Vote_Change.pdf) from the [Nebraska Election Analysis wiki](https://github.com/mbenson8989/Nebraska-Election-Analysis-/wiki), the project that began with the [Cedar County Audit](https://github.com/mbenson8989/Nebraska-Election-Analysis-/wiki/Cedar-Audit). Counties are sorted by 2026\* Democratic affiliation share, highest first, with a statewide total row at the bottom.

## Contents

- [Download](#download)
- [What each column means](#what-each-column-means)
- [Statewide totals](#statewide-totals)
- [How the PDF was checked](#how-the-pdf-was-checked)
- [Notes](#notes)

## Download

**[Download the PDF: Ohio_88_County_Democratic_Registration_and_Vote_Change.pdf](https://github.com/mbenson8989/Ohio-Election-Analysis/raw/main/Ohio_88_County_Democratic_Registration_and_Vote_Change.pdf)**

Direct link: https://github.com/mbenson8989/Ohio-Election-Analysis/raw/main/Ohio_88_County_Democratic_Registration_and_Vote_Change.pdf

The file is also listed in the [repository](https://github.com/mbenson8989/Ohio-Election-Analysis). It was built by `scripts/build_pdf.py`.

## What each column means

| Column | Meaning |
|---|---|
| County | Ohio county (88 rows), then a statewide total row |
| Dem Affil Share 2026 % | Democratic-affiliated voters in the Nov 14, 2026 SOS voter file divided by SOS canvass registered voters for Nov 3, 2026\*. The table is sorted by this column |
| Dem Affil 2022 (est.) | Democratic-affiliated voters for Nov 2022, **rebuilt estimate** (see Notes). Not an SOS-published figure |
| Dem Affil 2026 (Nov 14 file) | Voters with PARTY_AFFILIATION = D in the SOS statewide voter file updated Nov 14, 2026 |
| Affil Change # and % | Dem Affil 2026 minus Dem Affil 2022 (est.), and that change as a percent of the 2022 estimate |
| Dem Gov Votes 2022 | Votes for the Democratic governor ticket (Whaley/Stephens), SOS Nov 8, 2022 official canvass |
| Dem Gov Votes 2026\* | Votes for the Democratic governor ticket (Acton/Pepper), SOS Nov 3, 2026 unofficial canvass\* |
| Vote Change # and % | Dem Gov Votes 2026 minus 2022, and that change as a percent of the 2022 votes |
| Total Ballots 2022 | SOS "Ballots Counted", 2022 official canvass |
| Total Ballots 2026\* | SOS "Ballots Counted", 2026 unofficial canvass\* |
| Ballot Change # and % | Total Ballots 2026 minus 2022, and that change as a percent of the 2022 ballots |

Row shading in the PDF: blue rows are the counties where Democratic affiliation rose from 2022 to 2026; the orange row is Wyandot, whose unofficial 2026 ballots counted (8,739) is below its Democratic plus Republican governor votes (9,170).

## Statewide totals

| Measure | 2022 | 2026\* | Change |
|---|---|---|---|
| Democratic affiliation (2022 est.; 2026 voter file) | 1,053,909 | 967,399 | -86,510 (-8.2%) |
| Democratic affiliation share of registered voters, 2026 |  | 12.1% |  |
| Democratic governor votes | 1,545,489 | 2,404,178\* | +858,689 (+55.6%)\* |
| Total ballots counted | 4,201,368 | 4,658,250\* | +456,882 (+10.9%)\* |

## How the PDF was checked

Every cell was recomputed from the raw SOS files only, by a separate script (`scripts/verify_pdf_raw.py`) that does not read any processed table: the 2022 and 2026 canvass spreadsheets, the 2026 SOS XML results feed, the official May 2022 primary ballots-cast file and the four SOS statewide voter files (8,015,428 records), rerunning the 2022 affiliation rebuild from voter history. Each value was compared with the text extracted from the PDF to the displayed decimal. Result: **1,165 cells checked, 1,165 matched, 0 mismatched** (89 rows x 13 numeric columns, the row order and the figures quoted in the PDF header). The 2026 spreadsheet and XML feed agree on all 264 county registration, ballot and Democratic-vote fields. Report: [verification/pdf_raw_check.txt](https://github.com/mbenson8989/Ohio-Election-Analysis/blob/main/verification/pdf_raw_check.txt).

## Notes

- \***2026 is UNOFFICIAL.** 2026 votes, ballots and registered voters come from the SOS "November 3, 2026 General Unofficial Canvass" (downloaded Nov 19, 2026 11:53 AM CST) and will change when the SOS certifies the official canvass.
- **2022 affiliation is a rebuilt estimate.** Ohio has no party registration and no 2022 voter file is still published. The 2022 figure applies the R.C. 3513.19 rule (most recent partisan primary ballot, Jan 1 2020 to Nov 8 2022) to the voter history in the Nov 14, 2026 voter file, then scales each county for voters removed since 2022 using official May 2022 Democratic primary ballots. Cuyahoga check: 182,437 estimated vs 183,502 in the Cuyahoga BOE Dec 1, 2022 report. Details: [Registration data source and caveat](https://github.com/mbenson8989/Ohio-Election-Analysis/wiki/Home#registration-data-source-and-caveat).
- Votes are votes for the Democratic governor candidate, not a count of affiliated Democrats who voted.

---
**Related:** [Home](https://github.com/mbenson8989/Ohio-Election-Analysis/wiki/Home) · [Reverse Math](https://github.com/mbenson8989/Ohio-Election-Analysis/wiki/Reverse-Math) · [Locked Ohio Formula](https://github.com/mbenson8989/Ohio-Election-Analysis/wiki/Locked-Ohio-Formula) · [Floor and Ceiling](https://github.com/mbenson8989/Ohio-Election-Analysis/wiki/Floor-and-Ceiling) · [Graphs](https://github.com/mbenson8989/Ohio-Election-Analysis/wiki/Graphs) · [Cedar County Audit (Nebraska)](https://github.com/mbenson8989/Nebraska-Election-Analysis-/wiki/Cedar-Audit)
