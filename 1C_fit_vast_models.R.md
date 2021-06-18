This script runs VAST to create the underlying operating model for each species

This script does a list of commands:

* Fit VAST model with and without density covariates
* Runs default diagnostics and output plots ([DHARMa](https://github.com/florianhartig/DHARMa) residuals, map of data points and knots, index and cv tables, etc.)
* Simulates data across the spatiotemporal distribution 1000 times. 
* Conducts a 10-fold cross validation and calculates out-of-fold performance: relative root mean square error, relative mean absolute error, predictive negative log-likelihood.

Output from each step is saved, however since some of these objects can be quite large (> 1 GB) these outputs are saved onto an external drive within a created directory called "ExternalDrive/VAST_Runs/" rather than contained within the repo. Two subdirectories are created for each species (named "ExternalDrive/VAST_Runs/SPPNAME/" and "ExternalDrive/VAST_Runs/SPPNAME_depth/") to save runs without and with density (depth) covariates and fit.RData is the saved output from the FishStatsUtils::fit_model() function. Result output from each of the ten cross-validation runs are saved within their own subdirectories (e.g., ExternalDrive/VAST_Runs/SPPNAME/CV_1/, ExternalDrive/VAST_Runs/SPPNAME/CV_2/, ..., ExternalDrive/VAST_Runs/SPPNAME/CV_10/).  

Finally, various diagnostics plots are created and saved within a separate subdirectory (e.g., ExternalDrive/VAST_Runs/SPPNAME/diagnostics/):

* /diagnostics/denisty.pdf: maps predicted density across years
* /diagnostics/omega.png: map of average spatial effect
* /diagnostics/Epsilon.png: map of spatiotemporal effects 
* /diagnostics/Aniso.png: anisometry extent
* /diagnostics/Data_and_knot.png: position of data and knots
* /diagnostics/Data_by_year.png: position of data by years
* /diagnostics/quantile_residuals.png: QQ DHARMAa residual plot
* /diagnostics/quantile_residuals_on_map.png: spatial distribution of DHARMAaresiduals
* /diagnostics/Table_for_SS3.csv: Abundance Index w/ SEs

![Workflow](https://github.com/zoyafuso-NOAA/Optimal_Allocation_GoA/blob/master/graphics/1C_flow.png)