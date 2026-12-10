# Extended Methods Report

## Kolmogorov-Smirnov goodness-of-fit (secondary check to chi-square)
- two_digit KS-test vs uniform[0,100): D=0.0336, p=0.2366 -> consistent with uniform
- three_digit KS-test vs uniform[0,1000): D=0.0147, p=0.9856 -> consistent with uniform
- four_digit KS-test vs uniform[0,10000): D=0.0206, p=0.8141 -> consistent with uniform

## Shannon entropy (bits) vs. maximum possible entropy
A ratio near 1.0 indicates the distribution is close to maximally random.
- two_digit: entropy=6.569 bits, max=6.644 bits, ratio=0.9887
- three_digit: entropy=9.067 bits, max=9.966 bits, ratio=0.9099

## Homogeneity across time groupings (does the pattern differ by month/year/weekday?)
### By month
- four_digit position 0 by month: chi2=1003.330, p=0.3031, dof=981, groups=110 -> distribution consistent across month [LOW SAMPLE WARNING]
- four_digit position 1 by month: chi2=981.216, p=0.4920, dof=981, groups=110 -> distribution consistent across month [LOW SAMPLE WARNING]
- four_digit position 2 by month: chi2=965.339, p=0.6332, dof=981, groups=110 -> distribution consistent across month [LOW SAMPLE WARNING]
- four_digit position 3 by month: chi2=976.299, p=0.5364, dof=981, groups=110 -> distribution consistent across month [LOW SAMPLE WARNING]

### By year
- four_digit position 0 by year: chi2=101.386, p=0.0623, dof=81, groups=10 -> distribution consistent across year [LOW SAMPLE WARNING]
- four_digit position 1 by year: chi2=75.129, p=0.6628, dof=81, groups=10 -> distribution consistent across year [LOW SAMPLE WARNING]
- four_digit position 2 by year: chi2=87.608, p=0.2885, dof=81, groups=10 -> distribution consistent across year [LOW SAMPLE WARNING]
- four_digit position 3 by year: chi2=67.125, p=0.8657, dof=81, groups=10 -> distribution consistent across year [LOW SAMPLE WARNING]

### By weekday
- four_digit position 0 by weekday: chi2=13.835, p=0.7398, dof=18, groups=3 -> distribution consistent across weekday
- four_digit position 1 by weekday: chi2=22.122, p=0.2266, dof=18, groups=3 -> distribution consistent across weekday
- four_digit position 2 by weekday: chi2=13.470, p=0.7629, dof=18, groups=3 -> distribution consistent across weekday
- four_digit position 3 by weekday: chi2=14.934, p=0.6665, dof=18, groups=3 -> distribution consistent across weekday

Interpretation: these test whether the draw's digit distribution shifts across months, years, or days of the week — a legitimate question for a physical or electronic draw mechanism, distinct from testing overall uniformity. As with the core chi-square tests, isolated significant results among many groups/positions tested are expected by chance and are not evidence of a real time-based pattern unless they replicate consistently.