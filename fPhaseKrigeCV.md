Calculation of phase- and year-specific Krige accuracy metrics

## Source
https://github.com/EMRAgit/fPHASE/blob/master/function/fPhaseKrigeCV.R

## Parameters
* DEM.DIR -> directory of digital elevation model (DEM) file
* DEM.GRID -> DEM file name
* DEM.EPSG -> EPSG code of DEM file
* TEMP.PHENO.DOY -> result from function [fDoyCrit](https://github.com/EMRAgit/fPHASE/wiki/fDoyCrit)
* PHASE -> [DWD phase ID](https://github.com/EMRAgit/fPHASE/blob/master/input/NamesPhase.txt)
* PLANT -> [DWD crop type ID](https://github.com/EMRAgit/fPHASE/blob/master/input/NamesPlant.txt)
* YEAR -> year of observation
* OUT.DIR -> directory of filtering result
* F.STD -> statistical filter, which was used in function [fDoyCrit](https://github.com/EMRAgit/fPHASE/wiki/fDoyCrit)

## Output
* QOPT[PLANT]-[PHASE]_[YEAR]_FSTD[1-10].csv -> quantile specific accuracy metrics
  - Q -> quantile
  - R -> Pearson correlation coefficient between observed and critical (filtered) DOYs
  - RMSE -> Root Mean Squared Error between between observed and critical (filtered) DOYs
  - ME ->  Mean Absolute Error between between observed and critical (filtered) DOYs

* CV_[PLANT]-[PHASE]_[YEAR]_FSTD[F.STD].csv -> text file with Krige accuracy metrics
  - MAE -> Mean Absolute Error
  - MSE -> Mean Squared Error
  - COR -> Pearson correlation coefficient
  - RMSE -> Root Mean Squared Error
  - PLANT -> [DWD crop type ID](https://github.com/EMRAgit/fPHASE/blob/master/input/NamesPlant.txt)
  - PHASE -> [DWD phase ID](https://github.com/EMRAgit/fPHASE/blob/master/input/NamesPhase.txt)
  - SN -> Observation sample number 
  - SD -> F.STD value
  - YEAR -> year of observation
