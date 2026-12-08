# Extended Methods Report

## Kolmogorov-Smirnov goodness-of-fit (secondary check to chi-square)
- two_digit KS-test vs uniform[0,100): D=0.0334, p=0.2435 -> consistent with uniform
- three_digit KS-test vs uniform[0,1000): D=0.0154, p=0.9783 -> consistent with uniform
- four_digit KS-test vs uniform[0,10000): D=0.0207, p=0.8098 -> consistent with uniform

## Shannon entropy (bits) vs. maximum possible entropy
A ratio near 1.0 indicates the distribution is close to maximally random.
- two_digit: entropy=6.568 bits, max=6.644 bits, ratio=0.9886
- three_digit: entropy=9.067 bits, max=9.966 bits, ratio=0.9098

## Homogeneity across time groupings (does the pattern differ by month/year/weekday?)
### By month
- four_digit position 0 by month: chi2=1005.008, p=0.2902, dof=981, groups=110 -> distribution consistent across month [LOW SAMPLE WARNING]
- four_digit position 1 by month: chi2=982.664, p=0.4790, dof=981, groups=110 -> distribution consistent across month [LOW SAMPLE WARNING]
- four_digit position 2 by month: chi2=966.403, p=0.6240, dof=981, groups=110 -> distribution consistent across month [LOW SAMPLE WARNING]
- four_digit position 3 by month: chi2=970.944, p=0.5842, dof=981, groups=110 -> distribution consistent across month [LOW SAMPLE WARNING]

### By year
- four_digit position 0 by year: chi2=102.936, p=0.0505, dof=81, groups=10 -> distribution consistent across year [LOW SAMPLE WARNING]
- four_digit position 1 by year: chi2=75.197, p=0.6608, dof=81, groups=10 -> distribution consistent across year [LOW SAMPLE WARNING]
- four_digit position 2 by year: chi2=87.926, p=0.2805, dof=81, groups=10 -> distribution consistent across year [LOW SAMPLE WARNING]
- four_digit position 3 by year: chi2=66.879, p=0.8704, dof=81, groups=10 -> distribution consistent across year [LOW SAMPLE WARNING]

### By weekday
- four_digit position 0 by weekday: chi2=13.920, p=0.7343, dof=18, groups=3 -> distribution consistent across weekday
- four_digit position 1 by weekday: chi2=22.348, p=0.2169, dof=18, groups=3 -> distribution consistent across weekday
- four_digit position 2 by weekday: chi2=13.165, p=0.7817, dof=18, groups=3 -> distribution consistent across weekday
- four_digit position 3 by weekday: chi2=14.985, p=0.6630, dof=18, groups=3 -> distribution consistent across weekday

Interpretation: these test whether the draw's digit distribution shifts across months, years, or days of the week — a legitimate question for a physical or electronic draw mechanism, distinct from testing overall uniformity. As with the core chi-square tests, isolated significant results among many groups/positions tested are expected by chance and are not evidence of a real time-based pattern unless they replicate consistently.