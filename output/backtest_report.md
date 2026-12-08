# Backtest Report

Every strategy is walk-forward (no lookahead) and compared to the theoretical fair-game expectation and to a random-baseline control. A strategy only has a demonstrated edge if its 95% confidence interval excludes the fair-game expected hit rate.

## Target: two_digit
- [random_baseline on two_digit] draws=901, k=5, hits=40/901 (4.44%), expected under fairness=5.00%, 95% CI=(3.19%, 6.00%), ROI=-20.1% -> NOT statistically distinguishable from the random baseline (consistent with no real edge)
- [hot_numbers on two_digit] draws=901, k=5, hits=44/901 (4.88%), expected under fairness=5.00%, 95% CI=(3.57%, 6.50%), ROI=-12.1% -> NOT statistically distinguishable from the random baseline (consistent with no real edge)
- [cold_numbers on two_digit] draws=901, k=5, hits=50/901 (5.55%), expected under fairness=5.00%, 95% CI=(4.15%, 7.25%), ROI=-0.1% -> NOT statistically distinguishable from the random baseline (consistent with no real edge)
- [last_draw_repeat on two_digit] draws=901, k=5, hits=45/901 (4.99%), expected under fairness=5.00%, 95% CI=(3.67%, 6.63%), ROI=-10.1% -> NOT statistically distinguishable from the random baseline (consistent with no real edge)
- [golden_ratio_sequence on two_digit] draws=901, k=5, hits=50/901 (5.55%), expected under fairness=5.00%, 95% CI=(4.15%, 7.25%), ROI=-0.1% -> NOT statistically distinguishable from the random baseline (consistent with no real edge)

## Target: three_digit
- [random_baseline on three_digit] draws=901, k=5, hits=4/901 (0.44%), expected under fairness=0.50%, 95% CI=(0.12%, 1.13%), ROI=-92.0% -> NOT statistically distinguishable from the random baseline (consistent with no real edge)
- [hot_numbers on three_digit] draws=901, k=5, hits=4/901 (0.44%), expected under fairness=0.50%, 95% CI=(0.12%, 1.13%), ROI=-92.0% -> NOT statistically distinguishable from the random baseline (consistent with no real edge)
- [cold_numbers on three_digit] draws=901, k=5, hits=3/901 (0.33%), expected under fairness=0.50%, 95% CI=(0.07%, 0.97%), ROI=-94.0% -> NOT statistically distinguishable from the random baseline (consistent with no real edge)
- [last_draw_repeat on three_digit] draws=901, k=5, hits=6/901 (0.67%), expected under fairness=0.50%, 95% CI=(0.24%, 1.44%), ROI=-88.0% -> NOT statistically distinguishable from the random baseline (consistent with no real edge)
- [golden_ratio_sequence on three_digit] draws=901, k=5, hits=0/901 (0.00%), expected under fairness=0.50%, 95% CI=(0.00%, 0.41%), ROI=-100.0% -> statistically distinguishable from the random baseline

## Verdict
One or more non-baseline strategies showed a statistically significant deviation from the fair-game expectation in this sample. Given multiple strategies and targets were tested, check whether this survives correction for multiple comparisons and whether it replicates on an independent, later sample before drawing any conclusion — a single significant result among several tests is exactly what chance alone would occasionally produce.