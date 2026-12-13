# Road Conditions and Crash Injury Severity in Minnesota

## Research Question

Are crashes on dry roads more likely to involve injuries or fatalities than crashes on snowy or icy roads in Minnesota?

This project compares injury-or-death percentages among reported crashes. It does not measure how likely drivers are to have a crash on each road surface.

## Data

I used police-reported crash records from the [Minnesota MNCrash Public Portal](https://mncrash.state.mn.us/Pages/AdHocSearch.aspx), covering 2020–2025 (all months).
I downloaded three separate files from the MNCrash portal using the road-surface filters: Dry, Snow, and Ice/Frost.
I combined Snow and Ice/Frost into one group called Snow/Ice.
Since the exported CSV files do not include a road-surface column, I assigned each group based on the filter used to download the file. Other road-surface conditions were excluded.
Each row relates to an individual crash (ACN). Following removal of non valid/unknown information there are 325,259 remaining crashes. I defined a crash as resulting in injury/death if one or more injuries or deaths were reported.

## Methods

- **EDA:** Explore and clean the crash data in `MN_Crash_EDA.ipynb`.
- **Permutation test:** Compare the Dry and Snow/Ice injury-or-death proportions using one two-sided test with 10,000 simulations.
- **Bootstrap:** Use 10,000 resamples to calculate 95% confidence intervals for the difference and ratio of the two proportions.
- **Winter check:** Repeat the descriptive comparison for December, January, and February, and calculate a supplementary bootstrap confidence interval for the difference. No second permutation test was performed.

The final analysis is in `analysis.ipynb`.

## Results

| All months, 2020–2025 | Dry | Snow/Ice |
|---|---:|---:|
| Reported crashes analyzed | 260,080 | 65,179 |
| Crashes with injury or death | 78,373 | 12,291 |
| Injury-or-death percentage | 30.13% | 18.86% |

- **Difference (Dry − Snow/Ice):** 11.28 percentage points; 95% bootstrap CI: 10.93–11.63 percentage points.
- **Ratio (Dry / Snow/Ice):** 1.598; 95% bootstrap CI: 1.571–1.626.
- **Permutation test:** Two-sided p-value = 0.00010.

For the **winter-only check (December–February)**:

| Winter months | Dry | Snow/Ice |
|---|---:|---:|
| Reported crashes analyzed | 42,640 | 49,643 |
| Injury-or-death percentage | 25.39%** | 18.77% |

The winter difference was 6.62 percentage points, with a 95% bootstrap CI of 6.08–7.16 percentage points. Dry was still higher, but the gap was smaller than in the full-year data.

## Limitations

These results show an association, not that dry roads cause more injuries. The groups differ by season and may also differ in driving speed, road type, and reporting patterns. The data include only reported crashes, not the number of trips or miles driven on each surface. Bootstrap intervals describe sampling uncertainty, not these other sources of bias.