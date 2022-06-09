## Evapotranspiration (ET) scripts

What each ET script performs is as follows:

![ET](https://user-images.githubusercontent.com/94048268/172888982-3853b680-ab3e-46f8-beec-9cd349b24892.png)


## getMonthlySEBOP.py

![getmonthSEBOP](https://user-images.githubusercontent.com/94048268/172901097-49145c62-1f5c-4e44-a636-ca7436fe3233.png)

It downloads the SEBOP ET images from the USGS portal for the given year and month provided as arguments. This script requires wget to be installed. The monthly ET zipped and unzipped files gets stored in data/et/sebop. The monthly data for a particular year and two digits for month (e.g. 2016 01). Monthly ET v5 data is available form 200301 to 202205 (as of now).

`python Code/atree/scripts/evapotranspiration/getMonthlySEBOP.py [Year] [Month]`

[USGS monthly ET v5 images](https://edcintl.cr.usgs.gov/downloads/sciweb1/shared/fews/web/global/monthly/etav5/downloads/)

For windows user, download EXE. file and place it in the location C:\Windows\System32 [Windows binaries of GNU Wget](https://eternallybored.org/misc/wget/) 