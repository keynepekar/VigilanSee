# Static sight lines on Dust II

Use the triangle index for event checks during research. Keep it out of scoring until we have independent in-game observations. This is the pilot for [#160](https://github.com/CrackedOnTiti/VigilanSee/issues/160).

## Source and licence

We used the simplified collision mesh from [Awpy-data release 2000955](https://github.com/pnxenopoulos/awpy-data/releases/tag/2000955), checked on 29 December 2026. The [reader](awpy_mesh.py) pins the size and SHA-256 of `geometry.zip` and reads only `de_dust2.mesh` in memory. The [MIT licence](https://github.com/pnxenopoulos/awpy-data#license) covers the scripts. Valve owns the map assets. Keep the archive, geometry, coordinates and labels outside Git.

## Results

- [Dust II](dust2.csv). The index blocked 592 of 1,587 segments. Reversing each segment gave the same answer. A full scan agreed on the 20 sampled segments. Both methods use the same triangles and intersection test. Neither proves that a player could see their opponent.
- [Eye height](dust2.csv). Moving each eye up or down by two units changed 44 answers in at least one combination. We need to check player pose and the exact map revision.
- [Cost](dust2.csv). Building the index took 2.77 seconds. A query took 434 microseconds on average in the median warm batch. This is wall time on a shared WSL machine. It excludes loading and building. See the [synthetic comparison](../../docs/explanation/map-geometry.md) for the grid and the full scan.

## Repeat the checks

Run from this directory with Python 3.12. Only the tests need pytest.

```sh
python -m pytest -q *.py
python los_prototype.py
python mesh_index.py
```

The commands above use synthetic inputs. For Dust II, pass a path outside the checkout. The reader downloads the pinned archive if missing. It refuses a different digest.

```sh
python awpy_mesh.py /private/geometry.zip
python bench_lines.py /private/geometry.zip < /private/segments.csv
```

Use the header `ax,ay,az,bx,by,bz` and one pair of eye positions in world units per row. The private sample comes from the three Dust II games of the [crosshair pilot](../tick_features/crosshair/SUMMARY.md), before the button correction. At each engagement start we joined the shooter and selected opponent to the same live tick. We added 46 units to the crouched origin or 64 to the standing origin. This is a fixed workload for timing. Rebuilding engagements with newer button labels can change it.

The [benchmark](bench_lines.py) checks both directions, samples up to ten segments per answer with seed 160 for a full scan and times seven batches. The raw inputs stay private. Use the [blind check procedure](HAND_CHECK.md) for the next step.
