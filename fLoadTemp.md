Load interpolated temperature data for a specific vegetation period
* Germany-wide temperature data are provided by the German Weather Service. For this application, data of each single year are stored in a csv-file, which is related to a polygon shape file (fPHASE/INPUT/WEATHER_GRID_EPSG31467.shp) representing Germany-wide weather grid cells
   - Column 1: GRID_ID of WEATHER_GRID_EPSG31467.shp
   - Columns 2-367: Daily temperatures [°C x 10]

## Source
https://github.com/EMRAgit/fPHASE/blob/master/function/fLoadTemp.R

## Parameters
* PHENO.OBS -> Phenological observations resulting from  function "fImportPhenObs()"
* IN.DIR -> directory with phenological stations' file
* PHENO.STATIONS -> ESRI shape file of all phenological stations
* PHASE -> DWD [phase ID](https://github.com/EMRAgit/fPHASE/blob/master/_input/AvailablePhases.txt)
* PLANT -> DWD [crop type ID](https://github.com/EMRAgit/fPHASE/blob/master/_input/AvailablePhases.txt)
* YEAR -> year of observation
* start.Phase=10 -> determining the starting phase
* start.Day=1 -> determining the starting DOY
* OUTRM -> removal of outliers is TRUE or FALSE
* F.IV = 1.5 -> Removal of outliers by applying a statistical filter, which only considers observations within an interval (F.IV) of 1.5 standard deviations around
the mean of the total data set

## Output
* spatial point object containing year and phase-specific phenological observations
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