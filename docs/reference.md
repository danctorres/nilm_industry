# Files, terms, and options

> **What's here:** facts to look up. To run something, see [Run the methods](run.md).

## Words

* **Total**: all the machines' power together. Called `aggregate` in the files.
* **State**: on or off, for each machine at each second.
* **Group**: N machines whose power is added into one total. HIPE has groups of 2 to 10.
* **Error (MAE)**: the average gap between estimated and metered power, in W, over every test second. That includes the seconds a machine is off, where every method is exactly right (it gives 0 W), and the machines are off most of the time.
* **Error while running**: the same, over only the seconds a machine draws power. Much larger.
* **NDE**: squared error ÷ squared metered power. 0 is perfect, and 1 is as bad as guessing 0 W.
* **Baselines**: three simple guesses every method should beat:
  * guess 0 W;
  * split the total equally among the running machines;
  * split it in proportion to each machine's average power, as estimated from the training totals. Where only machines estimated at 0 W are on, they split it equally.

## Raw files

In `data/raw`:

| Dataset | Files |
|---|---|
| HIPE | The three-month release (1 Oct 2017 to 1 Jan 2018) from [Zenodo](https://doi.org/10.5281/zenodo.14054902), with its checksum verified. The 10 machine files are in `HIPE/Equipment`, and the main meter (`MainTerminal`) is in `HIPE` |
| IMDELD | The 8 machine files are in `IMDELD/Equipment`, and the total meters are in `IMDELD` |

## Output files

In `data/processed/<DATASET>/<N>/`, where N is the number of machines in the group:

| File | Columns |
|---|---|
| `aggregate*.csv` | `timestamp`, then the total in `active_power` |
| `states*.csv` | `timestamp`, then one 0/1 column per machine |
| `equipment*.csv` | `timestamp`, then each machine's metered power (for scoring only) |
| `phases*.csv` | HIPE only: `timestamp`, then the same total as active and reactive power on each phase (`P1_kW`–`P3_kW`, `Q1_kvar`–`Q3_kvar`). See [Per-phase readings](#per-phase-readings) |

* **Three versions of each:** `_training` (training rows), `_validation` (test rows), and no suffix (the whole recording).
* **Units:** HIPE in kW, IMDELD in W. Both have one row per second.

## Which machines are in each group

* **HIPE, N = 2 to 9:** machines 2 to N + 1, in alphabetical file order.
* **HIPE, N = 10:** adds machine 1, the ChipPress. It comes last because it was always off in the one-week release.
* **IMDELD, N = 6:** machines 1, 2, 3, 4, 7 and 8. **N = 8:** all of them.

## The total

* **HIPE:** the sum of the group's machine meters, not the main meter. [Why not the main meter](limits.md#why-the-total-must-hold-only-the-machines-power).
* **IMDELD: a real meter.** 2–3% of it comes from equipment without its own meter, which the methods have to give to some machine.

## Per-phase readings

* **What:** HIPE's meters also report active (P) and reactive (Q) power on each of the 3 phases. `phases*.csv` adds them up per phase over the group's machines, as `aggregate*.csv` does for the total.
* **Wiring:** the meters don't all label their phases the same way. Matching their phase voltages against the HighTemperatureOven's over October shows the ChipPress has L1 and L2 swapped. The 3 single-phase meters (`PhaseCount_2`) report one P and one Q, placed on L1 (PickAndPlaceUnit), L2 (VacuumPump2) and L3 (ScreenPrinter). On a real plant, the wiring diagram says this. The map is `WIRING` in `hipe.py`.
* **Not clipped:** a phase can read negative (VacuumPump1 draws −68 W on L3). So P1 + P2 + P3 is the total before negatives are set to 0: from group 3 on, about 10 W below `active_power` on average, and up to 150 W.

## On or off

* **HIPE:** on when the power is above 0, after resampling to one value per second and rounding to 0.1 W.
* **IMDELD:** on when the power is above 5 W.

## Cleaning

* **IMDELD** is smoothed with a 25-minute moving average, restarted after each gap between days. HIPE is not smoothed.
* **HIPE timestamps are in UTC**, so there is no jump at the end of summer time (29 Oct 2017).
* **HIPE gaps:** wherever any machine has a gap of more than 300 s, those rows are dropped from every machine. This happens twice: 8.5 min on 10 Nov, and 21 h in the VacuumOven on 14–15 Dec.

## Training and test rows

* **HIPE** is split by month (UTC): October for tuning, November for training, December for the reported scores.
* **IMDELD** holds out 30% of its days for testing, picked at random with `--seed` (1 by default).
* **Test rows:** every row of the test month or days.
* **Training rows:** 19,600 drawn at random from the rest, for every group. For HIPE, `--seed` only changes which rows are drawn.
* **No overlap:** rows near a cut between parts are dropped (300 s for HIPE, 750 s for IMDELD), so no reading is in two parts.

## The tuning copy

`hipe.py` also writes `tuning/data`: the same sets, but tested on October. To use it, see [Tune on October](run.md#tune-on-october).

## Options

Each method trains on the training rows and writes its estimates for the test rows to `results/<method>/<DATASET>/<N>.csv`. Every method and `validation.py` also take `--data-root` (`data/processed` by default) and `--results-root`.

### Gaussian allocation

```sh
uv run src/allocation/allocation.py --dataset {hipe,imdeld} --machines N [--components K] [--phases]
```

* **`--components`:** power levels per machine (idle, heating, ...). Default 3.
* **`--phases`:** split the 6 per-phase readings instead of the total active power. HIPE only. Writes to `results/allocation_phases`, so `validation.py` scores it beside the total-only run. [Why it helps](settings.md#gaussian-allocation-per-phase-readings).
* **Slow** when many machines are on at once, since it tries every combination of levels.
* **Assumes** the machines switch on and off independently, and warns when two don't.

### Neural network

```sh
uv run src/neural_network/main.py --dataset {hipe,imdeld} --mode {plain,state} --machines N [--runs R] [--epochs E] [--seed S] [--phases]
```

* **`plain`:** the input is the total only. **`state`:** the total and the states.
* **`--runs`:** trains R networks (5 by default) from different random starts, and averages them.
* **`--epochs`:** passes over the training rows, 200 by default. **`--seed`:** 0 by default.
* **`--phases`:** the 6 per-phase readings as input instead of the total, which stays the target. HIPE only. [Why it helps](settings.md#neural-network-per-phase-readings).
* **Output** goes to `results/neural_network/<mode>/...`, or `results/neural_network_phases/<mode>/...` with `--phases`.

### Hart-inspired

```sh
uv run src/hart_inspired/hart_inspired.py --dataset {hipe,imdeld} --machines N
```

* **No training.** It estimates the whole recording and is scored on the test rows.
* **Partial:** it only estimates a machine where it can match the machine's switch-off with a step in the total.

### Scoring

```sh
uv run src/validation/validation.py [--plots DIR]
```

* Compares every results file with the metered power.
* Also scores the 3 [baselines](#words).
* `--plots`: also saves plots of metered against estimated power in DIR.
* The last lines give one line per method: error and NDE.

### Wrong states

```sh
uv run src/validation/corrupt_states.py --dataset hipe --machines N [--lag S] [--flip P] --out DIR [--seed S]
```

* **`--lag S`:** every state reported S seconds late.
* **`--flip P`:** each state flipped with probability P.
* **`--out`:** the folder for the copy. **`--seed`:** which states are flipped, 1 by default.
