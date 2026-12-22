# Numerical datasets

These CSV files contain numerical results supporting the revised manuscript on graph-state preparation using split decomposition and local complementation. They supplement the existing implementation and tutorial notebook. The files preserve the recorded data and column names.

## Datasets

| File | Graph instances | Sampling parameters | Rows |
| --- | ---: | --- | ---: |
| `cm_resource_results.csv` | 9,000 | n = 10, 15, ..., 50; 1,000 per size | 36,000 |
| `dh_resource_results.csv` | 10,000 | n = 50, 100, ..., 500; 1,000 per size | 30,000 |
| `er_resource_results.csv` | 81,000 | n = 4, 6, ..., 20; p = 0.1, 0.2, ..., 0.9; 1,000 per pair | 324,000 |
| `er_quotient_structure.csv` | 81,000 | Same instances as ER resource dataset | 81,000 |
| `sharma_er_n13_benchmark.csv` | 1,900 | n = 13; p = 0.05, 0.10, ..., 0.95; 100 per probability | 1,900 |

## Resource datasets (CM, DH and ER)

Each row records one preparation method applied to one graph instance. `graph_family` identifies the family (CM: complete multipartite; DH: distance-hereditary; ER: Erdos-Renyi). `n` is the number of vertices; `graph_id` is the sample identifier within a parameter combination. For ER, `edge_density` is the input edge probability p, not the observed density, and `seed` is the recorded random seed.

`method` identifies naive preparation, the triangle-based LC heuristic, the analytical LC-optimal benchmark (CM only), split-fuse (CM and DH), generalized split-fuse (ER), or generalized split-fuse combined with the heuristic (ER).

`two_qubit_operations` is the idealized operation count, counting each CZ and Type-II fusion as one operation; `estimated_depth` is the estimated circuit depth. The ER resource dataset additionally records `cz_gates` and `fusion_operations` separately. The CM and DH datasets contain split-fuse depth estimates consistent with the exclusion of single-qubit operations from the numerical circuit depth comparisons.

## ER quotient structure

One row per graph instance. Join to the ER resource dataset on `n`, `edge_density`, and `graph_id`. `num_edges` is the original edge count and `observed_edge_density` is the realized density. `num_quotients`, `num_clique`, `num_star`, and `num_prime` record quotient counts; `largest_prime_size` records the largest prime quotient size (zero if none); `single_prime` indicates exactly one prime quotient. `qasst_seconds` and `total_seconds` are recorded computation times in seconds.

## Sharma et al. benchmark

One row per graph instance, identified by `p` and `graph_id`. `n` is the vertex count; `connected` and `n_components` describe connectivity. Both connected and disconnected graphs are included. `original_edges`, `sa_edges`, and `sa_ilp_edges` give the original edge count and the simulated-annealing and simulated-annealing-plus-integer-linear-programming benchmark edge counts.

The prefixes `naive_`, `heur_`, `gsf_`, and `hybrid_` identify naive preparation, the triangle-based heuristic, generalized split-fuse, and generalized split-fuse combined with the heuristic. Suffixes `cz`, `fusions`, `2q`, and `depth` denote CZ count, fusion count, total two-qubit operation count, and estimated depth, respectively. Quotient statistics have the same column names as above. `runtime_seconds` and `qasst_seconds` are recorded computation times; they should not be interpreted as directly comparable runtimes for the Sharma algorithms.

The `sa_ilp_depth` column gives the estimated circuit depth obtained from the SA+ILP optimized graph representatives using Vizing's upper bound. Corresponding depth estimates for SA alone are unavailable because the optimized graph representatives are not provided in the original dataset.

#### Attribution of benchmark data

The graph instances and the simulated annealing (SA)
and combined simulated annealing and integer linear
programming (SA+ILP) benchmark results were obtained
from the numerical dataset accompanying the work of
Sharma et al. These data have been combined with our
own numerical results to facilitate a direct comparison
of the different optimization methods.

**Original publication:**

H. Sharma, K. Goodenough, J. Borregaard,
F. Rozpędek, and J. Helsen,
"Minimising the number of edges in LC-equivalent
graph states," Quantum 10, 2001 (2026).
https://doi.org/10.22331/q-2026-02-09-2001

**Original numerical dataset:**

H. Sharma (2025), Data accompanying
graph_state_optimization, Zenodo.
https://doi.org/10.5281/zenodo.15534839

The original benchmark data are licensed under the
[Creative Commons Attribution 4.0 International
(CC BY 4.0) license](https://creativecommons.org/licenses/by/4.0/).
The relevant benchmark data have been extracted from
the original dataset and combined with our own
numerical results.

## Scope and reproducibility

The resource counts use an idealized model with unconstrained connectivity and successful fusion operations. They are not hardware-specific physical resource estimates. The datasets support reanalysis of the recorded numerical results, but are not a complete record of the graph instances or simulation procedures. In particular, ER seeds are stored in scientific notation and may have lost integer precision; exact regeneration from these seeds is not guaranteed. Consult the manuscript and accompanying implementation for algorithm descriptions and experimental methodology.
