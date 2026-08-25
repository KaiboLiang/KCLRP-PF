# KCLRP-PF data and experimental results

This repository accompanies the study *Policy representation with kernel coupling for mobile precooling location routing under moving maturity fronts*. It contains the constructed benchmark instances and the computational evidence used in the numerical study.

## Repository contents

The `data` directory contains two nonoverlapping instance sets.

- `data/main_testbed` contains 27 regular KCLRP-PF instances. The set crosses three problem scales, three spatial patterns, and three decay sensitivity levels.
- `data/solver_boundary` contains 27 nested small and medium instances used for comparison with Gurobi. The set crosses three zone counts, three spatial patterns, and three decay sensitivity levels.

The `results` directory follows the order of the numerical analysis.

1. `01_representation_interaction` contains the KC, KG, SC, and SG factorial evidence for anchor-coordinate parameterization and kernel coupling.
2. `02_spatial_deployment` contains the six-cell comparison of mobility permission and deployment access.
3. `03_temporal_density` contains the six-cell comparison of kernel coupling and epoch-linear interpolation at three anchor densities.
4. `04_uav_hardware` contains the separate payload-capacity and cruising-speed sweeps.
5. `05_cost_composition` contains the additive cost-account summaries and the spatial component accounting.
6. `06_gurobi_certification` contains Gurobi records, CPDR comparisons, and certification summaries for the 27 nested instances.
7. `07_repair_ablation` contains the reported ablation table for the two bounded repair mechanisms.
8. `08_baseline_comparison` contains the equal-evaluation comparison with HGA, PSO, and ALNS, together with tuning records and adaptation documentation.

The CPDR raw records that support the main algorithm table, repair ablation, and cost composition are stored once in `results/shared_cpdr_r3_evidence`. Figure-level data are collected in `results/figure_data`.

## Data construction and scope

The instances are semi-synthetic. Their spatial structures are adapted from uniform, mixed, and clustered Solomon benchmark families, while the operating conditions represent mountainous chestnut harvesting in Jizhou District, Tianjin, China. The maturity profile is an exogenous, one-direction translated Gaussian release band. The repository contains no personal data, confidential farm records, or human- or animal-participant data.

The reported damage measure is an operational exposure proxy for comparing plans. It is not a product-specific prediction of temperature, shelf life, or physiological deterioration.


