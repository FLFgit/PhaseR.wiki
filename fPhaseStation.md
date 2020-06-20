Coupling of year- and phase-specific observations and phenological stations

## Approach
A shape file of all phenological stations is related to year- and phase-specific observations, which result from fImportPhenObs function. During the coupling operation, the actual observed phase-specific days of the year (DOY) and the corresponding starting DOYs are determined.

## Source
https://github.com/EMRAgit/fPHASE/blob/master/function/fPhaseStation.R

## Parameters
* PHENO.OBS -> 
* IN.DIR -> directory with phenological stations' file
* PHENO.STATIONS -> ESRI shape file of all phenological stations
* PHASE -> DWD [phase ID](https://github.com/EMRAgit/fPHASE/blob/master/_input/AvailablePhases.txt)
* PLANT -> DWD [crop type ID](https://github.com/EMRAgit/fPHASE/blob/master/_input/AvailablePhases.txt)
* YEAR -> year of observation
* start.Phase=10 -> determining the starting phase
* start.Day=1 -> determining the starting DOY
* OUTRM -> removal of outliers is TRUE or FALSE

## Output
