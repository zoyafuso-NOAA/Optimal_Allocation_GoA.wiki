## Survey Simulation and Performance Metrics [(Simulate_Surveys.R)](https://github.com/zoyafuso-NOAA/Optimal_Allocation_GoA/blob/master/analysis_scripts/Simulate_Surveys.R): Optimized and current stratified survey designs are simulated on the spatial domain for each observed year. For a given combination of the optimized survey--number of strata and level of optimization (district or gulf-wide)-- and the current survey three result objects are saved. The result names are long but the codes are generally:

SUR_XXX_YYY_STR_ZZZ_AAA.RData

XXX refers to either the optimized (XXX = opt) or current  (XXX = cur) survey.

YYY refers to whether the optimization was conducted on the gulf-wide scale 
(YYY = full_domain) or separately for each district (YYY = district)

ZZZ refers to how many strata the optimized survey has (10 or 15 total for 
the gulf-wide optimization or 3 or 5 strata per district for the 
district-wide optimization).

AAA refers to the result type. AAA = simulation_result has the true cv and
relative root mean square error of CV associated with the mean density 
estimates. Within this RData file are the following variables:

* `SUR_XXX_YYY_STR_ZZZ_true_cv` and `SUR_XXX_YYY_STR_ZZZ_rrmse_cv` are 4-D
arrays with dimensions (`n_obs_cv`, `n_years`, `ns_all`, `n_boats`). 
These arrays hold the true cv and rrmse of cv for each observation cv 
scenario, year, species, and number of boats. 

* `SUR_XXX_YYY_STR_ZZZ_sim_mean`, `SUR_XXX_YYY_STR_ZZZ_sim_cv`,
`SUR_XXX_YYY_STR_ZZZ_rb_agg`, and `SUR_XXX_YYY_STR_ZZZ_log_rb_agg`,
are 5-D arrays with dimensions (`n_obs_cv`, `n_years`, `ns_all`, `n_boats`,
`n_iters`). These arrays hold the estimated sample means and cvs, relative bias, 
andclog bias ratio for each observation cv scenario, year, species, number of
boats, and survey replicate. Bias estimates are calculated for the 
abundance indices. 

AAA = rb_district has the relative bias of the abundance index. Within this
RData file is the variable `SUR_XXX_YYY_STR_ZZZ_rb_district`, a 5-D array
with dimensions (`n_obs_cv`, `n_years`, `ns_all`, `n_boats`, `n_iters`).

AAA = log_rb_district has the log bias ratio of the abundance index. Within 
this RData file is the variable `SUR_XXX_YYY_STR_ZZZ_log)rb_district`, a 5-D
array with dimensions (`n_obs_cv`, `n_years`, `ns_all`, `n_boats`, `n_iters`).
