# CS3810 Mini-Project 1: Cleaning robot

Python project implementing DFS, A* and IDA* on Vacuum World. The first starter helpers and test grids are retained.

## Run

From the project directory on macOS: 

```sh
python3 -m venv .venv
source .venv/bin/activate
python3 -m pip install pandas matplotlib
python3 run_tests.py
python3 experiments.py --analyze
```

The full sweep uses a 60-second timeout per configuration and may take several minutes. `--quick` selects the three smallest grids. `results.csv` contains raw measurements; `results_table.csv` is the compact table and `figures/` contains both plots. The optional h3 heuristic uses the farthest Manhattan distance plus the number of remaining dirty cells. A missing measurement for a timeout is not zero.
