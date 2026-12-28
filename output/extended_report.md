# Extended Methods Report

## Kolmogorov-Smirnov goodness-of-fit (secondary check to chi-square)
- two_digit KS-test vs uniform[0,100): D=0.0328, p=0.2603 -> consistent with uniform
- three_digit KS-test vs uniform[0,1000): D=0.0164, p=0.9583 -> consistent with uniform
- four_digit KS-test vs uniform[0,10000): D=0.0221, p=0.7406 -> consistent with uniform

## Shannon entropy (bits) vs. maximum possible entropy
A ratio near 1.0 indicates the distribution is close to maximally random.
- two_digit: entropy=6.571 bits, max=6.644 bits, ratio=0.9891
- three_digit: entropy=9.077 bits, max=9.966 bits, ratio=0.9108

## Homogeneity across time groupings (does the pattern differ by month/year/weekday?)
### By month
- four_digit position 0 by month: chi2=1006.161, p=0.2815, dof=981, groups=110 -> distribution consistent across month [LOW SAMPLE WARNING]
- four_digit position 1 by month: chi2=982.104, p=0.4841, dof=981, groups=110 -> distribution consistent across month [LOW SAMPLE WARNING]
- four_digit position 2 by month: chi2=964.732, p=0.6384, dof=981, groups=110 -> distribution consistent across month [LOW SAMPLE WARNING]
- four_digit position 3 by month: chi2=975.345, p=0.5449, dof=981, groups=110 -> distribution consistent across month [LOW SAMPLE WARNING]

### By year
- four_digit position 0 by year: chi2=103.428, p=0.0472, dof=81, groups=10 -> distribution DIFFERS across year (p < 0.05) [LOW SAMPLE WARNING]
- four_digit position 1 by year: chi2=74.795, p=0.6729, dof=81, groups=10 -> distribution consistent across year [LOW SAMPLE WARNING]
- four_digit position 2 by year: chi2=86.537, p=0.3165, dof=81, groups=10 -> distribution consistent across year [LOW SAMPLE WARNING]
- four_digit position 3 by year: chi2=68.437, p=0.8389, dof=81, groups=10 -> distribution consistent across year [LOW SAMPLE WARNING]

### By weekday
- four_digit position 0 by weekday: chi2=14.349, p=0.7061, dof=18, groups=3 -> distribution consistent across weekday
- four_digit position 1 by weekday: chi2=21.235, p=0.2677, dof=18, groups=3 -> distribution consistent across weekday
- four_digit position 2 by weekday: chi2=12.673, p=0.8106, dof=18, groups=3 -> distribution consistent across weekday
- four_digit position 3 by weekday: chi2=14.839, p=0.6730, dof=18, groups=3 -> distribution consistent across weekday

Interpretation: these test whether the draw's digit distribution shifts across months, years, or days of the week — a legitimate question for a physical or electronic draw mechanism, distinct from testing overall uniformity. As with the core chi-square tests, isolated significant results among many groups/positions tested are expected by chance and are not evidence of a real time-based pattern unless they replicate consistently.