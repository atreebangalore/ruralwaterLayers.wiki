## Evapotranspiration (ET) scripts

What each ET script performs is as follows:

![ET](https://user-images.githubusercontent.com/94048268/172888982-3853b680-ab3e-46f8-beec-9cd349b24892.png)


## getMonthlySEBOP.py

![getmonthSEBOP](https://user-images.githubusercontent.com/94048268/172901097-49145c62-1f5c-4e44-a636-ca7436fe3233.png)

It downloads the SEBOP ET images from the USGS portal for the given year and month provided as arguments. This script requires wget to be installed. The monthly ET zipped and unzipped files gets stored in {Home Dir}/Data/et/sebop. The monthly data for a particular year and two digits for month (e.g. 2016 01). Monthly ET v5 data is available form 200301 to 202205 (as of now).

`python Code/atree/scripts/evapotranspiration/getMonthlySEBOP.py [Year] [Month]`

[USGS monthly ET v5 images](https://edcintl.cr.usgs.gov/downloads/sciweb1/shared/fews/web/global/monthly/etav5/downloads/)

For windows user, download EXE. file and place it in the location C:\Windows\System32 [Windows binaries of GNU Wget](https://eternallybored.org/misc/wget/) 


## clipMonthlySEBOP.py

![clipMonthlySEBOP](https://user-images.githubusercontent.com/94048268/172903677-4ceb464d-ca07-4a45-b269-0ea1f892cf53.png)

The SEBOP ET Global image clipped for the National Boundary extent. soi_national_boundary.shp at {Home Dir}/Data/gis is required. The output SEBOP ET image of getMonthlySEBOP for specified month and year located at {Home Dir}/Data/et/sebop/ in zip format will be the input for this script. The zipped shape file should be unzipped and paste the sub-files individually in the gis folder.



[India boundary shapefile](https://chat.google.com/u/0/api/get_attachment_url?url_type=DOWNLOAD_URL&attachment_token=AAUuIGtX3mEXZlpyylEsZPc%2B54zYn%2FxTa9XjC%2BqdLn%2FYUP6cqZH4hwk08yv4aaUZR6rlDsOXOomU8Dt66%2FkXRlc9Ze65FjnJPzsT4PyLF9jNRhMnPa0NeBGgz9ljoxIVSlyV9Aii%2F9exoVJvxaXz3P26%2FvRVPvDvZltrFhFH5aOfI%2Bx9eRHLWDlWvgZS10FqhgeMmJRqyTKlwBi2A2b9uCuwktOTpecDrffcmNQHNtYXz8yTkOFAb%2BbbcjIaKlQcgDP%2BTQj2HQyaW7OWMV8d8vHk8QeGlHUIBwr6PRP8QYPHPsqRNFOrRsDWwdCSVULbFI8TRyUORdSejk5fcZWkS7kpdI8zZ8%2FZtVHLrvD3skKHNoKKyLyVt%2FKHqhj5544dcZK1soVnd16JoziCTGGKTm1Zz%2FKENUmQCzy%2BxicY91swWILz4kvNmiGbWypuc%2BB7IeaNc%2FC9nbr1uELNybA0Jft6JuZSpxTwcmglO53gdye0&content_type=application%2Fx-zip-compressed&auto=true)