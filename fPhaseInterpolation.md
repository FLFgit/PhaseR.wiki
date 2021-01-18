Interpolation of filtered phenological observations

## Source
https://github.com/EMRAgit/fPHASE/blob/master/function/fPhaseInterpolation.R

## Parameters
* PHASE -> [DWD phase ID](https://github.com/EMRAgit/fPHASE/blob/master/input/NamesPhase.txt)
* PLANT -> [DWD crop type ID](https://github.com/EMRAgit/fPHASE/blob/master/input/NamesPlant.txt)
* YEAR -> year of observation
* OUT.DIR -> directory of interpolation result
* Q

## Output
* QOPT[PLANT]-[PHASE]_[YEAR]_FSTD[1-10].csv -> quantile specific accuracy metrics
  - Q -> quantile
  - R -> Pearson correlation coefficient between observed and critical (filtered) DOYs
  - RMSE -> Root Mean Square Error between between observed and critical (filtered) DOYs
  - ME ->  Mean Absolute Error between between observed and critical (filtered) DOYs