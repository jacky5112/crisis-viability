# Crisis Viability

Numerical experiments and reproducible figures accompanying the manuscript *Boundary-crisis escape, noise-enhanced transients, and bounded viability control in a hybrid logistic-sigmoidal map*.

The discrete-time system is

\[
x_{n+1}=f_r(x_n)+u_n+w_n,\qquad
f_r(x)=r x(1-x)-\frac{x^2}{x^2+0.2^2},
\]

where \(r\) is the map parameter, \(u_n\) is bounded control, and \(w_n\) is an applied disturbance. The study examines crisis-induced escape, noise-enhanced transient lifetimes, controlled-invariant sets, and comparisons among learning-based and non-learning controllers.

## Contents

| Path | Description |
| --- | --- |
| `escape_control_figures.ipynb` | Reconstructs 16 manuscript figures and four numerical tables from the archived results without retraining. |
| `escape_control_experiments.ipynb` | Computes the map dynamics, invariant-set diagnostics, stochastic escape statistics, control experiments, and learning-based policies. |
| `results/data/` | Archived numerical observations, parameters, summary tables, model weights, and individual trajectory records. |
| `results/figures/` | The 16 manuscript figure PDFs. |
| `results/tables/` | Four manuscript table CSVs. |

Policy weights are indexed in `results/data/learned_policy_index.csv`. Trajectory files are indexed in `results/data/trajectory_record_index.csv`. Numerical settings and software information are recorded in `results/data/parameters.json` and `results/data/software.csv`.

## Reproduce figures and tables

Open `escape_control_figures.ipynb` from the repository root in Jupyter and run all cells. The data path is

```python
source = Path('results')
```

The notebook reads `results/data/` and writes PDF figures to `results/figures/` and CSV tables to `results/tables/`. It uses the archived numerical results and does not require neural-network training.

The figure notebook requires Python, NumPy, SciPy, pandas, Matplotlib, cycler, IPython, and psutil. The first cell reports the packages and hardware detected in the running environment.

## Reproduce the numerical experiments

Open `escape_control_experiments.ipynb` from the repository root in Jupyter and run all cells. The complete numerical experiment includes long stochastic simulations and neural-policy training. Its dependencies include PyTorch, Gymnasium, Stable-Baselines3, cma, SymPy, tqdm, NumPy, SciPy, pandas, and psutil.

The archived numerical protocol uses CPU computation, with floating-point precision set separately for map calculations and neural-network operations in the notebook. Scientific parameters, training settings, and random seeds are defined in the source.

Run the full experiment in a separate working copy if the archived `results/` should remain unchanged. The experiment exports its results to `results/data/` and creates `results/data.zip`. It stores restart information in `.checkpoints/escape_control/` by default. Checkpoints are local execution state and are not part of the public dataset. Resuming a run requires the same numerical source and parameters as the saved checkpoints.

For inspection of the published numerical evidence, the figure notebook and `results/` are sufficient; rerunning the computationally expensive experiment is not necessary.

## Interpretation

Finite-depth viability computations, exact interval inequalities, finite-horizon survival, and numerical indicators of chaotic dynamics have distinct evidentiary scopes. In particular, numerical convergence of finite-depth sets alone is not a proof that they equal the infinite-time viability kernel, and finite-time survival does not establish permanent chaos preservation.

## License and citation

- Source code and repository documentation: **MIT License**, see [`LICENSE`](LICENSE).
- Author-generated numerical data, tables, and figures in `results/`: **Creative Commons CC0 1.0 Universal**, see [`DATA_LICENSE.md`](DATA_LICENSE.md).

If using this repository in scientific work, please cite the associated manuscript and, after public archiving, the specific Zenodo release DOI. A repository release DOI will be added after archiving. The journal article itself is not relicensed by these repository licenses.
