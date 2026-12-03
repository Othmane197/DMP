# CompuOpti: Multi-Objective Staff Scheduling and Project Allocation

Decision Modeling course project, MSc in Artificial Intelligence (CentraleSupélec and École Centrale Casablanca).

**Group:** Othmane MAAMAR, Ronita Chakraborty, Balvinder Singh

Multi-objective staffing of engineers on client projects for the company *CompuOpti*. The project computes the set of **non-dominated solutions** with an exact ε-constraint method built on a Gurobi mixed-integer program (MIP), and visualizes them in objective space and decision space.

- **Report:** [docs/report/CompuOpti_report.pdf](docs/report/CompuOpti_report.pdf), rebuilt from `results/` by `python docs/report/build_report.py`.
- **Detailed explanation:** [docs/PROJECT_EXPLAINED.md](docs/PROJECT_EXPLAINED.md)

## Contents

- [Objectives](#objectives)
- [Repository structure](#repository-structure)
- [Getting started](#getting-started)
- [Reproducing the results](#reproducing-the-results)
- [Results](#results)

## Objectives

| | Criterion | Sense |
|---|---|---|
| f1 | Profit = gains of completed projects − daily lateness penalties | max |
| f2 | Largest number of distinct projects assigned to one employee | min |
| f3 | Longest project duration (first to last worked day) | min |
| f4 | Number of late projects | min (reported; can replace f2 or f3) |

## Repository structure

```
DMP/
├── run_pareto.py              # compute and plot the non-dominated set of one instance
├── certify_front.py           # per-point optimality gap (upper bounds) of an approximate front
├── benchmark.py               # scalability study on generated instances
├── data/                      # toy / medium / large instances (+ generated/)
├── src/
│   ├── io_parser.py           # JSON -> typed ProblemInstance
│   ├── generator.py           # synthetic instance generator
│   ├── models/gurobi_model.py # MIP model, lexicographic solves, independent feasibility checker
│   ├── algorithms/
│   │   ├── epsilon_constraint.py  # exact 3-objective ε-constraint
│   │   └── pareto.py              # dominance filter, supported / unsupported test
│   └── visualization/plots.py # objective-space and decision-space figures
├── results/<instance>/        # CSV/JSON fronts, figures, summary.json
├── docs/
│   ├── report/                # report template + builder -> CompuOpti_report.pdf
│   ├── slides/                # slide figures (profit for every pair of limits)
│   └── PROJECT_EXPLAINED.md
└── tests/                     # pytest
```

## Getting started

Requirements: Python 3.11 and a Gurobi licence (a free academic licence is available to students). `gurobipy` is pinned to 13.0.3 because the package's major version must match the licence version.

```bash
pip install -r requirements.txt
python -m pytest -q tests
python run_pareto.py data/toy_instance.json
```

## Reproducing the results

```bash
# Medium instance
python run_pareto.py data/medium_instance.json --time-per-solve 300

# Large instance: two runs with different lexicographic strategies
python run_pareto.py data/large_instance.json --time-per-solve 60 --total-time 5400 --step jump
python run_pareto.py data/large_instance.json --lex sequential --time-per-solve 60 --total-time 3600 --step jump

# Merge the two runs; the output (results/large_merged) was copied to
# results/large_merged_before_certify, which is the input of the certificate
python run_pareto.py data/large_instance.json --merge results/large results/large_sequential

# Optimality certificate, then final merge
python certify_front.py data/large_instance.json results/large_merged_before_certify --time-per-solve 120 --level 1 --global-ub 817
python run_pareto.py data/large_instance.json --merge results/large results/large_sequential results/large_certify

# Alternative secondary objectives, benchmark, figures and report
python run_pareto.py data/toy_instance.json --secondary max_projects late_projects
python benchmark.py
python docs/slides/make_slide_figures.py
python docs/report/build_report.py
```

Interrupted runs resume from `results/<instance>/checkpoint.jsonl` (certificate: `results/large_certify/certificate.jsonl`) when the same command is re-run; finished solves are replayed, not recomputed.

## Results

Measured on one laptop.

| Instance | Non-dominated points | Proven complete? | Max profit | Time |
|---|---:|---|---:|---:|
| toy | 10 | yes | 65 | < 4 s |
| medium | 46 | yes | 413 | 53 min |
| large | 73 (2 runs + certificate, merged) | **no**, approximation. Proven: the max profit, the best profit for 16 of 67 limit pairs, and the whole "1 project per engineer" slice. Certified gap elsewhere: median 6.0%, max 38% | 817 | 4.7 h of solves |

Benchmark on 12 generated instances: `results/benchmark.csv`. Details and limitations: [docs/PROJECT_EXPLAINED.md](docs/PROJECT_EXPLAINED.md).
