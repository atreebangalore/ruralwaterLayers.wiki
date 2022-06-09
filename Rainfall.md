## Rainfall scripts

What each rainfall script performs is as follows:
![rainfall](https://user-images.githubusercontent.com/94048268/172371635-42cf9407-5b0c-4844-918c-10acb172efd5.png)


## tif.py

![tif](https://user-images.githubusercontent.com/94048268/171217067-5882117d-1d06-4fe9-8e27-44b419f09fbd.png)

Tif is a local module which returns a dictionary and that dictionary has three keys 'rain', 'tmin', 'tmax'. In the main file when there is a params and a variable type e.g. params = tif.get_params(), we are accessing a dictionary value.


## IMDHistoricalGrid.py

![imdhistGRID](https://user-images.githubusercontent.com/94048268/171225301-ef33e2ab-3439-48e6-854e-e32052026a55.png)

To open a new terminal, click the + button in the file browser and select the terminal in the new Launcher tab. Open the folder in which the .py files are stored. The scripts downloads Gridded data for Precipitation or Max Temp or Min Temp provided by the Indian Meteorological Department (IMD). The arguments in this script are var_type, start_yr and end_yr, an argument is a means to provide a function more information. Here variable type is string only i.e. it can be rain, tmin or tmax. start_yr is the initial year for which data needs to be downloaded followed by end_yr which is the last year with the recent data available. For the 'rain' data is available from 1901 to 2021 whereas for 'tmin' and 'tmax' 1951 to 2020. The output gets stored in {Home Dir}/Data/imd.

`Code/atree/scripts/rainfall> python IMDHistoricalGrid.py [type] [start_yr] [end_yr]`


## IMDHistoricalGrid2Tif.py

![imdhistGRID2TIF](https://user-images.githubusercontent.com/94048268/171653006-1b0c01ca-845e-4c17-98df-66ff55166995.png)

Information is passed into the function read_convert_write with arguments var_type i.e. rain or tmin or tmax, year (int) year of the IMD grid data, input_folder is location of grid data, output_filepath is location for output tif imagery. This function splits every day data in gridded format into bands of tif imagery using the imdlib module. This script allows us to convert the existing grid files ('rain','tmax' or 'tmin') into the tiff format and puts each in their respective sub-folders. The var_type, start_yr and end_yr inputs are the same as in the previous script. The tiffs can be then analyzed using GIS softwares such as QGIS or ArcGIS. The output below shows annual precipitation imagery for the year 2020.

`Code/atree/scripts/rainfall> python IMDHistoricalGrid2Tif.py [type] [start_yr] [end_yr]`

**Output**

![qgisRain2020tif](https://user-images.githubusercontent.com/94048268/171815141-f7d3ee9b-1217-46fc-ae1d-4f50a7b9ca4c.png)


## IMDHistoricalTif2Daily.py

![imdhistGRID2TIFdaily](https://user-images.githubusercontent.com/94048268/171841006-915b4c04-1b93-401e-9c97-b0f3fe349b6d.PNG)

The script splits the annual imagery bands into individual daily imagery. Function write_band creates a separate tif image for each band's data, arguments are output_filepath for the location of the output tif file, var_type as rain, tmax or tmin, band is the individual day band, height and width of tif image. The other function split_annual_tif splits the annual tif into seperate daily bands and calls write_band to write the daily band into tif imagery with the same arguments as in the previous script i.e. var_type, start_yr and end_yr. At last when called the main function it will split the annual image into daily images. In the output image, band 1 (grey) image 20200101 shows the higher DN (digital number) value as dark blue.

`Code/atree/scripts/rainfall> python IMDHistoricalTif2Daily.py [type] [start_yr] [end_yr]`

**Output**

![qgisRaintif](https://user-images.githubusercontent.com/94048268/171913392-e47e3bba-5b15-4dd3-b8c6-205a18914383.png)


## IMDHistoricalGCP2GEE.py

![GCP2GEE](https://user-images.githubusercontent.com/94048268/172186389-29139098-dca9-4fc5-bd4d-6bb7887759f7.png)

It uploads the tif images from the Google Cloud Platform to Google Earth Engine Assets for a specified year. This script requires gsutil and earthengine cli to be installed, authenticated and configured. It requires Google Console Platform with a new project and created bucket which stores all the uploaded data from system. Create a new service account in GCP and generate a new JSON key which should be saved in the system. Ensure that gsutil is configured with a GCP bucket and has the required access for the authenticated user. GCP bucket should have public access. Earthengine cli should be authenticated with user having permissions to modify the GEE image collection. After running the script it will upload all the files from GCP to GEE. Create a new folder and then the image collection for storing the images in GEE. Ex. if the collection for GEE collection (geecoll) is inside a folder, then the path should be entered (GEEfolderName/GEEcollectionName) 

`Code/atree/scripts/rainfall> python IMDHistoricalGCP2GEE.py [year] [bucketname] [geeuser] [geecoll] [contd]`

Note: contd is the last uploaded Image name for continuation (YYYYMMDD)

Here are some useful links:

[Creating and managing service accounts ](https://cloud.google.com/iam/docs/creating-managing-service-accounts)

[Create and manage service account keys ](https://cloud.google.com/iam/docs/creating-managing-service-account-keys#:~:text=In%20the%20Cloud%20console%2C%20go%20to%20the%20Service%20accounts%20page.&text=Select%20a%20project.,Click%20the%20Keys%20tab.)

[Initializing the gcloud CLI](https://cloud.google.com/sdk/docs/initializing)

[Authorizing the gcloud CLI ](https://cloud.google.com/sdk/docs/authorizing)


![GEEimg](https://user-images.githubusercontent.com/94048268/172190566-63227249-1f0c-4956-a387-7691c8a175e9.png)
One of the uploaded tiff image from the GCP to GEE.


## IMDHistoricalDailySum.py

![IMDdailysum_annual](https://user-images.githubusercontent.com/94048268/172359433-e77966e6-b8a9-4971-a238-ff327934315b.png)

The script sums the input tiff daily IMD images into a single imagery which can be yearly, monthly, water year. For summing up the images it will require daily IMD Rainfall tif from IMDHistoricalTif2Daily.py script. The output below shows the two annual images for the year 2019 and 2020.

`Code/atree/scripts/rainfall> python IMDHistoricalDailySum.py [type] [start_yr] [end_yr] [period]`

Note: Wateryr is from June 1st of start_yr to May 31st of end_yr.

**Output**

![qgisSumrain](https://user-images.githubusercontent.com/94048268/172361075-d21c0a8d-2bd0-434e-a7aa-2af75b63dba5.png)


## effPrecipitation.py

![rainPrecipitation](https://user-images.githubusercontent.com/94048268/172366121-da1aa9f9-73b0-49d9-a66d-6949d75ebb3a.png)

This script requires daily IMD rain tif images in the output folder therefore sequential order of execution should be IMDHistoricalGrid.py - IMDHistoricalGrid2Tif.py - IMDHistoricalTif2Daily.py - effPrecipitation.py. The Effective precipitation calculation from IMD Precipitation as per FAO ([IMD Precipitation FAO](https://www.fao.org/3/s2022e/s2022e08.htm)). The term Effective Rainfall (precipitation) is used to define this fraction of the total amount of rainwater useful for meeting the water need of the crops. Then summing up the input daily IMD images into a single imagery and then it calculates monthly effective precipitation from daily IMD precipitation.

`Code/atree/scripts/rainfall> python effPrecipitation.py [start_yr] [end_yr]`


## IMDHistoricalMeanTemp.py

![tempMean](https://user-images.githubusercontent.com/94048268/172373713-08682849-ccce-400e-b1cf-b15cd5d8898e.png)

The script calculates mean Temperature from Daily IMD min and max Temperature tifs. It utilises the output of IMDHistoricalTif2Daily.py daily Temp 
imagery, so it is mandatory to run the following for both 'tmin' and 'tmax' before executing this script i.e IMDHistoricalGrid.py - IMDHistoricalGrid2Tif.py - IMDHistoricalTif2Daily.py. It first calculates mean for the input imagery list and then save the sum data into tif file. The output gets saved in the folder tmean which includes daily and monthly tifs.

`python Code/atree/scripts/rainfall> python IMDHistoricalMeanTemp.py [start_yr] [end_yr]`