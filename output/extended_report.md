# Extended Methods Report

## Kolmogorov-Smirnov goodness-of-fit (secondary check to chi-square)
- two_digit KS-test vs uniform[0,100): D=0.0321, p=0.2804 -> consistent with uniform
- three_digit KS-test vs uniform[0,1000): D=0.0173, p=0.9353 -> consistent with uniform
- four_digit KS-test vs uniform[0,10000): D=0.0226, p=0.7123 -> consistent with uniform

## Shannon entropy (bits) vs. maximum possible entropy
A ratio near 1.0 indicates the distribution is close to maximally random.
- two_digit: entropy=6.572 bits, max=6.644 bits, ratio=0.9891
- three_digit: entropy=9.079 bits, max=9.966 bits, ratio=0.9110

## Homogeneity across time groupings (does the pattern differ by month/year/weekday?)
### By month
- four_digit position 0 by month: chi2=1006.249, p=0.2809, dof=981, groups=110 -> distribution consistent across month [LOW SAMPLE WARNING]
- four_digit position 1 by month: chi2=980.685, p=0.4968, dof=981, groups=110 -> distribution consistent across month [LOW SAMPLE WARNING]
- four_digit position 2 by month: chi2=967.571, p=0.6139, dof=981, groups=110 -> distribution consistent across month [LOW SAMPLE WARNING]
- four_digit position 3 by month: chi2=972.943, p=0.5664, dof=981, groups=110 -> distribution consistent across month [LOW SAMPLE WARNING]

### By year
- four_digit position 0 by year: chi2=103.921, p=0.0440, dof=81, groups=10 -> distribution DIFFERS across year (p < 0.05) [LOW SAMPLE WARNING]
- four_digit position 1 by year: chi2=73.321, p=0.7159, dof=81, groups=10 -> distribution consistent across year [LOW SAMPLE WARNING]
- four_digit position 2 by year: chi2=86.494, p=0.3176, dof=81, groups=10 -> distribution consistent across year [LOW SAMPLE WARNING]
- four_digit position 3 by year: chi2=65.601, p=0.8931, dof=81, groups=10 -> distribution consistent across year [LOW SAMPLE WARNING]

### By weekday
- four_digit position 0 by weekday: chi2=14.441, p=0.7000, dof=18, groups=3 -> distribution consistent across weekday
- four_digit position 1 by weekday: chi2=21.300, p=0.2645, dof=18, groups=3 -> distribution consistent across weekday
- four_digit position 2 by weekday: chi2=12.088, p=0.8427, dof=18, groups=3 -> distribution consistent across weekday
- four_digit position 3 by weekday: chi2=14.648, p=0.6859, dof=18, groups=3 -> distribution consistent across weekday

Interpretation: these test whether the draw's digit distribution shifts across months, years, or days of the week — a legitimate question for a physical or electronic draw mechanism, distinct from testing overall uniformity. As with the core chi-square tests, isolated significant results among many groups/positions tested are expected by chance and are not evidence of a real time-based pattern unless they replicate consistently.