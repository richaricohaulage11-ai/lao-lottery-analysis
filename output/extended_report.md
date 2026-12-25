# Extended Methods Report

## Kolmogorov-Smirnov goodness-of-fit (secondary check to chi-square)
- two_digit KS-test vs uniform[0,100): D=0.0336, p=0.2345 -> consistent with uniform
- three_digit KS-test vs uniform[0,1000): D=0.0160, p=0.9675 -> consistent with uniform
- four_digit KS-test vs uniform[0,10000): D=0.0224, p=0.7278 -> consistent with uniform

## Shannon entropy (bits) vs. maximum possible entropy
A ratio near 1.0 indicates the distribution is close to maximally random.
- two_digit: entropy=6.571 bits, max=6.644 bits, ratio=0.9890
- three_digit: entropy=9.074 bits, max=9.966 bits, ratio=0.9106

## Homogeneity across time groupings (does the pattern differ by month/year/weekday?)
### By month
- four_digit position 0 by month: chi2=1008.171, p=0.2667, dof=981, groups=110 -> distribution consistent across month [LOW SAMPLE WARNING]
- four_digit position 1 by month: chi2=981.262, p=0.4916, dof=981, groups=110 -> distribution consistent across month [LOW SAMPLE WARNING]
- four_digit position 2 by month: chi2=963.503, p=0.6489, dof=981, groups=110 -> distribution consistent across month [LOW SAMPLE WARNING]
- four_digit position 3 by month: chi2=977.631, p=0.5244, dof=981, groups=110 -> distribution consistent across month [LOW SAMPLE WARNING]

### By year
- four_digit position 0 by year: chi2=103.798, p=0.0448, dof=81, groups=10 -> distribution DIFFERS across year (p < 0.05) [LOW SAMPLE WARNING]
- four_digit position 1 by year: chi2=74.601, p=0.6786, dof=81, groups=10 -> distribution consistent across year [LOW SAMPLE WARNING]
- four_digit position 2 by year: chi2=86.475, p=0.3181, dof=81, groups=10 -> distribution consistent across year [LOW SAMPLE WARNING]
- four_digit position 3 by year: chi2=68.433, p=0.8390, dof=81, groups=10 -> distribution consistent across year [LOW SAMPLE WARNING]

### By weekday
- four_digit position 0 by weekday: chi2=13.973, p=0.7309, dof=18, groups=3 -> distribution consistent across weekday
- four_digit position 1 by weekday: chi2=21.508, p=0.2545, dof=18, groups=3 -> distribution consistent across weekday
- four_digit position 2 by weekday: chi2=12.454, p=0.8229, dof=18, groups=3 -> distribution consistent across weekday
- four_digit position 3 by weekday: chi2=14.959, p=0.6648, dof=18, groups=3 -> distribution consistent across weekday

Interpretation: these test whether the draw's digit distribution shifts across months, years, or days of the week — a legitimate question for a physical or electronic draw mechanism, distinct from testing overall uniformity. As with the core chi-square tests, isolated significant results among many groups/positions tested are expected by chance and are not evidence of a real time-based pattern unless they replicate consistently.