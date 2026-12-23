# Backtest Report

Every strategy is walk-forward (no lookahead) and compared to the theoretical fair-game expectation and to a random-baseline control. A strategy only has a demonstrated edge if its 95% confidence interval excludes the fair-game expected hit rate.

## Target: two_digit
- [random_baseline on two_digit] draws=905, k=5, hits=53/905 (5.86%), expected under fairness=5.00%, 95% CI=(4.42%, 7.59%), ROI=+5.4% -> NOT statistically distinguishable from the random baseline (consistent with no real edge)
- [hot_numbers on two_digit] draws=905, k=5, hits=44/905 (4.86%), expected under fairness=5.00%, 95% CI=(3.55%, 6.47%), ROI=-12.5% -> NOT statistically distinguishable from the random baseline (consistent with no real edge)
- [cold_numbers on two_digit] draws=905, k=5, hits=50/905 (5.52%), expected under fairness=5.00%, 95% CI=(4.13%, 7.22%), ROI=-0.6% -> NOT statistically distinguishable from the random baseline (consistent with no real edge)
- [last_draw_repeat on two_digit] draws=905, k=5, hits=45/905 (4.97%), expected under fairness=5.00%, 95% CI=(3.65%, 6.60%), ROI=-10.5% -> NOT statistically distinguishable from the random baseline (consistent with no real edge)
- [golden_ratio_sequence on two_digit] draws=905, k=5, hits=50/905 (5.52%), expected under fairness=5.00%, 95% CI=(4.13%, 7.22%), ROI=-0.6% -> NOT statistically distinguishable from the random baseline (consistent with no real edge)

## Target: three_digit
- [random_baseline on three_digit] draws=905, k=5, hits=1/905 (0.11%), expected under fairness=0.50%, 95% CI=(0.00%, 0.61%), ROI=-98.0% -> NOT statistically distinguishable from the random baseline (consistent with no real edge)
- [hot_numbers on three_digit] draws=905, k=5, hits=4/905 (0.44%), expected under fairness=0.50%, 95% CI=(0.12%, 1.13%), ROI=-92.0% -> NOT statistically distinguishable from the random baseline (consistent with no real edge)
- [cold_numbers on three_digit] draws=905, k=5, hits=3/905 (0.33%), expected under fairness=0.50%, 95% CI=(0.07%, 0.97%), ROI=-94.0% -> NOT statistically distinguishable from the random baseline (consistent with no real edge)
- [last_draw_repeat on three_digit] draws=905, k=5, hits=6/905 (0.66%), expected under fairness=0.50%, 95% CI=(0.24%, 1.44%), ROI=-88.1% -> NOT statistically distinguishable from the random baseline (consistent with no real edge)
- [golden_ratio_sequence on three_digit] draws=905, k=5, hits=0/905 (0.00%), expected under fairness=0.50%, 95% CI=(0.00%, 0.41%), ROI=-100.0% -> statistically distinguishable from the random baseline

## Verdict
One or more non-baseline strategies showed a statistically significant deviation from the fair-game expectation in this sample. Given multiple strategies and targets were tested, check whether this survives correction for multiple comparisons and whether it replicates on an independent, later sample before drawing any conclusion — a single significant result among several tests is exactly what chance alone would occasionally produce.