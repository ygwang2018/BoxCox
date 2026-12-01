# Supplementary material

*Original-Scale Prediction and Weak Identification in Shifted Box–Cox Regression*

The proofs and numerical settings are in [Online_Appendix.pdf](Online_Appendix.pdf).

## Reproduce the paper

Use Python 3.12. Install the dependencies and run from this directory:

```sh
python -m pip install -r replication/requirements.txt
python replication/reproduce.py --out results
```

The script reads the simulation fits, selected transformations and held-out predictions in `replication/data/`. It writes Tables 2–6, B2, B3, D1 and D2 and Figures 1–3. The data sources and preparation commands are in [replication/data/SOURCES.md](replication/data/SOURCES.md).

## Fitting code

| Source | Purpose |
| --- | --- |
| `fitting/lsbc/selector.py` | Joint shift and power selection |
| `fitting/lsbc/independent_lsbc.py`, `candidate_grid.py`, `support_profile.py`, `sobol_refinement.py` | Candidate search and local refinement |
| `fitting/comparators/power_search.py` | BC and YJ scalar power search |
| `fitting/simulation_inputs/` | Shared simulation inputs, numerical engines and original-scale prediction rule |
| `fitting/case_inputs/` | Analysis samples, grouped folds and learner implementations |
| `fitting/*/cases/` | Nested cross-validation |
| `fitting/yj_generation/piecewise_response.py` | Response model and fits for Appendix D.3 |

The fitting programs use Linux and the same Python dependencies. The supplied input files specify the training samples, random seeds, folds and learner grids. Comparator power searches retain the supplied training-derived starting candidates and score them on the same training criteria as other candidates.

The numerical engines for Design 2 and Designs 1, 3 and 4 are in `simulation_inputs/design2/` and `simulation_inputs/standard/`, respectively.

```sh
python fitting/lsbc/run_formal.py --workers 4 --out lsbc_results

for d in 1 2 3 4; do
    python fitting/comparators/simulation/run_comparators.py \
        --design "$d" --workers 4 --out "comparison_results/design_$d"
done
python fitting/comparators/cases/run_cases.py \
    --workers 4 --out comparison_results/cases
```

Design 5 and Appendix D.3:

```sh
(cd replication && python -m simulation.run_weak --workers 4 --out ../weak_results)
python fitting/yj_generation/run_yj_formal.py --workers 4 --out piecewise_results
```

For a shorter run, the simulation scripts accept `--sizes 400` and `--reps 1`; the case scripts accept `--learners ols --folds 0`. The complete settings are the defaults.

Two numerical checks can be run without fitting a dataset:

```sh
python fitting/lsbc/check_selection.py
python fitting/comparators/check_search.py
```

## Marginal-likelihood comparison

The 2026 comparison uses the authors' R package `power.transform` 1.0.2 and its Python/C++ port. See [fitting/comparators/authors2026/README.md](fitting/comparators/authors2026/README.md) for the R and C++ requirements and the commands to estimate and compare the fitted parameters and predictions.
