## Input data and constants [(optimization_data.R)](https://github.com/zoyafuso-NOAA/Optimal_Allocation_GoA/blob/master/analysis_scripts/2A_optimization_data.R)

[Video Overview](https://user-images.githubusercontent.com/60302777/120702226-afcca780-c468-11eb-9ae3-9de8bd1cecd6.mp4)

## Script Inputs

* [~/data/processed/grid_goa.RData](https://github.com/zoyafuso-NOAA/Optimal_Allocation_GoA/blob/master/data/processed/grid_goa.RData): goa grid with bathymetry

* [~/data/processed/prednll_VAST_models.RData](https://github.com/zoyafuso-NOAA/Optimal_Allocation_GoA/blob/master/data/processed/prednll_VAST_models.RData): dataframe with VAST 10-fold cross-validation results for each species

## Script Outputs

One output of this script is an RData file called [optimization_data.RData](https://github.com/zoyafuso-NOAA/Optimal_Allocation_GoA/blob/master/data/optimization_data.RData) and contains the following variables: 
 
| Variable Name     | Description                                                                                                                         | Class Type and Dimensions                  |
|-------------------|-------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------|
| `ns_opt`              | Number of species included in optimization                                                                                          | numeric vector, length 1                   |
| `ns_eval`             | Number of species excluded in optimization                                                                                          | numeric vector, length 1                   |
| `ns_all`              | sum of `ns_opt` and `ns_eval`                                                                                                           | numeric vector, length 1                   |
| `common_names_opt`    | Common names of species included in optimization                                                                                    | character vector, length `ns_opt`            |
| `common_names_eval`   | Common names of species excluded in optimization (periods removed for path name purposes)                                                          | character vector, length `ns_eval`           |
| `common_names_all`    | Common names of all species considered                                                                                              | character vector, length `ns_all`            |
| `spp_idx_opt`         | indices of the order of species included in optimization according to the order of the species names in common_names_all            | numeric vector, length `ns_opt`              |
| `spp_idx_eval`        | indices of the order of species excluded in optimization according to the order of the species names in common_names_all            | numeric vector, length `ns_eval`             |
| `n_boats`             | Total number of sample sizes of interest, (`n_boats` = 3)                                                                              | numeric vector, length 1                   |
| `samples`             | Range of sample sizes of interest, corresponding to 1 (n = 292), 2 (n = 550), and 3 (n = 825) boats                                 | numeric vector, length `n_boats`              |
| `n_cells`             | Total number of grid cells in the spatial domain, (`n_cells` = 22419 cells)                                                                 | numeric vector, length 1                   |
| `n_years`             | Total number of years with data, (`n_years` = 11 years between 1996-2019)                                                               | numeric vector, length 1                   |
| `year_set`            | Sequence of years over the temporal domain (1996 - 2019)                                                                            | numeric vector, length 24                  |
| `years_included`      | Indices of years with data                                                                                                          | numeric vector, length `n_years`               |
| `n_districts`      | Total number of Gulf of Alaska FMP management districts (5)                                                                               | numeric vector, length 1                   |
| `districts`           | names of the five (5) Gulf of Alaska FMP management districts with W and E boundaries                                                                  | dataframe, nrow = `n_districts` |
| `district_vals`       | district index for each cell in the spatial domain                                                                                     | numeric vector, length `n_cells` |
| `inpfc_vals_current`   | International North Pacific Fisheries Commission (INPFC) statistical areas index for each cell in the spatial domain                  | numeric vector, length `n_cells` |
| `n_iters`             | Total number of times a survey is simulated, (`n_iters` = 1000)                                                                        | numeric vector, length 1                   |

Three additional .RData objects containing the major data inputs to the optimization are also outputted. Each object contains a 3-D array containing predicted densities for each cell (g), species (c) and year (t) based on:

*[~/data/processed/dens_vals_MLE.RData](https://github.com/zoyafuso-NOAA/Optimal_Allocation_GoA/blob/master/data/processed/dens_vals_MLE.RData): predicted density based on the maximum likelihood estimates of the fixed and random parameters from VAST

*[~/data/processed/dens_vals_measurement.RData](https://github.com/zoyafuso-NOAA/Optimal_Allocation_GoA/blob/master/data/processed/dens_vals_measurement.RData): predicted density based on the simulating measurement error conditioned on the fixed and random effects from VAST

*[~/data/processed/dens_vals_fixed_random.RData](https://github.com/zoyafuso-NOAA/Optimal_Allocation_GoA/blob/master/data/processed/dens_vals_fixed_random.RData): predicted density based on the simulating fixed and random effects from VAST

![Workflow](https://github.com/zoyafuso-NOAA/Optimal_Allocation_GoA/blob/master/graphics/2A_flow.png)
