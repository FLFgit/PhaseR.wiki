Calculation of effective temperatures and temperature summation
* For a specfic vegetation period and phase, the corresponding phenological observations and daily temperatures are coupled.
* Before the actual temperature summation, plant-specific base temperatures are substracted, negative temperatures are deleted and the remaing temperature values are weighted by a day length factor. 

## Source
https://github.com/EMRAgit/fPHASE/blob/master/function/fTeffSum.R

## Parameters
* TEMP.GRID -> result from function [fPhaseStation](https://github.com/EMRAgit/fPHASE/wiki/fPhaseStation)
* PHASE.STATION -> result from function [fLoadTemp](https://github.com/EMRAgit/fPHASE/wiki/fLoadTemp)

## Output
* GRID_ID
* LON
* LAT
* STATION_ID
* YEAR
* PLANT
* PHASE
* DATE
* DOY
* DOY_start
* T