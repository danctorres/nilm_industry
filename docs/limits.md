# Why the limits exist

> **In short:** the total must hold only the machines' power, the states must be given, and machines that always run together can't be told apart. Each section explains one of these limits.

## Why the total must hold only the machines' power

On HIPE, the total is the sum of the group's machine meters, because the main meter holds too much else:

* The 10 machines are only 4% of the main meter's energy (0.58 kW against 14.0 kW on average).
* The rest is other plant load, about 8 kW at night and 20 kW at midday.
* The methods would wrongly give that load to the running machines.
* **Tested on groups 9 and 10:** Gaussian allocation splitting the main meter, with the other load as one more machine, always on, with 3 levels (or 5, or with level weights by hour of day). In October it is off by 396–471 W, against 53–59 W for guessing 0 W. In December it is off by 212–247 W, against 41–67 W. The per-phase readings cut that by only 5–15%.
* **Why:** the machines run when the plant is busy, so being on stands in for the rest of the plant's load. A least-squares fit of the main meter on the states gives each machine 3.0–7.8 kW while on, against 0.17–1.8 kW on its own meter.

## Why the states must be given

> **In short:** the methods need the on/off signals, and small delays in them cost little. Random glitches cost more: with 1% of the readings flipped, the best method's error doubles, but it still beats every baseline. Guessing the states from the total doesn't work. On HIPE, a heating flag for each oven halved the error.

### What wrong states cost

HIPE, trained on November, scored on December, mean over groups 2 to 10. The training states are wrong in the same way as the test states.

| States | Gaussian allocation, per-phase readings (W) | Gaussian allocation (W) | Proportional split (W) |
|---|---|---|---|
| exact | 2.1 | 6.2 | 16.9 |
| 10 s late | 2.4 | 6.4 | 16.9 |
| 60 s late | 3.8 | 7.3 | 17.7 |
| 1% flipped | 4.5 | 7.9 | 19.2 |

* **1% flipped** means each one-second reading flipped on its own, so mostly 1 s glitches, not 1% of the switch events missed.
* **Gaussian allocation still beats every baseline** given the same states, on all 9 groups, in every row, with or without the per-phase readings.
* **The per-phase readings lose a little more to bad states,** but stay ahead: 1% flipped costs them 2.4 W, against 1.7 W from the total alone. On average they still beat the total alone given exact states. Hit hardest: group 10 at 10 s late (7.7 → 10.3 W), group 6 with 1% flipped (1.4 → 6.4 W).
* **A delay only matters around switches,** and December has few: 671 in group 9 over the month.
* **Milder than on the one-week release** (1 level per machine, random hours held out): there, 60 s late or 1% flipped doubled the error (10.5 W exact, 27.5 W 60 s late, 20.9 W 1% flipped).

### More than on and off: a heating flag

> **In short:** on HIPE, if the states also said when each oven is heating, Gaussian allocation's error would about halve.

**Setup:** each oven (high-temperature, soldering, vacuum) gets a heating flag: on when its own meter reads above 500 W. Optionally, the washing machine's heater too (above 1,000 W). Each flagged machine becomes two, idle and heating, each with its own 3 levels, and their estimates are added back. A one-off check, not in the code.

| States | October (W) | December (W) |
|---|---|---|
| on and off | 6.14 | 6.2 |
| plus a heating flag for the 3 ovens | 3.21 | 3.4 |
| plus the washing machine's heater | 3.03 | 3.1 |
| every machine's true level (ceiling) | 1.6 | |

* **The soldering oven's flag does most of it:** group 5, where it joins, falls from 9.1 to 3.8 W in October.
* **Groups 2–4** (only the high-temperature oven) barely change. **Group 10** in December: 13.4 → 8.8 → 6.4 W.
* **Thresholds** were read off November's power histograms, not tuned.
* **A best case:** the flag comes from the oven's own meter, so it matches the power exactly. A control system's flag would lag and match less well.
* **Specific to HIPE:** the gain comes from ovens whose heating spans a wide range that overlaps the other machines. A plant without such machines gains less, and IMDELD, whose machines switch together, nothing.
* **To use it,** give each flagged machine two state columns (idle and heating) and add their estimates back. A control system often has such a flag.
* **The per-phase readings do better with no flag:** 2.1 W in December. [How the per-phase readings help](settings.md#gaussian-allocation-per-phase-readings).

### Why not work out the states from the total?

In HIPE group 9:
* The total jumps by more than 50 W within 240 s **2,213 times**.
* Only **322** of those come within 240 s of a machine switching on or off.
* The rest are machines changing their load while on.
* One 8 W machine, which switches 2,215 times, is left out of this count.

## Why IMDELD cannot be split

> **In short:** its machines switch on and off together, so their power can't be told apart.

* **State correlation** between its machines: 0.93 to 1.00.
* **In 96% of the samples,** every machine is on or every machine is off.
* **Grouping** the machines that switch together leaves just one group.
* **So:** compare any IMDELD result with the baselines before reading anything into it.
