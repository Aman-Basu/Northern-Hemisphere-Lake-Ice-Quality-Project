# Data briefings

The following files and folders are required to run the `NH_lake_ice_quality.Rmd` script;

1.  `ice_quality_data_master.csv` (in-situ time series ice-quality data)

2.  `ice_av_ts_range_hylak_4.csv` (Range of the years each lakes have been sampled)

3.  `lakewise_ERA5.zip` (ERA5 meteorology data - unzip the file and keep all the small files in the lekewise_ERA5 folder)

4.  `hylak_shapefile_req.zip` (HydroLAKE plolygons - unzip the file and keep all the small files in the hydrolakes_req folder)

5.  `land_use_files.zip` (HILDA+ landcover files - unzip the file and keep all the small files in the hildap_GLOB-v1.0_lulc-states folder)

6.   the folders and the contents of `bathymetry_req` and `coastline` are not used for training the final model but kept for reproducibility perposes (unzip the file and keep all the small files in their respective folders to run the code) 

7.   Keep the `antecedents` and `invariants` folders inside the `Data` folder for temporary file storages

these datasets are available from \<https://doi.org/10.6084/m9.figshare.30789086\> . Copy all the contents, unzip and keep under `Data` folder to run the code. 

