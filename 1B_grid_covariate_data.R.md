## Synthesize the Gulf of Alaska grid used in VAST and assigns bathymetry values to each grid cell. The spatial domain of the survey optimization is the Gulf of Alaska divided into a roughly 3.7 km resolution grid resulting in N = 22833 total cells. 

### Data Input: this script uses five spatial layers to create a dataframe of the grid cells.

* ~/data/shapefiles/goa_strata.shp: 
* ~/data/shapefiles/goagrid_polygons.shp
* ~/data/shapefiles/GOA_ALL_nountrawl
* ~/data/extrapolation_grid/GOAThorsonGrid.csv
* ~data/raw_data/split_goa_bathy_ras/: The original bathymetry raster was too large to store on GitHub and thus was split into 9 pieces. In scripts that use the bathymetry raster, the raster pieces are merged using the [SpaDES.tools R package](https://spades-tools.predictiveecology.org/)

### Result output: ~/data/processed/grid_goa.Rdata is created when running this script and contains a dataframe called grid_goa consisting of N rows. Useful fields for this analysis are stated in the table below:

| Field Name          | Description                                 |
|---------------------|---------------------------------------------|
| Area_km2            | num, Area of grid cell in square kilometers |
| Lon                 | num, Longitude                              |
| Lat                 | num, Latitude                               |
| Depth_EFH           | num, Depth in meters                        |
| E_km                | num, Eastings in kilometers, 5N UTM         |
| N_km                | num, Northings in kilometers, 5N UTM        |
| stratum             | int, Stratum ID in current STRS design      |
| trawlable           | logi, is the cell trawlable?                |
| shallower_than_700m | logi, is the cell < 700 m?                  |
| shallow_trawlable   | logi, is the cells trawlable and < 700 m    |

This grid is used as the input grid in VAST and is the spatial 
resolution where the VAST model predicts onto: 

![Spatial domain of the Gulf of Alaska (black), N = 22833.](https://github.com/zoyafuso-NOAA/Optimal_Allocation_GoA/blob/master/graphics/domain.png)
![Workflow](https://github.com/zoyafuso-NOAA/Optimal_Allocation_GoA/blob/master/graphics/1B_flow.png)

