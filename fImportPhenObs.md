Import plant-specific phenological observations as result from the function fDownloadPhenObs()

## Source
https://github.com/EMRAgit/fPHASE/blob/master/function/fImportPhenObs.R

## Parameters
* IN.DIR -> directory with downloaded phenological observations
* PLANT -> DWD [crop type ID](https://github.com/EMRAgit/fPHASE/blob/master/_input/AvailablePhases.txt)
* annual=TRUE -> import of annual (TRUE) or immediate observations (FALSE)

## Output
* [Annual,Immediate]Observations_[PLANT].png -> Plot of yearly phase- and plant-specific observations 
* data frame object containing plant-specific phenological observations
    - QL -> DWD quality level
    - STATION -> ID of a phenological observation station
    - YEAR-> year of observation
    - PLANT -> DWD plant code
    - PHASE -> DWD phase code
    - DATE -> date of a beginning phenological phase
    - QF -> quality flag
    - DOY -> day of the year of a beginning phenological phase