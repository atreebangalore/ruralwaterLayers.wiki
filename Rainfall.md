## Rainfall scripts

What each script performs is as follows:
![rainfall](https://user-images.githubusercontent.com/94048268/171813236-4d44c55f-be79-40f0-b552-f49ecebb2c76.png)


## tif.py

![tif](https://user-images.githubusercontent.com/94048268/171217067-5882117d-1d06-4fe9-8e27-44b419f09fbd.png)

Tif is a local module which returns a dictionary and that dictionary has three keys 'rain', 'tmin', 'tmax'. In the main file when there is a params and a variable type e.g. params = tif.get_params(), we are accessing a dictionary value.


## IMDHistoricalGrid.py

![imdhistGRID](https://user-images.githubusercontent.com/94048268/171225301-ef33e2ab-3439-48e6-854e-e32052026a55.png)

To open a new terminal, click the + button in the file browser and select the terminal in the new Launcher tab. Open the folder in which the .py files are stored. The scripts downloads Gridded data for Precipitation or Max Temp or Min Temp provided by the Indian Meteorological Department (IMD). The arguments in this script are var_type, start_yr and end_yr, an argument is a means to provide a function more information. Here variable type is string only i.e. it can be rain, tmin or tmax. start_yr is the initial year for which data needs to be downloaded followed by end_yr which is the last year with the recent data available. For the 'rain' data is available from 1901 to 2021 whereas for 'tmin' and 'tmax' 1951 to 2020. The output gets stored in {Home Dir}/Data/imd.

`Code/atree/scripts/rainfall> python IMDHistoricalGrid.py [type] [start_yr] [end_yr]`

Output for an annual imagery is as follows:

![qgisRain2020tif](https://user-images.githubusercontent.com/94048268/171815141-f7d3ee9b-1217-46fc-ae1d-4f50a7b9ca4c.png)


## IMDHistoricalGrid2Tif.py

![imdhistGRID2TIF](https://user-images.githubusercontent.com/94048268/171653006-1b0c01ca-845e-4c17-98df-66ff55166995.png)

This script allows us to convert the existing grid files ('rain','tmax' or 'tmin') into the tiff format and puts each in their respective sub-folders The tiffs can be then analyzed using GIS softwares such as QGIS or ArcGIS. 


`Code/atree/scripts/rainfall> python IMDHistoricalGrid2Tif.py [type] [start_yr] [end_yr]`

**Output**

![qgisRain2020tif](https://user-images.githubusercontent.com/94048268/171815141-f7d3ee9b-1217-46fc-ae1d-4f50a7b9ca4c.png)

We will use QGIS for visualization.