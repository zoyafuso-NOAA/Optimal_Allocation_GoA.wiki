## Knit Single-Species Optimization Results [(knitting_runs_SS.R)](https://github.com/zoyafuso-NOAA/Optimal_Allocation_GoA/blob/master/analysis_scripts/knitting_runs_SS.R)

The results from each run are synthesized in the knitting_runs_SS.R script.  Solutions that correspond to the three boat-effort levels were filtered and are knitted together into result objects. Four variables are saved in the [gulf-wide optimization_knitted_results.RData](https://github.com/zoyafuso-NOAA/Optimal_Allocation_GoA/blob/master/results/full_domain/Single_Species_Optimization/optimization_knitted_results.RData) workspace:

| Variable Name       | Description                                                                 | Class Type and Dimensions                                            |
|---------------------|-----------------------------------------------------------------------------|----------------------------------------------------------------------|
| `settings`          | cvs and sample sizes across districts (domain) and aggregated at the full domain (gulf-wide) for each boat effort and species  | dataframe, `ns_all` * `n_boats` rows, 6 columns                      |
| `res_df`            | stratum id for each cell in the domain                                      | dataframe, `n_cells` rows, `ns_all` * `n_boats` columns              |
| `strata_list`       | Collection of `result_list$solution$aggr_strata` from each run              | list of length   `ns_all` * `n_boats`                                |
| `strata_stats_list` | Collection of stratum-level means and variances across species for each run | list of length `ns_all` * `n_boats`             