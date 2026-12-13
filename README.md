# Road Conditions and Crash Injury Severity in Minnesota

## 1. Research Question

Are crashes on dry roads more likely to involve injuries or fatalities than crashes on snowy or icy roads in Minnesota?

People often think snowy or icy roads are more dangerous to drive on. But does that mean crashes on these roads are also more likely to cause injuries or deaths? I wanted to explore this question by comparing reported crashes under different road conditions in Minnesota.

## 2. Hypothesis

- **Null Hypothesis (H₀):** There is no difference in injury-or-death proportions between Dry and Snow/Ice crashes.
- **Alternative Hypothesis (Hₐ):** There is a difference in injury-or-death proportions between the two groups.

## 3. Data Description

I used police-reported crash records from the [Minnesota MNCrash Public Portal](https://mncrash.state.mn.us/Pages/AdHocSearch.aspx), covering 2020–2025.
I downloaded three separate files using the road-surface filters: Dry, Snow, and Ice/Frost. I combined Snow and Ice/Frost into one group called Snow/Ice.

Each row represents one reported crash, identified by ACN. The main variables include crash date, crash severity, number of injuries, and number of fatalities.

After removing missing or invalid records, 325,259 crashes remained.

Since the exported CSV files do not include a road-surface column, I assigned each group based on the filter used to download the file.

The three original MNCrash ZIP files used in this project are available here:
https://drive.google.com/drive/folders/1d7K1NU4FvVDcEMYo9Kw2WcC_RnUzqewW?usp=drive_link


## 4. Methods

- **EDA:** I explored and cleaned the data in `MN_Crash_EDA.ipynb`.
- **Permutation Test:** I used one two-sided test with 10,000 simulations. The test statistic was the difference in injury-or-death proportions (Dry − Snow/Ice). I simulated random group assignments under the null hypothesis while keeping the group sizes the same.
- **Bootstrap:** I used 10,000 bootstrap simulations to calculate 95% confidence intervals for two metrics: the difference and ratio of the two proportions.
- **CLT:** The ratio is not a single mean or proportion, so the basic CLT confidence interval formula for one proportion does not directly apply. I used bootstrap to estimate its confidence interval.
- **Winter Check:** I also compared crashes in December, January, and February and calculated a supplementary bootstrap confidence interval. I did not perform a second hypothesis test.

The final analysis is in `analysis.ipynb`.

## 5. Results

| All months, 2020–2025 | Dry | Snow/Ice |
|---|---:|---:|
| Reported crashes analyzed | 260,080 | 65,179 |
| Crashes with injury or death | 78,373 | 12,291 |
| Injury-or-death percentage | 30.13% | 18.86% |

- **Difference (Dry − Snow/Ice):** 11.28 percentage points; 95% bootstrap CI: [10.93, 11.63] percentage points.
- **Ratio (Dry / Snow/Ice):** 1.598; 95% bootstrap CI: [1.571, 1.626].
- **Permutation Test:** Two-sided p-value = 0.00010.

For the **winter-only check (December–February)**:

| Winter months | Dry | Snow/Ice |
|---|---:|---:|
| Reported crashes analyzed | 42,640 | 49,643 |
| Injury-or-death percentage | 25.39% | 18.77% |

The winter difference was 6.62 percentage points, with a 95% bootstrap CI of [6.08, 7.16] percentage points.

## 6. Uncertainty Estimation

I used 10,000 simulations for the permutation test and 10,000 bootstrap samples for each analysis.

The permutation distribution was centered around zero, while the observed difference of 11.28 percentage points was much larger.

The bootstrap distributions were centered around the observed values. I used the 2.5th and 97.5th percentiles to calculate the 95% confidence intervals.

The intervals show how much the estimated difference and ratio might vary due to sampling.

## 7. Limitations

These results show an association, not that dry roads cause more injuries.
Dry and Snow/Ice crashes may happen in different seasons and may also differ in driving speed, road type, and reporting patterns.
The data only include reported crashes, not the number of trips or miles driven on each road surface.
Therefore, the results do not prove that one road condition is safer than another.

## 8. References

- [Minnesota MNCrash Public Portal](https://mncrash.state.mn.us/Pages/AdHocSearch.aspx) — Crash data source.