---
title: Static sight lines on Dust II
date: 2026-12-29
author: keynepekar
status: in progress
last_reviewed: 2026-12-29
---

# Static sight lines on Dust II

## Question

Can we check a sight line when a player starts firing?

## Method

We used [Awpy-data](https://github.com/pnxenopoulos/awpy-data#license). Its scripts use the MIT licence. Valve owns the map data. We kept the mesh outside Git. We tested an index against a full triangle scan and compared a grid with synthetic walls.

## Result

The [index](../../../experiments/map_geometry/dust2.csv) blocked 592 of 1,587 segments. All reverse checks agreed. The scan agreed on 20 sampled segments. The [grid](../../../experiments/map_geometry/benchmark.txt) closed gaps in the synthetic scene.

## What it changed

Start with indexed queries at engagement starts. Check the results in game before using them in a score.

## Caveats

The map revision still needs confirmation. The mesh alone cannot account for smoke or moving doors.

## Links

- [Source, timing and protocol](../../../experiments/map_geometry/SUMMARY.md)
- [Comparison](../map-geometry.md)
