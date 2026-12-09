# Network Science and Modeling

MSc Data Science coursework, Sapienza University of Rome.

## Projects

| Notebook | Scope |
| --- | --- |
| [Graph connectivity](notebooks/graph-connectivity.ipynb) | Comparison of breadth-first search, spectral and matrix-based connectivity methods; timing and connectivity experiments on random graphs. |
| [Datacenter topologies](notebooks/datacenter-topologies.ipynb) | Simulation of Fat-tree and Jellyfish network topologies, connected components and curve fitting. |

## Historical figures

[Static views of the three saved Plotly scatter plots](figures/graph-connectivity-historical.svg) were generated directly from the original output trace arrays. The simulations were not rerun and the notebook outputs remain unchanged.

## Tools

Python, NumPy, NetworkX, pandas, SciPy, scikit-learn, Matplotlib, Plotly, Kaleido and FNSS.

Selected notebooks retain their historical algorithms and saved numerical outputs; filenames and identifying metadata were cleaned. No independent rerun was performed. Graph connectivity's ER complexity analysis omits the quadratic expected edge count at fixed edge probability; the dense matrix-power complexity is also understated. Datacenter fitting MSE uses a different evaluation grid from the sampled edge-removal counts, so the recorded MSE is not a validated fit metric. The topology comparison is exploratory.

## Attribution and provenance

The original repository is [Network](https://github.com/SimonePip/Network). The coursework includes collaborative work; confirm individual attribution and consent before publication. The original repository also contains earlier notebook versions and a report that have not been included in this collection. Confirm permission to share the group work before public release.
