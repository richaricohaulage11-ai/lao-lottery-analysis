# Extended Methods Report

## Kolmogorov-Smirnov goodness-of-fit (secondary check to chi-square)
- two_digit KS-test vs uniform[0,100): D=0.0343, p=0.2169 -> consistent with uniform
- three_digit KS-test vs uniform[0,1000): D=0.0151, p=0.9818 -> consistent with uniform
- four_digit KS-test vs uniform[0,10000): D=0.0208, p=0.8072 -> consistent with uniform

## Shannon entropy (bits) vs. maximum possible entropy
A ratio near 1.0 indicates the distribution is close to maximally random.
- two_digit: entropy=6.570 bits, max=6.644 bits, ratio=0.9888
- three_digit: entropy=9.070 bits, max=9.966 bits, ratio=0.9101

## Homogeneity across time groupings (does the pattern differ by month/year/weekday?)
### By month
- four_digit position 0 by month: chi2=1007.449, p=0.2720, dof=981, groups=110 -> distribution consistent across month [LOW SAMPLE WARNING]
- four_digit position 1 by month: chi2=984.702, p=0.4608, dof=981, groups=110 -> distribution consistent across month [LOW SAMPLE WARNING]
- four_digit position 2 by month: chi2=962.655, p=0.6560, dof=981, groups=110 -> distribution consistent across month [LOW SAMPLE WARNING]
- four_digit position 3 by month: chi2=973.644, p=0.5602, dof=981, groups=110 -> distribution consistent across month [LOW SAMPLE WARNING]

### By year
- four_digit position 0 by year: chi2=103.798, p=0.0448, dof=81, groups=10 -> distribution DIFFERS across year (p < 0.05) [LOW SAMPLE WARNING]
- four_digit position 1 by year: chi2=74.294, p=0.6877, dof=81, groups=10 -> distribution consistent across year [LOW SAMPLE WARNING]
- four_digit position 2 by year: chi2=86.807, p=0.3093, dof=81, groups=10 -> distribution consistent across year [LOW SAMPLE WARNING]
- four_digit position 3 by year: chi2=67.559, p=0.8572, dof=81, groups=10 -> distribution consistent across year [LOW SAMPLE WARNING]

### By weekday
- four_digit position 0 by weekday: chi2=13.988, p=0.7299, dof=18, groups=3 -> distribution consistent across weekday
- four_digit position 1 by weekday: chi2=22.320, p=0.2181, dof=18, groups=3 -> distribution consistent across weekday
- four_digit position 2 by weekday: chi2=13.246, p=0.7768, dof=18, groups=3 -> distribution consistent across weekday
- four_digit position 3 by weekday: chi2=14.931, p=0.6667, dof=18, groups=3 -> distribution consistent across weekday

Interpretation: these test whether the draw's digit distribution shifts across months, years, or days of the week — a legitimate question for a physical or electronic draw mechanism, distinct from testing overall uniformity. As with the core chi-square tests, isolated significant results among many groups/positions tested are expected by chance and are not evidence of a real time-based pattern unless they replicate consistently.