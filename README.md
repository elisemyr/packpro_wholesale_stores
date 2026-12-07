# PackPro: planning wholesale stores in Rivemont

Team project for Decision Analytics in the AI Era, Group G.

PackPro wants to open cash-and-carry stores in Rivemont with a budget of €1.1M. We predict the weekly demand of 150 potential clients from 1400 historical clients. Then we use Gurobi to choose the sites, the store formats and the client assignment that capture the most demand.

## Contents

- `stage1.ipynb`: one Ridge demand model for all clients, demand for every client-site pair, location model and budget analysis.

- `data/`: the three Excel files of the case.
- `figures/`: all figures, created by the notebooks.
- `outputs/`: CSV files with the networks, assignments and demand matrices of both stages

## How to run

```bash
pip install -r requirements.txt
```

Run `stage1.ipynb` first, then `stage2.ipynb`. Stage 2 reads the Stage 1 solution from `outputs/`. The random seed is fixed, so the results are the same at each run. Each model has 1,824 variables and 1,975 constraints, so the free Gurobi licence that comes with `gurobipy` is enough.

## Main results

| | Stores opened | Captured demand, units/week |
|---|---|---|
| Stage 1 | S01, S03, S05 small and S07 large | 11,779 |

