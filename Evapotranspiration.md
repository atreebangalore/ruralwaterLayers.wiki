## Evapotranspiration (ET) scripts

What each ET script performs is as follows:

![ET](https://user-images.githubusercontent.com/94048268/172888982-3853b680-ab3e-46f8-beec-9cd349b24892.png)


## getMonthlySEBOP.py

![getmonthSEBOP](https://user-images.githubusercontent.com/94048268/172901097-49145c62-1f5c-4e44-a636-ca7436fe3233.png)

It downloads the SEBOP ET images from the USGS portal for the given year and month provided as arguments. This script requires wget to be installed. The monthly ET zipped and unzipped files gets stored in {Home Dir}/Data/et/sebop. The monthly data for a particular year and two digits for month (e.g. 2016 01). Monthly ET v5 data is available form 200301 to 202205 (as of now).

`Code/atree/scripts/evapotranspiration> python getMonthlySEBOP.py [Year] [Month]`

[USGS monthly ET v5 images](https://edcintl.cr.usgs.gov/downloads/sciweb1/shared/fews/web/global/monthly/etav5/downloads/)

For windows user, download EXE. file and place it in the location C:\Windows\System32 [Windows binaries of GNU Wget](https://eternallybored.org/misc/wget/) 


## clipMonthlySEBOP.py

![clipMonthlySEBOP](https://user-images.githubusercontent.com/94048268/172903677-4ceb464d-ca07-4a45-b269-0ea1f892cf53.png)

The SEBOP ET Global image clipped for the National Boundary extent. Make sure the monthly SEBOP ET image for the desired year-month is downloaded using getMonthlySEBOP.py. soi_national_boundary.shp at {Home Dir}/Data/gis is required. The zipped shape file should be unzipped and paste the sub-files individually in the gis folder. The output SEBOP ET image of getMonthlySEBOP for specified month and year located at {Home Dir}/Data/et/sebop/ in zip format will be the input for this script. 

`Code/atree/scripts/evapotranspiration> python clipMonthlySEBOP.py [Year] [Month]`

[India boundary shapefile](https://drive.google.com/file/d/1qF4DCwZ20z0rOZ8QD5l1i26CJNYJBpYk/view?usp=sharing)


## getWaterYrSEBOP.py

![getWtaerYrSEBOP](https://user-images.githubusercontent.com/94048268/172908403-590b2687-4669-4fc2-bea7-192cd066b9a4.png)

The script downloads Monthly SEBOP ET images, sums the monthly raster values for the water year and clips the water year ET Raster image to National Boundary extent. The water year starts from month 06 (June) of one year to 05 (May) of next year. getWaterYrSEBOP.py will call getMonthlySEBOP.py script to download monthly images. Monthly images along with the annual year SEBOP ET image will be generated as wy{year}_india.tif. The images below are for the year 2016 of the month 01 global and then clipped to India. The last ET SEBOP is the annual image for the year 2016.

`Code/atree/scripts/evapotranspiration> python getWaterYrSEBOP.py [Year]`

**Output**

201601 ET SEBOP monthly image
![et2016](https://user-images.githubusercontent.com/94048268/172912013-81629dfa-9a31-42bc-b5cf-e0a76f93cd4c.png)

201601 ET SEBOP India monthly image
![et2016clipped](https://user-images.githubusercontent.com/94048268/172911462-5629ae5d-5ddd-4ddc-9239-8c330944642b.png)

2016 ET SEBOP India annual image
![et2016Yearly](https://user-images.githubusercontent.com/94048268/172911674-1d8c4b08-bd90-4482-b732-36bee22201df.png)


## getDistrictValues.py

The script helps to extract the ET SEBOP raster pixel values of every district in the chosen state for the water year of imagery. It requires state shape file to be loacated at {Home Dir}\Data\gis\{State Name}_district_boundary.shp, the shapefile should contain the field named 'DISTRICT'. The output will be individual csv files for all districts in the path Code/data/evapotranspiration/SEBOP/yearly/stats.

`Code/atree/scripts/evapotranspiration> python getDistrictValues.py [state] [year]`


## pAnnualDaytimeHrs.py

![pannualDaytimehr](https://user-images.githubusercontent.com/94048268/174784353-3b386d6d-0ba6-41e0-affc-2466264f4918.png)

Mean daily percentage (p) of annual daytime hours for different latitudes calculated as spatial raster with reference to the FAO Blaney-Criddle method. It requires tmax or tmin tif file from IMDHistoricalTif2Daily output as a reference to generate the skeleton of p value tif file. Blaney-Criddle method is used to determine evapotranspiration losses i.e. consumptive use of the crop. The monthly p value tif files are stored in Data folder. If we use 2000 January 01 tif image to create 12 p-value images, then those 12 p-value images can be used for the years 2000 to 2014.

`Code\atree\scripts\evapotranspiration\fao> python pAnnualDaytimeHrs.py [var_type] [filename]`

[FAO Blaney Criddle method](https://www.fao.org/3/s2022e/s2022e07.htm#3.1.3%20blaney%20criddle%20method)


## refCropET.py

![refCropET](https://user-images.githubusercontent.com/94048268/174787190-f7023313-ae51-42ee-910e-96825aa72782.png)

It calculates Reference Crop ET as per FAO This script requires p-value from pAnnualDaytimeHrs.py and mean temperature from IMDHistoricalMeanTemp.py which in-turn requires max and min IMD Temperature Imagery. 

`Code/atree/scripts/evapotranspiration/fao> python refCropET.py [start_yr] [end_yr]`

**Output**

![refCropETOUTPUT](https://user-images.githubusercontent.com/94048268/174818143-d8f01048-0ce5-479c-a9ab-24c0480914b3.png)
