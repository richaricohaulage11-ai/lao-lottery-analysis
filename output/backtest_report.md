# Backtest Report

Every strategy is walk-forward (no lookahead) and compared to the theoretical fair-game expectation and to a random-baseline control. A strategy only has a demonstrated edge if its 95% confidence interval excludes the fair-game expected hit rate.

## Target: two_digit
- [random_baseline on two_digit] draws=907, k=5, hits=48/907 (5.29%), expected under fairness=5.00%, 95% CI=(3.93%, 6.96%), ROI=-4.7% -> NOT statistically distinguishable from the random baseline (consistent with no real edge)
- [hot_numbers on two_digit] draws=907, k=5, hits=45/907 (4.96%), expected under fairness=5.00%, 95% CI=(3.64%, 6.58%), ROI=-10.7% -> NOT statistically distinguishable from the random baseline (consistent with no real edge)
- [cold_numbers on two_digit] draws=907, k=5, hits=50/907 (5.51%), expected under fairness=5.00%, 95% CI=(4.12%, 7.20%), ROI=-0.8% -> NOT statistically distinguishable from the random baseline (consistent with no real edge)
- [last_draw_repeat on two_digit] draws=907, k=5, hits=46/907 (5.07%), expected under fairness=5.00%, 95% CI=(3.74%, 6.71%), ROI=-8.7% -> NOT statistically distinguishable from the random baseline (consistent with no real edge)
- [golden_ratio_sequence on two_digit] draws=907, k=5, hits=50/907 (5.51%), expected under fairness=5.00%, 95% CI=(4.12%, 7.20%), ROI=-0.8% -> NOT statistically distinguishable from the random baseline (consistent with no real edge)

## Target: three_digit
- [random_baseline on three_digit] draws=907, k=5, hits=2/907 (0.22%), expected under fairness=0.50%, 95% CI=(0.03%, 0.79%), ROI=-96.0% -> NOT statistically distinguishable from the random baseline (consistent with no real edge)
- [hot_numbers on three_digit] draws=907, k=5, hits=4/907 (0.44%), expected under fairness=0.50%, 95% CI=(0.12%, 1.13%), ROI=-92.1% -> NOT statistically distinguishable from the random baseline (consistent with no real edge)
- [cold_numbers on three_digit] draws=907, k=5, hits=3/907 (0.33%), expected under fairness=0.50%, 95% CI=(0.07%, 0.96%), ROI=-94.0% -> NOT statistically distinguishable from the random baseline (consistent with no real edge)
- [last_draw_repeat on three_digit] draws=907, k=5, hits=6/907 (0.66%), expected under fairness=0.50%, 95% CI=(0.24%, 1.43%), ROI=-88.1% -> NOT statistically distinguishable from the random baseline (consistent with no real edge)
- [golden_ratio_sequence on three_digit] draws=907, k=5, hits=0/907 (0.00%), expected under fairness=0.50%, 95% CI=(0.00%, 0.41%), ROI=-100.0% -> statistically distinguishable from the random baseline

## Verdict
One or more non-baseline strategies showed a statistically significant deviation from the fair-game expectation in this sample. Given multiple strategies and targets were tested, check whether this survives correction for multiple comparisons and whether it replicates on an independent, later sample before drawing any conclusion — a single significant result among several tests is exactly what chance alone would occasionally produce.