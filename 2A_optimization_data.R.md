## Input Data and constants [(optimization_data.R)](https://github.com/zoyafuso-NOAA/Optimal_Allocation_GoA/blob/master/analysis_scripts/optimization_data.R)

[Video Overview](https://user-images.githubusercontent.com/60302777/120702226-afcca780-c468-11eb-9ae3-9de8bd1cecd6.mp4)

Data for the optimization were synthesized in the optimization_data.R script. 
It's purpose is to take the VAST model density predictions and create an input 
dataset in the form that is used in the SamplingStrata package. The depth and 
E_km fields are used as strata variables. The script creates an .RData file 
called optimization_data.RData is saved in the [data/](https://github.com/zoyafuso-NOAA/Optimal_Allocation_GoA/tree/master/data)  
directory. Many of the constants used throughout the subsequent scripts are
also assigned here. The output of this script is an RData file called
[optimization_data.RData](https://github.com/zoyafuso-NOAA/Optimal_Allocation_GoA/blob/master/data/optimization_data.RData)
and contains the following variables and constants: 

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
| `n_cells`             | Total number of grid cells in the spatial domain, (`n_cells` = 23339 cells)                                                                 | numeric vector, length 1                   |
| `n_years`             | Total number of years with data, (`n_years` = 11 years between 1996-2019)                                                               | numeric vector, length 1                   |
| `year_set`            | Sequence of years over the temporal domain (1996 - 2019)                                                                            | numeric vector, length 24                  |
| `years_included`      | Indices of years with data                                                                                                          | numeric vector, length `n_years`               |
| `n_districts`      | Total number of Gulf of Alaska FMP management districts (5)                                                                               | numeric vector, length 1                   |
| `districts`           | names of the five (5) Gulf of Alaska FMP management districts with W and E boundaries                                                                  | dataframe, nrow = `n_districts` |
| `district_vals`       | district index for each cell in the spatial domain                                                                                     | numeric vector, length `n_cells` |
| `inpfc_vals_current`   | International North Pacific Fisheries Commission (INPFC) statistical areas index for each cell in the spatial domain                  | numeric vector, length `n_cells` |
| `n_iters`             | Total number of times a survey is simulated, (`n_iters` = 1000)                                                                        | numeric vector, length 1                   |
| `true_mean`           | True mean densities for each species and year. This is the "truth" that is used in the performance metrics when simulating surveys  | numeric matrix, `ns_all` rows, `n_years` columns |
| `true_index`          | True abundance index for each species and year. This is the "truth" that is used in the performance metrics when simulating surveys | numeric matrix, `ns_all` rows, `n_years` columns |
| `true_index_district` | True abundance index for each species and year for each management district. This is the "truth" that is used in the performance metrics when simulating surveys | numeric array, dimensions: `ns_all`, `n_years`, `n_districts` |

`frame_all` and `frame_district` is the main data input used in the gulf-wide
and district-level optimizations, respectively. Both dataframes had`n_cells`
rows with useful fields:

| Field Name           | Description                                                                                                                                         |
|----------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------|
| domainvalue          | management district id (1, 2, ..., `n_districts` for frame_district or 1 for frame_all)                                                             |
| id                   | unique ID for each sampling cell                                                                                                                    |
| X1                   | strata variable 1: longitude in eastings (km). Because the optimization does not read in negative values, the values are scaled so that the lowest value is 0 |
| X2                   | strata variable 2: depth of cell (m)                                                                                                                |
| WEIGHT               | number of observed years                                                                                                                            |
| Y1, Y2, ...          | density for a given cell summed across observed years for  each species                                                                             |
| Y1_SQ_SUM, Y2_SQ_SUM | density-squared for a given cell, summed across observed  years for each species  |

![Workflow](https://github.com/zoyafuso-NOAA/Optimal_Allocation_GoA/blob/master/graphics/2A_flow.png)