# Extended Methods Report

## Kolmogorov-Smirnov goodness-of-fit (secondary check to chi-square)
- two_digit KS-test vs uniform[0,100): D=0.0341, p=0.2253 -> consistent with uniform
- three_digit KS-test vs uniform[0,1000): D=0.0155, p=0.9763 -> consistent with uniform
- four_digit KS-test vs uniform[0,10000): D=0.0202, p=0.8352 -> consistent with uniform

## Shannon entropy (bits) vs. maximum possible entropy
A ratio near 1.0 indicates the distribution is close to maximally random.
- two_digit: entropy=6.567 bits, max=6.644 bits, ratio=0.9885
- three_digit: entropy=9.068 bits, max=9.966 bits, ratio=0.9099

## Homogeneity across time groupings (does the pattern differ by month/year/weekday?)
### By month
- four_digit position 0 by month: chi2=996.725, p=0.2839, dof=972, groups=109 -> distribution consistent across month [LOW SAMPLE WARNING]
- four_digit position 1 by month: chi2=973.660, p=0.4790, dof=972, groups=109 -> distribution consistent across month [LOW SAMPLE WARNING]
- four_digit position 2 by month: chi2=958.514, p=0.6149, dof=972, groups=109 -> distribution consistent across month [LOW SAMPLE WARNING]
- four_digit position 3 by month: chi2=962.836, p=0.5767, dof=972, groups=109 -> distribution consistent across month [LOW SAMPLE WARNING]

### By year
- four_digit position 0 by year: chi2=102.178, p=0.0560, dof=81, groups=10 -> distribution consistent across year [LOW SAMPLE WARNING]
- four_digit position 1 by year: chi2=74.663, p=0.6768, dof=81, groups=10 -> distribution consistent across year [LOW SAMPLE WARNING]
- four_digit position 2 by year: chi2=87.386, p=0.2942, dof=81, groups=10 -> distribution consistent across year [LOW SAMPLE WARNING]
- four_digit position 3 by year: chi2=68.571, p=0.8361, dof=81, groups=10 -> distribution consistent across year [LOW SAMPLE WARNING]

### By weekday
- four_digit position 0 by weekday: chi2=13.989, p=0.7298, dof=18, groups=3 -> distribution consistent across weekday
- four_digit position 1 by weekday: chi2=22.626, p=0.2054, dof=18, groups=3 -> distribution consistent across weekday
- four_digit position 2 by weekday: chi2=12.464, p=0.8224, dof=18, groups=3 -> distribution consistent across weekday
- four_digit position 3 by weekday: chi2=14.546, p=0.6928, dof=18, groups=3 -> distribution consistent across weekday

Interpretation: these test whether the draw's digit distribution shifts across months, years, or days of the week — a legitimate question for a physical or electronic draw mechanism, distinct from testing overall uniformity. As with the core chi-square tests, isolated significant results among many groups/positions tested are expected by chance and are not evidence of a real time-based pattern unless they replicate consistently.