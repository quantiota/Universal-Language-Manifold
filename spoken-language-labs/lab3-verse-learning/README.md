# Lab 3 — learning one verse

One verse, one fresh SKA learner: one step per wave (Lab 1) inside the verse (Lab 2), with the real time between waves; the learner reads the change of the 16 phasors of each wave. Verses so far: Gen 1:1 to Gen 1:10.

**Cubes** (scale 1): `build_verse_vr.py` and `make_entropy_cube.py` build each cube as one HTML file in `vr/`, which opens in the browser or in a headset (WebXR); `add_replay.py` adds the verse's sound for local use. The cubes and replays are not included in this repository.

- `results/`: one CSV per run (verse, harmonics, scale), one row per step
- `figures/`: one figure per run
- `vr/`: the template of the cubes (the cubes and replays are built locally, not included)
- `plot_verse.py`, `build_verse_vr.py`, `make_entropy_cube.py`, `add_replay.py`: figures, cubes and replays from the CSV files

Input, columns of the CSV files and how to reproduce: [Lab 3 in the main README](../README.md#lab-3--learning-one-verse-lab3-verse-learning).
