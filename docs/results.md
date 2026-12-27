# Results

> **What's here:** every number. For the terms, see [Words](reference.md#words).

## HIPE

> **In short:** Gaussian allocation wins on every group, and the per-phase readings cut its error by 1.7 to 5.5 times. The neural network is second, the only other method to beat the proportional split on average. The per-phase readings also help the neural network, but less: its error falls from 11.4 to 8.4 W.

**Setup:** HIPE · trained on November 2017 · scored on December · settings chosen on October · error in W · seeds: preprocessing 1, neural network 0.

| Method | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | Mean | Mean while running |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Gaussian allocation, per-phase readings | 1.0 | 1.6 | 1.1 | 1.6 | 1.4 | 1.5 | 1.4 | 1.3 | 7.7 | 2.1 | 33 |
| Gaussian allocation | 2.7 | 2.8 | 2.2 | 8.7 | 7.4 | 6.5 | 6.0 | 5.9 | 13.4 | 6.2 | 101 |
| Gaussian allocation, 1 level per machine | 3.6 | 3.7 | 2.9 | 9.7 | 8.2 | 7.5 | 6.7 | 6.5 | 14.5 | 7.0 | 115 |
| Neural network, per-phase readings as input | 4.9 | 6.0 | 5.7 | 8.0 | 7.0 | 8.6 | 8.4 | 7.7 | 19.5 | 8.4 | 136 |
| Neural network, total only as input | 5.1 | 6.7 | 5.1 | 13.8 | 11.2 | 12.3 | 11.6 | 12.4 | 24.2 | 11.4 | 185 |
| Neural network, total and states as input | 12.8 | 12.4 | 19.7 | 17.7 | 12.5 | 13.3 | 11.8 | 10.0 | 23.2 | 14.8 | 234 |
| Hart-inspired | 72.6 | 54.5 | 45.9 | 46.5 | 39.1 | 44.4 | 41.3 | 39.4 | 62.4 | 49.6 | 789 |
| Baseline: guess 0 W | 73.2 | 55.3 | 47.4 | 48.4 | 40.7 | 46.6 | 43.4 | 41.3 | 66.7 | 51.4 | 820 |
| Baseline: equal split | 20.6 | 24.8 | 27.5 | 30.9 | 25.9 | 30.4 | 27.3 | 26.1 | 42.1 | 28.4 | 454 |
| Baseline: proportional split | 8.3 | 9.5 | 14.1 | 18.3 | 15.8 | 19.6 | 18.2 | 17.8 | 30.5 | 16.9 | 273 |

* **Gaussian allocation** is best on every group, and 3 levels per machine beat 1 on every group.
* **Per-phase readings** (`--phases`, [what they are](reference.md#per-phase-readings)): Gaussian allocation does better with them on every group, the neural network on every group but 4 (5.1 → 5.7 W). Every other row uses the total alone.
* **Beating the proportional split:** the neural network (total only) on every group and on average. With states, on groups 5 to 10 and on average.
* **Hart-inspired** estimates 97–100% of the on-samples, yet is barely better than guessing 0 W.
* **Mean while running:** the mean over groups of the error over only the seconds a machine draws power. See [Words](reference.md#words).
* **Group 10 is the hardest.** Its extra machine, the ChipPress, runs only in November and December, so October never shows its big loads. With the per-phase readings, the ChipPress is still off by 31 W, and the HighTemperatureOven by 15 W. Without group 10, the mean is 1.4 W.

## IMDELD

> **In short:** nothing does much better than a simple guess. Gaussian allocation does much worse.

**Setup:** IMDELD · 30% of its days held out for testing, picked at random · 3 splits (preprocessing seeds 1, 2 and 3) · error in kW, mean over the splits (lowest–highest).

| Method | 6 machines | 8 machines |
|---|---|---|
| Gaussian allocation | 33.8 (31.6–35.5) | 29.0 (26.9–31.4) |
| Neural network, total only as input | 19.9 (19.4–20.4) | 20.1 (15.7–22.6) |
| Neural network, total and states as input | 21.7 (21.0–22.7) | 17.0 (16.2–18.3) |
| Hart-inspired | 20.1 (19.4–20.8) | 20.4 (20.0–20.8) |
| Baseline: guess 0 W | 20.1 (19.4–20.8) | 20.4 (20.0–20.9) |
| Baseline: equal split | 24.3 (23.5–25.1) | 19.0 (18.8–19.3) |
| Baseline: proportional split | 38.9 (37.4–40.3) | 32.4 (31.6–33.9) |

* **Against the best baseline** (guess 0 W on 6 machines, the equal split on 8), split by split:
  * the network with states, on 8 machines, wins all 3, by 3%, 15% and 14%.
  * the network with the total only, on 6 machines, wins all 3, by 2% or less.
* **Gaussian allocation** is 30–70% worse than guessing 0 W, and the proportional split worse still. Both learn each machine's power from the total, which can't work when the machines switch together. [Why IMDELD cannot be split](limits.md#why-imdeld-cannot-be-split).
* **One split can mislead:** the network with the total only scores 15.7 kW on 8 machines with split 1, and 22–23 kW with the other two.
* **Hart-inspired** gives an estimate for 45–84% of the on-samples, yet is no better than guessing 0 W.

## Older: the one-week release

> **In short:** the same picture on HIPE. On IMDELD, nothing reliably beats guessing 0 W.

**Setup:**
* HIPE's one-week release (23 to 30 Oct 2017), with random hours held out for testing.
* Older method versions: 1 level per machine in Gaussian allocation, and the neural network's original training. The network's and Gaussian allocation's estimates were not yet scaled to add up to the total. Hart-inspired had a looser switch-off check. The proportional split had no fix for machines estimated at 0 W.
* Error in kW, mean ± spread over 3 splits (preprocessing seeds 1, 2 and 3).

| Method | HIPE, 9 | IMDELD, 6 | IMDELD, 8 |
|---|---|---|---|
| Gaussian allocation | 0.021 ± 0.014 | 37.6 ± 1.5 | 31.7 ± 3.2 |
| Neural network, total only | 0.039 ± 0.019 | 20.9 ± 2.9 | 22.8 ± 0.8 |
| Neural network, total and states | 0.055 ± 0.015 | 26.6 ± 1.9 | 24.3 ± 3.4 |
| Hart-inspired (estimates only 7–17% of the on-samples) | 0.055 ± 0.016 | 19.9 ± 0.8 | 20.4 ± 0.4 |
| Baseline: guess 0 W | 0.055 ± 0.016 | 19.9 ± 0.8 | 20.4 ± 0.4 |
| Baseline: equal split | 0.039 ± 0.016 | 24.1 ± 1.0 | 19.0 ± 0.2 |
| Baseline: proportional split | 0.036 ± 0.012 | 37.4 ± 2.2 | 32.5 ± 3.5 |

* **The spread** mostly reflects which hours or days were held out.
* **HIPE, 24 cases** (groups 2–9 × 3 splits). Cases where each method beats the best baseline:
  * Gaussian allocation: all 24;
  * neural network (total only): 5;
  * neural network (with states): 3.
