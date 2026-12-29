# house_price_analysis.md
How can one use simple linear regression to predictive ? 
# 🏠 What Helps Predict House Prices? A Regression Analysis

## Objective
To find which factors best help predict house prices, using 512 observations.

## Single-factor regressions

Each factor below was tested on its own.

| Factor | Variable | Coefficient | R² | p-value |
|---|---|---|---|---|
| Poor population proportion | `poor_prop` | -0.95 | 54.6% | < 0.001 |
| Number of rooms | `room_num` | 9.09 | 48.5% | < 0.001 |
| Teachers | `teachers` | see workbook | 25.6% | |
| Residential area | `resid_area` | -0.65 | 23.2% | < 0.001 |
| Crime rate | `crime_rate` | -4.18 | 21.6% | < 0.001 |
| Parks | `parks` | -338.67 | 15.4% | < 0.001 |
| Age | `age` | -0.12 | 14.2% | < 0.001 |
| Hospital beds | `n_hos_beds` | 0.67 | 1.1% | 0.016 |
| Rainfall | `rainfall` | -0.03 | 0.2% | 0.28 |
| Hotel rooms | `n_hot_rooms` | 0.04 | 0.1% | 0.60 |

## Combined model: rooms, poverty and parks

| Term | Coefficient | Significant at 5%? |
|---|---|---|
| Intercept | -1.22 | No |
| Number of rooms | 5.12 | Yes |
| Poor population proportion | -0.64 | Yes |
| Parks | -7.43 | **No** |

**R² = 64.2%, adjusted R² = 64.0%**

## Key findings

- **Rooms matter.** With the other two factors held constant, one more room is associated with a price about 5.12 units higher.
- **Poverty matters.** A one-unit rise in the poor population proportion is associated with a price about 0.64 units lower.
- **Parks add little here.** Parks are related to price on their own, but not significantly once rooms and poverty are included.

## Suggested model

```
Price = -1.48 + 5.11 × room_num - 0.64 × poor_prop
```

This two-factor model has an R² of 64.2%, the same as the three-factor model to one decimal place.

Adding `teachers` to rooms and poverty raises R² to 68.1%, so it is worth considering.

## Limitations
- The results show association, not cause.
- R² figures here are measured on the data used to fit the models.
- About 36% of price variation remains unexplained by the two-factor model.

## Tools
Microsoft Excel (correlation, descriptive statistics, regression).

