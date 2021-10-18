## Survey Optimization--Multi-Species Optimizations [(Survey_Optimization.R)](https://github.com/zoyafuso-NOAA/Optimal_Allocation_GoA/blob/master/analysis_scripts/Survey_Optimization.R)

## Data Input: 

* ~/data/processed/grid_goa.RData: goa grid with bathymetry
* ~/data/processed/optimization_data.RData: constants and optimization data input
* ~/results/full_domain/Single_Species_Optimization/optimization_knitted_results.RData: single species gulf-wide optimal survey solutions 
* ~/results/district/Single_Species_Optimization/optimization_knitted_results.RData: single species district-level optimal survey solutions 

Multispecies optimizations are conducted for each boat level and two levels of total number of strata: 10 and 15 total strata for the gulf-wide survey optimizations (full_domain/) and three and five strata per district for the district-level survey optimizations. 

## Result Output:

Results from each run of the optimization are saved in a unique own directory (e.g., ~/results/full_domain/boat1/Str10/Run1/)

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
| `result_list$CV_constraints` | expected CV across species                     | numeric vector, length `ns_opt` |
| `result_list$n`              | optimized total sample size                    | numeric, length 1                                                    |
| `result_list$sol_by_cell`    | stratum id for each cell in the spatial domain | numeric, length 1                                                    |

`result_list$sum_stats` is a dataframe contains important stratum-specific characteristics of the optimized solution:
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
