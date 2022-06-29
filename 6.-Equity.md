## Equity scripts

What each equity script performs is as follows:
![equity](https://user-images.githubusercontent.com/94048268/175515126-e56aeb45-2f5b-4a3e-b140-ae71d7c329c1.png)


## 1_getETValues.py

The script helps in extraction of district wise ET pixel values for chosen States, with the SEBOP annual ET image (from GEE) as input. Output gets saved at Code/atree/outputs/equity as csv file.

`Code/atree/scripts/equity> python 1_getETValues.py [Year] [ST]`

Note:
year - water year for Image filter. (YYYY)
state names - two letter abbreviated state names seperated by comma

ex. `Code/atree/scripts/equity> python 1_getETValues.py 2018 KA,TN`

## 2_calcGiniValues.py

It calculates of Gini coefficient for districts of chosen states, input is csv file of ET values, output of previous script. 

`Code/atree/scripts/equity> python 2_calcGiniValues.py [Year] [ST]`

Note:
year - water year provided in getETValues script. (YYYY)
state names - two letter abbreviated state names seperated by comma.

ex. `Code/atree/scripts/equity> python 2_calcGiniValues.py 2018 KA,TN`