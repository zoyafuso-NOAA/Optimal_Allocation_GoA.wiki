## Survey Optimization--Single Species Optimizations [(Survey_Optimization_SS.R)](https://github.com/zoyafuso-NOAA/Optimal_Allocation_GoA/blob/master/analysis_scripts/Survey_Optimization_SS.R)

[Video Overview](https://user-images.githubusercontent.com/60302777/120753219-b33f4d80-c4bf-11eb-88e1-f2a52f5faab0.mp4)

## Script Inputs: 

* [~/data/processed/grid_goa.RData](https://github.com/zoyafuso-NOAA/Optimal_Allocation_GoA/blob/master/data/processed/grid_goa.RData): goa grid with bathymetry

* [~/data/processed/optimization_data.RData](https://github.com/zoyafuso-NOAA/Optimal_Allocation_GoA/blob/master/data/processed/grid_goa.RData): goa grid with bathymetry

* [~/data/processed/dens_vals_MLE.RData](https://github.com/zoyafuso-NOAA/Optimal_Allocation_GoA/blob/master/data/processed/dens_vals_MLE.RData): predicted density based on the maximum likelihood estimates of the fixed and random parameters from VAST

* [~/data/processed/dens_vals_measurement.RData](https://github.com/zoyafuso-NOAA/Optimal_Allocation_GoA/blob/master/data/processed/dens_vals_measurement.RData): predicted density based on the simulating measurement error conditioned on the fixed and random effects from VAST

* [~/data/processed/dens_vals_fixed_random.RData](https://github.com/zoyafuso-NOAA/Optimal_Allocation_GoA/blob/master/data/processed/dens_vals_fixed_random.RData): predicted density based on the simulating fixed and random effects from VAST

## Script Outputs: 

Optimizations were conducted at each boat effort level (../boat1, ../boat2, ../boat3). Each run of the optimization is saved in its own directory, which contains the following files:

| File Name                  | Description                                                         |
|----------------------------|---------------------------------------------------------------------|
| output/plotdom1.png        | Genetic algorithm results for a given domain (1 domain for gulf-scale optimization, 5 for area-level optimization                                 |
| output/outstrata.txt       | Stratum-level means and variances for each species                  |
| solution.png               | Low-quality snapshot of the solution mapped onto the spatial domain |
| solution_with_stations_boatX.png | Low-quality snapshot of the solution mapped onto the spatial domain with simulated locations of stations for X boats of effort |
| result_list.RData          | Result workspace of the optimization                                |

The result_list.RData workspace contains a named list called `result_list`, 
which consists of the relevant elements:

| Variable Name                | Description                                    | Class Type and Dimensions                                            |
|------------------------------|------------------------------------------------|----------------------------------------------------------------------|
| `result_list$CV_constraints` | expected CV across species                     | numeric vector, length `ns_opt` if multispecies, 1 if single species |
| `result_list$n`              | optimized total sample size                    | numeric, length 1                                                    |
| `result_list$sol_by_cell`    | stratum id for each cell in the spatial domain | numeric, length 1                                                    |
| `result_list$cvs`            | containing the CV used as the constraint in the optimization and the actual CV from the optimization The actual CV <= CV constraint as specified in the optimization. | dataframe, `ns_opt` if multispecies, 1 if single species row, 3 columns |
| `result_list$sample_allocations`            | optimal effort allocation across strata tuned to a given total sample size. | dataframe, variable number of rows, 3 columns |
| `result_list$sol_by_cell`    | stratum index for each grid cell.              | integer, length `n_cells` |


`result_list$sum_stats` is a dataframe contains important stratum-specific characteristics of the optimized solution. Relevant fields include:
| Field Name                      | Description                                                               |
|---------------------------------|---------------------------------------------------------------------------|
| stratum_id                      | unique integer stratum id                                                 | 
| Domain                          | distict integer id (1 if gulf-wide solution)                              |
| Stratum                         | stratum number within Domain id (not to be confused with stratum_id)      |
| Population                      | total number of sampling units                                            |  
| wh                              | sampling rate (Allocation / Population)                                   | 
| Wh                              | stratum weight (Population / `n_cells`)                                   |
| Lower_X1                        | lower depth (m) bound                                                     | 
| Upper_X1                        | upper depth (m) bound                                                     | 
| Lower_X2                        | lower longitude (scaled E_km) bound, if included                          | 
| Upper_X2                        | upper longitude (scaled E_km) bound, if included                          | 

`result_list$solution$aggr_strata` is a similar dataframe that contains stratum-specific means and variances for each species included in the optimization.

