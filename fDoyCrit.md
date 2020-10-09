Determination of optimal quantiles and days the year (DOY) on which quantiles of phase-specific temperature sums are exceeded"
*

## Source
https://github.com/EMRAgit/fPHASE/blob/master/function/fDoyCrit.R

## Parameters
* TEMP.PHENO
* OUT.DIR
* F.STD1=1.5

## Output
Shape file of phase-specific daily temperatures and temperature sums
* GRID_ID -> raster cell ID related to WEATHER_GRID_EPSG31467.shp
* LON -> Longitude ([EPSG 4326](https://spatialreference.org/ref/epsg/4326/))
* LAT -> Latitude ([EPSG 4326](https://spatialreference.org/ref/epsg/4326/))
* STATION_ID -> ID of a phenological observation station
* YEAR -> year of observation
* PHASE -> [DWD phase ID](https://github.com/EMRAgit/fPHASE/blob/master/input/NamesPhase.txt)
* PLANT -> [DWD crop type ID](https://github.com/EMRAgit/fPHASE/blob/master/input/NamesPlant.txt)
* DATE -> date of a beginning phenological phase
* DOY ->  day of the year of a beginning phenological phase
* DOY_start -> starting DOY, from which temperature sums are calculated
* T[1:365] -> daily temperatures [°C x 10] of the year of harvest
* T[-X:-1] -> only for winter crops: daily temperatures [°C x 10] of the year of sowing (-X=DOY-365) beginning with the DOY of sowing
* T_SUMS -> phase- and station-specific temperature sums