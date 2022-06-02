## Rainfall scripts

What each script performs is as follows:
![rainfall](https://user-images.githubusercontent.com/94048268/171434673-5bb18814-42d3-4e04-bcbf-436887186c8a.png)


## tif.py

![tif](https://user-images.githubusercontent.com/94048268/171217067-5882117d-1d06-4fe9-8e27-44b419f09fbd.png)

Tif is a local module which returns a dictionary and that dictionary has three keys 'rain', 'tmin', 'tmax'. In the main file when there is a params and a variable type e.g. params = tif.get_params(), we are accessing a dictionary value.


## IMDHistoricalGrid.py

![imdhistGRID](https://user-images.githubusercontent.com/94048268/171225301-ef33e2ab-3439-48e6-854e-e32052026a55.png)

To open a new terminal, click the + button in the file browser and select the terminal in the new Launcher tab. Open the folder in which the .py files are stored. The scripts downloads Gridded data for Precipitation or Max Temp or Min Temp provided by the Indian Meteorological Department (IMD). The output gets stored in {Home Dir}/Data/imd.

`Code/atree/scripts/rainfall> python IMDHistoricalGrid.py [type] [start_yr] [end_yr]`


## IMDHistoricalGrid2Tif.py

![imdhistGRID2TIF](https://user-images.githubusercontent.com/94048268/171653006-1b0c01ca-845e-4c17-98df-66ff55166995.png)

This script allows us to convert the existing grid files into the tiff format which can be analyzed using GIS softwares such as QGIS, ArcGIS.

`Code/atree/scripts/rainfall> python IMDHistoricalGrid2Tif.py [type] [start_yr] [end_yr]`

**Output**

![qgisRaintif](https://user-images.githubusercontent.com/94048268/171655788-cda46536-217f-4117-ab62-a412f7640345.png)

We will use QGIS for visualization.