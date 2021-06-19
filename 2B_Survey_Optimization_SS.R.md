## Survey Optimization--Single Species Optimizations [(Survey_Optimization_SS.R)](https://github.com/zoyafuso-NOAA/Optimal_Allocation_GoA/blob/master/analysis_scripts/Survey_Optimization_SS.R)

[Video Overview](https://user-images.githubusercontent.com/60302777/120753219-b33f4d80-c4bf-11eb-88e1-f2a52f5faab0.mp4)

## Data Input: 

* ~/data/processed/grid_goa.RData: goa grid with bathymetry
* ~/data/processed/optimization_data.RData: constants and optimization data input

Gulf-wide and district-level single-species optimizations are first conducted. Ten strata are used for the gulf-wide optimization and five strata per district are used for the district-level optimization. Optimized single-species CVs are used as the lower limit for the subsequent multispecies survey optimizations, so we need to conduct these single-species analyses first. 

## Result Output: 

Optimizations were conducted at each boat effort level (../boat1, ../boat2, ../boat3). Each run of the optimization is saved in its own directory, which contains the following files:

| File Name                  | Description                                                         |
|----------------------------|---------------------------------------------------------------------|
| output/plotdom1.png        | Genetic algorithm results                                           |
| output/outstrata.txt       | Stratum-level means and variances for each species                  |
| solution.png               | Low-quality snapshot of the solution mapped onto the spatial domain |
| solution_with_stations.png | Low-quality snapshot of the solution mapped onto the spatial domain with simulated locations of stations |
| result_list.RData          | Result workspace of the optimization                                |

The result_list.RData workspace contains a named list called `result_list`, 
which consists of the relevant elements:

| Variable Name                | Description                                    | Class Type and Dimensions                                            |
|------------------------------|------------------------------------------------|----------------------------------------------------------------------|
| `result_list$CV_constraints` | expected CV across species                     | numeric vector, length `ns_opt` if multispecies, 1 if single species |
| `result_list$n`              | optimized total sample size                    | numeric, length 1                                                    |
| `result_list$sol_by_cell`    | stratum id for each cell in the spatial domain | numeric, length 1                                                    |

`result_list$sum_stats` is a dataframe contains important 
stratum-specific characteristics of the optimized solution:
| Field Name                      | Description                                                               |
|---------------------------------|---------------------------------------------------------------------------|
| stratum_id                      | unique integer stratum id                                                 | 
| Domain                          | distict integer id (1 if gulf-wide solution)                              |
| Stratum                         | stratum number within Domain id (not to be confused with stratum_id)      |
| Population                      | total number of sampling units                                            | 
| Allocation                      | total number of stations allocated (`round(result_list$sum_stats$SOLUZ)`) | 
| SOLUZ                           | original solution allocation from Bethel algorithm                        | 
| wh                              | sampling rate (Allocation / Population)                                   | 
| Wh                              | stratum weight (Population / `n_cells`)                                   |
| Lower_X1                        | lower longitude (scaled E_km) bound                                       | 
| Upper_X1                        | upper longitude (scaled E_km) bound                                       | 
| Lower_X2                        | lower depth (m) bound                                                     | 
| Upper_X2                        | upper depth (m) bound                                                     | 

`result_list$solution$aggr_strata` is a similar dataframe that contains stratum-specific means and variances for each species included in the optimization.
