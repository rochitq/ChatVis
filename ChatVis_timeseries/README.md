# ChatVis_timeseries

Time-series requirement checks for ChatVis: tasks, prompts and (later) a validator and repair loop.

## Layout

| Path | Purpose |
|---|---|
| `tools/am_to_vti.py` | Converts the extracted Vortex Street AmiraMesh files to `.vti` plus a `vortex.pvd` time series (run with `pvpython`). |
| `pilot/tasks.py` | The 12 task specifications (3 time selections x 2 quantities x 2 colour policies). |
| `pilot/compute_ranges.py` | Reference script that computes the fixed colour ranges from the data (`ranges.json`). |
| `pilot/make_prompts.py` | Generates `tasks/taskNN/` from the specification. |
| `tasks/taskNN/` | `full_prompt.txt` (baseline), `explicit_prompt.txt`, `spec.json` (what is checked). |
| `PILOT.md` | Pilot design and success criteria. |

## Data

3D flow around a confined square cylinder (T. Weinkauf, https://www.csc.kth.se/~weinkauf/notes/squarecylinder.html),
192 x 64 x 48 grid, 102 time steps. Only the 14 time steps used by the tasks are converted
(indices 0-4, 25, 45-49, 50, 75, 100). Time values in `vortex.pvd` are the original time-step indices,
so the file contains 14 time steps whose values are not consecutive.
The data is not stored in the repository.

Rebuild the data:
1. Download and unpack `SquareCylinder.7z` from the page above.
2. Put the 14 listed `flow_tXXXX.am` files and an `index_map.txt` (`<index> <filename>` per line) in one folder.
3. `pvpython tools/am_to_vti.py <folder>`

## Tasks

Regenerate after changing `pilot/tasks.py` or `pilot/ranges.json`: `python pilot/make_prompts.py`.
All tasks share one slice (origin 4, 0, 3; normal 0, 0, 1), camera (+Z), image size (800 x 400) and naming (`taskNN-tTTT.png`).
