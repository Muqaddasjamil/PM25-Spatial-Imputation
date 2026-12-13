# Spatially Adjusted PM2.5 Imputation at the First Post-Outage Reading

**Course:** STAT823 – Computational Statistics  
**Dataset:** UCI Beijing Multi-Site Air Quality Dataset

## Project overview

This project investigates whether measurements from neighbouring air-quality monitoring stations can improve the reconstruction of missing PM2.5 readings when a sensor resumes reporting after an outage.

The study focuses on the **first post-outage reading**. It compares a proposed spatially adjusted interpolation method with temporal and spatial baseline methods across simulated outage durations of 3, 6, 12 and 24 hours.

## Research questions

1. Do neighbouring stations' deviations from their own endpoint interpolation bridges improve the target station's linear estimate?
2. At which outage durations does the spatial adjustment outperform a neighbour-only regression model?

## Dataset and experimental design

The analysis uses the public UCI Beijing Multi-Site Air Quality dataset.

- 12 monitoring stations were included.
- The first 75% of each station's hourly timeline was used for training.
- The final 25% was used for testing.
- The experiment evaluated 1,954 station-specific outage starts.
- Contiguous missing blocks of 3, 6, 12 and 24 hours were examined.
- The reported evaluation contains 87,930 target rows across the duration scenarios.

The same held-out masked targets were used for the matched method comparisons. Some timestamps occur in more than one duration scenario, so the row count is across scenarios rather than unique timestamps.

## Proposed method

The proposed method applies a ridge-regression correction to the target station's linear interpolation bridge:

1. Construct a straight-line interpolation between the target station's last pre-outage observation and its first returning observation.
2. Select three other stations using training-period correlations between hourly changes.
3. For each selected station, calculate its deviation from its own interpolation bridge over the corresponding interval.
4. Use a ridge regression model, trained on masked training windows, to estimate a correction to the target station's interpolation.
5. Add the estimated correction to the target bridge and constrain predictions to be non-negative.

Unavailable neighbour bridge deviations are set to zero. Station selection, model fitting and feature standardisation use training data.

## Methods compared

- Linear interpolation
- Temporal K-nearest-neighbours (KNN) regression
- Shape-preserving piecewise cubic Hermite interpolation (PCHIP)
- Neighbour-only ridge regression
- Near-zero observation-noise Kalman smoother
- Proposed spatially adjusted interpolation

## Main results

The table reports pooled mean absolute error (MAE), in µg/m³. Lower MAE indicates more accurate concentration estimates.

| Outage duration | Linear | Temporal KNN | PCHIP | Kalman smoother | Neighbour-only | Spatial adjustment |
|---:|---:|---:|---:|---:|---:|---:|
| 3 hours | 10.00 | 10.98 | 10.68 | 10.00 | 12.86 | **8.54** |
| 6 hours | 14.09 | 15.23 | 14.81 | 14.09 | 12.82 | **10.48** |
| 12 hours | 21.18 | 22.87 | 21.94 | 21.18 | 12.94 | **12.52** |
| 24 hours | 29.06 | 31.17 | 30.17 | 29.06 | **12.82** | 13.84 |

The spatial adjustment achieved the lowest MAE among the tested methods for 3-, 6- and 12-hour gaps. For 24-hour gaps, neighbour-only regression achieved a lower MAE.

Compared with linear interpolation, the spatial adjustment reduced MAE by approximately 14.6%, 25.6%, 40.9% and 52.4% for 3-, 6-, 12- and 24-hour gaps, respectively.

These findings are exploratory. The report notes that the evaluation windows had been examined before the extension was designed; independent validation is therefore needed.

## Files in this repository

- `PM25_Spatial_Imputation.ipynb` — Jupyter notebook containing the analysis.
- `Project_Report.pdf` — project report.

## Data source

UCI Machine Learning Repository. **Beijing Multi-Site Air Quality Data**.  
https://archive.ics.uci.edu/dataset/501/beijing+multi+site+air+quality+data

Please consult the dataset page for the original data description, licence and citation requirements.
