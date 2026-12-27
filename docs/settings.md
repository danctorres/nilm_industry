# How the settings were chosen

> **In short:** everything but Gaussian allocation's number of levels was chosen on October. The numbers are means over HIPE groups 2 to 10.

## Training rows: 19,600, drawn at random

October error (W) of the methods that learn from the training rows. A range is two network seeds (per-range rows) or two draws (random rows). The network always takes the same number of steps: 2000 epochs on 1,960 rows, 200 on 19,600.

| Training rows | Gaussian allocation | Network, total only | Network, total and states | Proportional split |
|---|---|---|---|---|
| 490 from each of 4 power ranges (before) | 6.05 | 14.6 | 18.2 | 23.0 |
| 4,900 from each of 4 power ranges | 6.02 | 14.1 | 15.4–16.2 | 22.5 |
| 1,960 at random | 6.21 | 14.8 | 18.5 | 21.3 |
| **19,600 at random** | 6.08–6.14 | 13.3–13.6 | 12.5–13.1 | 19.5–19.6 |

* **Why at random:** the per-range draw gave the rare peaks as many rows as the common low totals, but most test seconds are low totals. It takes both more rows and the random draw for the network to gain.
* **More than 19,600 doesn't help the network** (one draw each, same number of steps): 39,200 rows give 13.3 (total only) and 12.9 (with states), 98,000 rows 13.6 and 13.8. Both are inside or above the 19,600 range.
* **Gaussian allocation** barely changes either way.
* **Where the error is left:** in seconds where several of the big ovens run together, which the total alone can't split. On group 10, December seconds whose on/off combination is not among the 1,960 earlier training rows (17%) carried 12 of allocation's 14 W and 22 of the network's 28 W. Many of those combinations never occur in November, so no number of November rows covers them.
* **December agrees** (mean over groups, W): Gaussian allocation 6.4 → 6.2, network 13.1 → 11.4 (total only) and 19.2 → 14.8 (with states), proportional split 17.2 → 16.9. With states, the network is better than total only in October but not in December.
* **Other settings** were chosen with the earlier 1,960 rows, unless noted.

## Gaussian allocation: 3 levels per machine

* **Against 1 level:** error −11 to −57% on every group in October, and −7 to −27% in December.
* **Each machine its own number of levels, picked by BIC** (a fit score that penalises extra parameters, formerly `--components auto`): barely better in October (6.07 W against 6.14 W), but worse in December (8.1 W against 6.2 W; group 10: 32.0 W against 13.4 W). So 3 levels for every machine was kept, and this one choice was not made on October alone. The option was then removed.

## Gaussian allocation: per-phase readings

October error (W) with each set of readings. In brackets: each level's spread kept per reading, ignoring how the readings move together.

| Readings | Group 3 | Group 6 | Group 9 |
|---|---|---|---|
| Total active power (without `--phases`) | 2.53 | 8.68 | 8.71 |
| Total active and reactive power | 2.99 (2.54) | 4.34 (4.64) | 4.93 |
| Active power per phase | 1.11 (1.31) | 2.41 (2.95) | 2.92 |
| Active power per phase, total reactive power | 1.18 (1.68) | 2.02 (2.80) | 2.61 |
| **Active and reactive power per phase** (`--phases`) | **0.97** (1.43) | **1.54** (2.59) | **1.77** (4.03) |

* **Why it works** (from each machine's own meter, November): the ovens differ in the phases they load, their reactive power, or both. The SolderingOven and the VacuumOven share L2 and L3, so mainly their reactive power separates them.
  * **HighTemperatureOven:** reactive power that grows with its heating, of opposite sign on L1 and L3 (+4.8 and −4.2 kvar).
  * **SolderingOven:** draws only on L2 and L3, with flat reactive power (about −400 var).
  * **VacuumOven:** heats on L2 and L3, with reactive power about −1.4 × its active power.
  * **The steady machines** have their own signatures. VacuumPump1 draws 422, 515 and −68 W on the three phases.
  * **In group 9,** the two big ovens' errors fall from 22.9 and 23.5 W to 2.7 and 2.9 W.
* **Negative readings must stay:** with each level's per-phase power clipped at 0, group 9 got worse (10.9 W).
* **Every group gains.** October, groups 2 to 10: 0.34, 0.97, 0.91, 1.44, 1.54, 1.81, 1.84, 1.77 and 1.74 W, a mean of 1.37 W against 6.14 W. December: [Results on HIPE](results.md#hipe).
* **Slower:** 5 min to fit and estimate group 9 or 10, 4 times as long as the total alone, and 2.3 GB of memory.

## Neural network

| Setting | Now | Before |
|---|---|---|
| Training | Adam, batches of 64 rows, learning rate 0.01 → 0 over 200 epochs | plain gradient descent, one row at a time |
| Hidden units | 64 | N + 1 |
| Weight decay | 0.1 (total only), 0.01 (with states) | none |
| Runs | average of 5 | the one with the lowest training loss |

Change against before, measured with the earlier 1,960 training rows and 2000 epochs:

| Input | October error | December error | October NDE | December NDE |
|---|---|---|---|---|
| Total only | −19% | −8% | −13% | −21% |
| Total and states | −60% | −29% | −76% | −32% |

* **Why weight decay:** with the total as its only input, the network over-fitted the earlier 1,960 training rows. Without decay, its NDE got worse instead of better. With 19,600 rows, 10 times less decay was still worse.
* **Why average the runs:** with the states as input, many different splits of the total fit the training data equally well, so each run picks its own. Averaging evens this out.
  * Before averaging (one-week tests), results moved with the seed. HIPE group 9: 53 ± 5 W with the states, 36 ± 1 W with the total only. IMDELD group 6, total only: 25 ± 6 kW, against 20.5 kW for guessing 0.
  * **So compare the neural network over several seeds.**

## Neural network: per-phase readings

October error (W), mean over seeds 0, 1 and 2 (lowest–highest).

| Input | Group 3 | Group 6 | Group 9 | Mean |
|---|---|---|---|---|
| Total (`--mode plain`) | 5.65 (5.39–5.98) | 14.27 (14.12–14.52) | 22.24 (22.06–22.55) | 14.1 |
| **Per-phase readings** (`--mode plain --phases`) | **4.22** (3.95–4.71) | **7.76** (7.70–7.87) | **13.26** (13.10–13.42) | **8.4** |
| Total and states (`--mode state`) | 9.17 (7.96–10.42) | 13.79 (13.43–14.46) | 15.05 (14.36–16.20) | 12.7 |
| Per-phase readings and states (`--mode state --phases`) | 6.97 (6.60–7.44) | 13.21 (12.00–14.32) | 17.88 (15.19–21.67) | 12.7 |

* **Without the states, the readings help** on every group and every seed. In December, 11.4 → 8.4 W, better on 8 of 9 groups (group 4: 5.1 → 5.7 W).
* **Why:** without the states, the network must read from its input alone which machines draw what. The 6 readings say more about that than the total.
* **With the states, no gain** on average, and group 9 gets worse on two of the three seeds.
* **Still behind Gaussian allocation from the total alone** (6.2 W in December). The target is still the total active power: only the input changed.

## Tried and dropped

* **The polynomial model** (from the dissertation): deleted, as it did worse than the proportional split. Each machine's power was a cubic of the total, fitted by six optimisers (particle swarm, genetic algorithm, simulated annealing, ant colony, gradient descent, Newton).
  * **December, HIPE:** 19.0 W fitted to all samples at once, 42.9 W sample by sample (the dissertation's version), against 16.9 W for the proportional split. It beat the split only on groups 4 and 8, by 0.03 W on 8.
  * **IMDELD, 6 machines:** 17.5 kW (14.5–22.3) against 20.1 kW for guessing 0 W, a win smaller than the spread between splits.
  * **Why it can't do better:** it is the neural network with each curve fixed to a cubic, and its estimates don't add up to the total. The network already does better (11.4 W).
  * **Sample by sample** solved one equation in 4 × N unknowns at each second, then averaged the answers, so the optimiser comparison measured convergence speed, not the model. Tuning the optimisers didn't help.
  * **Code:** the last commit with it is [`d98f43a`](https://github.com/danctorres/nilm_industry/tree/d98f43a). The dissertation's own version is at [`09fa8a6`](https://github.com/danctorres/nilm_industry/tree/09fa8a6).
* **Smoothing Gaussian allocation's estimates over time:** only 6% better, not worth the code. Re-tested with the 19,600 training rows as a Kalman smoother (each machine's power drifts around its mean): −6 to −8% against 1 level per machine in October, but still worse than 3 levels second by second (group 9: 9.47 W against 8.71 W).
* **Tracking each machine's power level over time:** no better. Re-tested with the 19,600 training rows (exact forward-backward, one chance per second that a machine changes level): 6.19 W at best in October, against 6.14 W. Neighbouring seconds don't reveal a machine's level any better than the second itself. They only make wrong guesses more confident.
  * **What it could gain:** told each machine's true level, Gaussian allocation's October error would fall from 6.14 to 1.6 W.
  * **Why it doesn't:** the ovens' levels are wide (the soldering oven heats at 2,980 ± 1,520 W) and change every 36 s to 5 min, so a level held from one second to the next says little.
* **Fitting Gaussian allocation's curves with another optimiser** (for example particle swarm instead of EM): not built. Even the best possible curves, fitted from each machine's own meter, only bring the October error from 6.14 to 5.77 W. Any optimiser working from the totals would gain less. Most of the error comes from not knowing each machine's level.
* **Estimating with the median instead of the mean** (the score is the absolute error, which the median minimises): worse. October, groups 3, 6 and 9: the mean gives 6.64 W, the median 6.76 W, the single most likely combination of levels 7.07 W. A split that minimises the absolute error and still adds up to the total gives 2.68 W against 2.53 W on group 3, the only group it was fast enough to run.
  * **Why:** the levels overlap. When the most likely level is wrong, averaging over the levels costs less than picking one.
  * Also worse while running: 74.9 W against 73.5 W.
* **Following each machine's power from second to second:** much worse. A jump in the total goes to the machine that moved and the others stay put, with 3 levels and drift within a level, filtered forward or both ways. October: 2.58 W against 2.53 W on group 3, 13–15 W against 8.7 W on groups 6 and 9.
  * **What it could gain:** in 94–97% of the seconds where the total moves more than 20 W, one machine makes over 90% of the move.
  * **Why it doesn't:** the change in the total says how the split changed, not what it is, so errors add up. Started from the true powers and following only the changes, group 9's error grows to 4.25 W after 5 min and 11.9 W after a day. Small, slow ramps go to the wrong machine and stay there. With the drift fitted on the meters it is still 14.5–15.8 W.
* **Level weights that depend on how long the machine has been on:** not built, since the per-phase readings do the same job better. Each machine had its own level weights for each band of time since it switched on (10 s, 30 s, 100 s, ... 30,000 s), pulled towards its overall weights where a band has few rows.
  * **With the total alone,** it helps: October 6.14 → 4.10 W, December 6.2 → 4.7 W. The SolderingOven draws 7.5 kW in its first minutes and about 1 kW after an hour.
  * **With the per-phase readings,** which already pin down the level: October 1.37 → 1.25 W, December 2.07 → 2.00 W, and group 10 gets worse (7.70 → 7.91 W). It doubles the time to fit.
  * **Worth building** for a meter that only reports total active power.
* **Level weights that depend on which other machines are on:** not built. In group 9's training rows, which other machines are on explains only 9–14% of the variation in each big oven's power, so there is little to gain.
* **Penalising the variance of each machine's estimate in the neural network:** worse. Meant to favour the split where each machine's power stays steady, as Gaussian allocation does. Tested in October:
  * **Group 9, total and states:** 25.2 W without it, 34.5 to 57.7 W with weights 0.001 to 1. **Total only:** 28.1 W without, 29.3 to 35.7 W with.
  * **Group 3, total and states:** 12.7 W without, 11.3 W at weight 0.001, no change at 0.01.
  * **Why:** every machine's variance counts the same, so the ovens' swings land on steady machines. One whose power barely varies went from 6.7 to 23 W.
  * Weighting each machine by its own variance would just rebuild Gaussian allocation.
