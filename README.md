# Wage Determinants in Ethiopia (2022)

Statistical and econometric report analyzing monthly net wage determinants in Ethiopia (2022) using World Bank survey data (871 cleaned observations, outliers filtered via Tukey fences).

## Authors
- Léo Bacon
- Gaspard Bouchet
- Morgane Danguy

## Scope & Methodology
- Descriptive statistics, ANOVA, variance tests, and Welch's t-tests across quantitative and qualitative variables.
- Semi-logarithmic OLS regressions (ln(Wage)) with linear and quadratic specifications (Age², Hours²) on N = 711 observations (R² = 0.2602 and R² = 0.2736).

## Key Takeaways
- **Education:** Completed university is associated with significantly higher wages relative to no formal education.
- **Sector:** Skilled & tech roles earn substantially more than primary & craft sectors.
- **Gender:** Men earn significantly more on average than women in the sample.
- **Non-linear effects:** Concave wage profiles for age (peak around 45) and weekly hours (peak around 72h in the quadratic model).
- **Firm size:** Negative coefficient in the regression, discussed in light of high turnover in large manufacturing firms.

## Repository Contents
- `Wage Determinants in Ethiopia (2022).pdf` — Final report (in French).
