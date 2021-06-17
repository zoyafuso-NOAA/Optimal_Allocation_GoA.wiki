## Knit Multispecies Optimization Results [(knitting_runs.R)](https://github.com/zoyafuso-NOAA/Optimal_Allocation_GoA/blob/master/analysis_scripts/knitting_runs.R)

The results from each multispecies survey optimization run are synthesized in the knitting_runs_MS.R script. The runs that were associated with each level of boat effort (1, 2, or 3 boats), both scales of the optimization (gulf-wide or district-level) and each total number of strata (10 or 15 strata for the gulf-wide optimization and three or five strata per district for the district-level optimization) resulting in 12 unique optimized solutions. Four variables are saved in the [~/results/optimization_knitted_results.RData](https://github.com/zoyafuso-NOAA/Optimal_Allocation_GoA/blob/master/results/MS_optimization_knitted_results.RData) workspace:

| Variable Name       | Description                                                                 | Class Type and Dimensions                                            |
|---------------------|-----------------------------------------------------------------------------|----------------------------------------------------------------------|
| `settings`          | Expected CVs across species and total sample sizes for each level of boat effort, scale of the optimization, and each total number of strata  | dataframe, 12 rows, 6 columns                      |
| `res_df`            | stratum id for each cell in the domain                                      | dataframe, `n_cells` rows, 12 columns              |
| `strata_list`       | Collection of `result_list$solution$aggr_strata` from each run              | list of length   12                                |
| `strata_stats_list` | Collection of stratum-level means and variances across species for each run | list of length 12             

The result objects in each of these objects are similarly indexed, so querying the two-boat, five strata per district, district-level results corresponds to the fifth row of `settings`, fifth column of `res_df`, and the fifth element in the `strata_list` and `strata_stats_list` lists.  