# Spray control through the eighth shot (#161)

A pilot on the 14 development maps. Can we read mouse movement during a spray?
Does the same player's curve repeat across matches at similar settings?

## Results

[Counts by rifle](counts.csv). We found 833 sprays with at least eight shots
(442 AK-47, 196 M4A4, 195 M4A1-S). Of 61,935 nonzero pitch and yaw changes,
383 were more than 0.15 step from a whole number of steps. All misses came from
23 sprays on three player-map profiles where the angular step changed. A profile
can contribute to several weapons. The total counts it once.

With separate steps for each period, no change missed the grid. Using the periods
in reverse order gave 926 misses on those 23 sprays. This is a retrospective
check. It cannot tell us why the step changed. Recoil recorded on the same grid
would also pass. We still need a controlled recording in game.

[Four AK-47 comparisons](comparisons.csv). The same player's curve was closer
than the median replacement in two of four cases. Three cases had only one
replacement each. We need more repeat players and comparable duels before
testing whether spray adds information to the current features. No AUC here.

## Method

Take the first eight shots of each run in a live round. The player must be alive,
hold attack continuously with a command on each tick and keep the same rifle.
Require one fewer round of ammunition at each shot and gaps of 1 to 10 ticks.
Wrap yaw at 180 degrees. Use the [whole-map steps](../mouse_sensitivity/estimates.csv)
as the baseline for both axes.

Compare the first and last 500 quiet changes on even rounds (zero-based),
separately per axis. Keep live, consecutive ticks away from shots by more
than 64 ticks, excluding scoped weapons, pitch near the clamp and changes
above two degrees. Flag a difference above 1% on either axis. For the three
flagged profiles, we chose breaks after inspecting quiet movement. New periods
start at round 8 on Cache, 10 and 11 on Inferno and 10 on Mirage (one-based).
Fit one step for both axes per period from the first 500 quiet changes
(pitch then yaw), rounded to five decimal places.

Exclude the flagged profiles for the AK comparison. Sum rounded pitch steps
between each pair of shots. Take the median of each of the seven coordinates
over at least three sprays per player and match. Compare two matches by mean
absolute difference. Replace either player with someone in that match whose
median step differs by a factor of at most 1.05 from the replaced player's.
Each row reports the number of replacements, the two distances in steps and
whether the original distance was strictly smaller. No random sampling.

## Reproduce

The extractor on `exp/tick-features` lacks `has_command`. Use a separate
directory containing only the five development matches. Extract
fresh tables with the [command-button extractor at f0f3bf8](https://github.com/CrackedOnTiti/VigilanSee/tree/f0f3bf816ef210937879206322886a02f085e3a2/ml/ticks)
in a separate checkout of `dev`. Use an empty output directory. The pilot checks the list of
14 map names against a fixed digest before reading the tables.

```bash
uv run ml/ticks/extract_ticks.py /path/to/dev-demos --out /path/to/dev-ticks --workers 2
```

From this branch's root, with Python 3.12, NumPy 2.5.5, pandas 3.1.1,
PyArrow 26.0.1 and pytest for the tests, use that same output path:

```bash
python -m experiments.spray_control.pilot /path/to/dev-ticks
python -m pytest -q experiments/spray_control
```
