Import plant-specific phenological observations as result from the function fDownloadPhenObs()

## Source
https://github.com/EMRAgit/fPHASE/blob/master/function/fImportPhenObs.R

## Parameters
* IN.DIR -> directory with downloaded phenological observations
* PLANT -> DWD [crop type ID](https://github.com/EMRAgit/fPHASE/blob/master/_input/AvailablePhases.txt)
* annual=TRUE -> import of annual (TRUE) or immediate observations (FALSE)

## Output
* data frame object containing plant-specific phenological observations
* 