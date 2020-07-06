Load interpolated temperature data for a specific vegetation period
* Germany-wide temperature data are provided by the German Weather Service. For this application, data of each single year are stored in a csv-file, which is related to a polygon shape file (fPHASE/INPUT/WEATHER_GRID_EPSG31467.shp) representing Germany-wide weather grid cells:
   - Column 1: GRID_ID of WEATHER_GRID_EPSG31467.shp
   - Columns 2-367: Daily temperatures [°C x 10]
* For summer crops, the year-specific temperatures are extracted. Winter crops also consider the temperatures of the previous year.

## Source
https://github.com/EMRAgit/fPHASE/blob/master/function/fLoadTemp.R

## Parameters
* PHASE.STATION -> result from function [fPhaseStation](https://github.com/EMRAgit/fPHASE/wiki/fPhaseStation)
* IN.DIR -> directory with csv-files of daily temperatures
* PARAMETER = csv-file prefix


## Output
* data frame 
  - STATION: ID of a phenological observation station
  - ID: object ID
  - X: X coordinate ([https://spatialreference.org/ref/epsg/31467/](EPSG 31467))
  - Y: Y coordniate ([https://spatialreference.org/ref/epsg/31467/](EPSG 31467))
  - GRID_ID: IDs of grid cell polygone shape file 
  - QL: DWD quality level
  - YEAR: year of observation
  - PLANT: DWD plant code
  - PHASE: DWD phase code
  - DATE: date of a beginning phenological phase
  - QF: quality flag 
  - DOY: day of the year of a beginning phenological phase
  - DOY_start: starting DOY, from which temperature sums are calculated