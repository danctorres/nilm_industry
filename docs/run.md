# Run the methods

> **In short:** get the data, prepare it, run a method, and score it. Run every command from the repository root.

You need [uv](https://docs.astral.sh/uv/). The first `uv run` builds the environment from `uv.lock`. For every option, see [Options](reference.md#options).

## Get the data

Neither dataset is included, and each keeps its own terms.

### HIPE

HIPE is from Bischof et al., [KIT](https://www.energystatusdata.kit.edu/hipe.php). Download and unpack it (1.33 GB, 30.6 GB unpacked):

```sh
uv run src/preprocessing/fetch_hipe.py
```

### IMDELD

IMDELD is from Martins et al., [IEEE DataPort](https://ieee-dataport.org/open-access/industrial-machines-dataset-electrical-load-disaggregation).

1. Sign in with a free IEEE account and open the dataset's file list.
2. Download `Appliances.zip`, and unpack its 8 machine files into `data/raw/IMDELD/Equipment`.
3. Download "Pelletizer SubCircuit", the total meter. Save it as `data/raw/IMDELD/pelletizer-subcircuit.csv`.
4. For the 8-machine group, also download "Milling Machines SubCircuit". Save it as `data/raw/IMDELD/millingmachine-subcircuit.csv`.

## Prepare the data

Build the training and test sets for the dataset you downloaded:

```sh
uv run src/preprocessing/hipe.py     # under an hour, 11 GB of output
uv run src/preprocessing/imdeld.py   # the 6-machine group
uv run src/preprocessing/imdeld.py --equipment 1,2,3,4,5,6,7,8   # the 8-machine group
```

The sets go to `data/processed`. See [Output files](reference.md#output-files).

## Run a method

Run one or more methods. These examples use the 9-machine HIPE group:

```sh
uv run src/allocation/allocation.py --dataset hipe --machines 9 --phases           # the best method
uv run src/neural_network/main.py --dataset hipe --mode plain --machines 9 --phases
uv run src/hart_inspired/hart_inspired.py --dataset hipe --machines 9
```

For IMDELD, use `--dataset imdeld` with `--machines 6` or `--machines 8`, and leave out `--phases`.

## Score the results

Compare every results file with the metered power:

```sh
uv run src/validation/validation.py
```

The summary at the end has one line per method and group, with the [baselines](reference.md#words) beside them. To save plots too, add `--plots DIR`.

## Tune on October

**Choose settings on October, and report December only for what you chose on October.** `hipe.py` has already written the October sets to `tuning/data`.

1. Run the method on the October sets. Give each method and option its own folder in `tuning/results`, or a run overwrites the last one:

   ```sh
   uv run src/allocation/allocation.py --dataset hipe --machines 9 --components 2 --data-root tuning/data --results-root tuning/results/allocation_k2
   ```

2. Score it:

   ```sh
   uv run src/validation/validation.py --data-root tuning/data --results-root tuning/results
   ```

## Test with wrong states

Measure how much late or flipped on/off states cost. For the results on HIPE, see [What wrong states cost](limits.md#what-wrong-states-cost).

1. Copy the data with wrong states, here 10 s late:

   ```sh
   uv run src/validation/corrupt_states.py --dataset hipe --machines 9 --lag 10 --out data/late
   ```

2. Run the method on the copy. Set `--results-root`, or the run overwrites your results for the exact states:

   ```sh
   uv run src/allocation/allocation.py --dataset hipe --machines 9 --data-root data/late --results-root data/late_results/allocation
   ```

3. Score it:

   ```sh
   uv run src/validation/validation.py --data-root data/late --results-root data/late_results
   ```

## Run the self-checks

Every Python folder has at least one:

```sh
for t in src/*/test_*.py; do uv run "$t"; done
```
