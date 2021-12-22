## Survey Simulation and Performance Metrics [(Simulate_Surveys.R)](https://github.com/zoyafuso-NOAA/Optimal_Allocation_GoA/blob/master/analysis_scripts/Simulate_Surveys.R)

Optimized and current stratified survey designs are simulated for each scenario A-M (see main page table)

## Script Inputs

Constants
* ~/data/processed/optimization_data.RData:
* ~/data/processed/grid_goa.RData:
* ~/data/processed/prednll_VAST_models.RData:
* ~/data/processed/VAST_fit_I_gct.RData:

Station allocations for current strata
* data/GOA 2019 stations by stratum.xlsx
* data/GOA2019_ 3 boat_825_RNDM_stations.xlsx

Function to simulate survey and report estimated index, CV, and bias of index
* modified_functions/sim_fns.R

For each scenario option, species are looped and within each loop, the simulated densities stored on an external drive from script [1C_fit_vast_models.R](https://github.com/zoyafuso-NOAA/Optimal_Allocation_GoA/blob/master/analysis_scripts/1C_fit_vast_models.R) are loaded, e.g.:

* External_Drive/species_name/simulated_data.RData

1000 survey replicates are conducted for each of the three levels of boat effort. A unique seed is set for each survey replicate. 

## Script Outputs
For each scenario, simulation results are saved as an RData file (simulation_results.RData) in the following format: ~results/scenario_LETTER/Multispecies_Optimization/Str_strata_number/simulation_results.RData. The following objects are stored in that RData fie.. 

| Variable Name                  | Description                                              | Class Type and Dimensions                                            |
|--------------------------------|----------------------------------------------------------|----------------------------------------------------------------------|
| `STRS_sim_index`               | Estimated gulf-wide abundance index                      | array; dim(`n_years`, `ns_all`, `n_boats`, `n_iters`)                |
| `STRS_sim_cv`                  | Estimated CV of gulf-wide abundance index                | array; dim(`n_years`, `ns_all`, `n_boats`, `n_iters`)                |
| `STRS_rel_bias_est`            | Relative bias of estimated gulf-wide index               | array; dim(`n_years`, `ns_all`, `n_boats`, `n_iters`)                |
|                                |                                                          |                                                                      |
| `STRS_rel_bias_index_district` | Relative bias of estimated index by district             | array; dim(`n_years`, `ns_all`, `n_boats`,`n_districts`,  `n_iters`) |
| `STRS_log_bias_index_district` | Relative bias (log-ratio) of estimated index by district | array; dim(`n_years`, `ns_all`, `n_boats`,`n_districts`,  `n_iters`) |
|                                |                                                          |                                                                      |
| `STRS_true_cv_array`           | True CV                                                  | array; dim(`n_years`, `ns_all`, `n_boats`)                           |
| `STRS_rrmse_cv_array`          | Relative root mean square error of the CV                | array; dim(`n_years`, `ns_all`, `n_boats`)                           |
