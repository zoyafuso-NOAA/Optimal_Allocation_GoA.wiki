## Synthesize bottom trawl data in the format for the VAST R package.

A vector autoregressive spatiotemporal model ([VAST](https://github.com/James-Thorson-NOAA/VAST)) was used to fit single-species operating models for the survey optimization analysis. Catch and effort data from the Gulf of Alaska groundfish bottom trawl survey was used using data from years 1996, 1999, and the odd years from 2003-2019 (`n_years` = 11 total observed survey years). Two types of models were evaluated for each species (`ns` = 26 species), a model with no density covariates and a model with depth modeled as a quadratic effect. Ten-fold cross-validation was used to calculate the mean out-of-fold relative root-mean square error (RRMSE) and the model with lower RMSE was chosen. Finally, biomass density from each selected candidate model were predicted for each species onto the spatiotemporal domain and density predictions from each species was knitted together to produce a 3D array of density predictions. 

### Data Input: Three major datasets are used to synthesize the CPUE data with the major relevant fields as follows:

* ~/data/raw_data/cpue_GOA_selected_spp.csv.gz: species code, year, stratum, catch, effort, vessel ID, cruise ID, haul ID, weight, and numbers. 

* ~/data/raw_data/haul.csv: haul-specific information including location, date, and recorded depth

* ~data/raw_data/species.csv: key for species codes

* ~data/split_goa_bathy_ras/: The original bathymetry raster was too large to store on GitHub and thus was split into 9 pieces. In scripts that use the bathymetry raster, the raster pieces are merged using the [SpaDES.tools R package](https://spades-tools.predictiveecology.org/)

### Result Output: processed/goa_vast_data_input.csv is the output dataframe with relevant fields:

|      Field Name      |                        Description                       |    Type   |
|:--------------------:|:--------------------------------------------------------:|:---------:|
|         YEAR         | year                                                     |  integer  |
|        SURVEY        | which survey (only "GOA")                                | character |
|     BOTTOM_DEPTH     | recorded bottom depth (m)                                |  integer  |
|  SURFACE_TEMPERATURE | surface temperature (degrees C)                          |  numeric  |
|        EFFORT        | effort (units?)                                          |  numeric  |
|        WEIGHT        | catch weight (kg)                                        |  numeric  |
|       LATITUDE       | latitude                                                 |  numeric  |
|       LONGITUDE      | longitude                                                |  numeric  |
|         DATE         | date of trawl                                            | character |
|          DAY         | day of trawl                                             | integer   |
|         MONTH        | month of trawl                                           | integer   |
|     SPECIES_NAME     | species name, scientific                                 | character |
|      COMMON_NAME     | species name, common                                     | character |
|       DEPTH_EFH      | depth from EFH layer*                                    | numeric   |
|     LOG_DEPTH_EFH    | log of DEPTH_EFH                                         | numeric   |
|   LOG_DEPTH_EFH_CEN  | LOG_DEPTH_EFH centered to a standard normal distribution | numeric   |
| LOG_DEPTH_EFH_CEN_SQ | Square of LOG_DEPTH_EFH_CEN                              | numeric   |

*extracted from the bathymetry layer provided by the EFH work (SOURCE).


![Flowchart](https://github.com/zoyafuso-NOAA/Optimal_Allocation_GoA/blob/master/graphics/1A_flow.png)