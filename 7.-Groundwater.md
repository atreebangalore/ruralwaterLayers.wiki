## Groundwater scripts

What each ET script performs is as follows:

![groundwater](https://user-images.githubusercontent.com/94048268/176418880-16180600-7712-42b1-935c-453490d9c113.png)


## 1_gw_preProcess.py

The script reads in a groundwater levels dataset and pre-processes it. Preprocessing involves subsetting by State if needed, removing nulls, duplicates and duplicate geometries, then saving to CSV, SHP (with data) and SHP (geoms only).

`Code/atree/scripts/groundwater/levels> python 1_gw_preProcess.py [ST]`



## 2_gw_elevations.py

It computes elevations for a point shape file of well locations. Reads in a pre-processed groundwater layer (SHP) and returns elevations of depth-to-water (above MSL) as csv and shp.

`Code/atree/scripts/groundwater/levels> python 2_gw_elevations.py [ST]`


## 3_gw_RechargeDischarge

Reads in a pre-processed groundwater layer, with depth to water (above MSL) (CSV) and returns monsoon recharge, non-monsoon discharge.

`Code/atree/scripts/groundwater/levels> python 3_gw_rechargedischarge.py [ST]`


## 4_gw_levels_Rasterize

It reads in a pre-processed groundwater LEVELS layer (CSV) and returns tif reads in a pre-processed groundwater LEVELS layer (STEP 1 o/p) (CSV) and returns tif.

`Code/atree/scripts/groundwater/levels> python 4_gw_levels_rasterize.py [ST] [MONTH]` # MONTH e.g. may-96, nov-9


## gw_utils.py

This script includes a few functions that are used in the groundwater scripts.