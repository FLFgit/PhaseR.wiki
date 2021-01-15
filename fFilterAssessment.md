Assessment of filtered observation variants

## Source
https://github.com/EMRAgit/fPHASE/blob/master/function/fFilterAssessment.R

## Parameters
* IN.DIR -> directory of files containing Krige accuracy metrics (result from function [fPhaseKrigeCV](https://github.com/EMRAgit/fPHASE/wiki/fPhaseKrigeCV))
* PHASE -> [DWD phase ID](https://github.com/EMRAgit/fPHASE/blob/master/input/NamesPhase.txt)
* PLANT -> [DWD crop type ID](https://github.com/EMRAgit/fPHASE/blob/master/input/NamesPlant.txt)
* YEARS -> years of observation

## Output
* [ACC]_[PLANT]-[PHASE].csv -> plant- and phase-specific accuracy metric variants
  - MAE -> Mean Absolute Error
  - MSE -> Mean Squared Error
  - COR -> Pearson correlation coefficient
  - RMSE -> Root Mean Squared Error
  - PLANT -> [DWD crop type ID](https://github.com/EMRAgit/fPHASE/blob/master/input/NamesPlant.txt)
  - PHASE -> [DWD phase ID](https://github.com/EMRAgit/fPHASE/blob/master/input/NamesPhase.txt)
  - SN -> Observation sample number 
  - SD -> F.STD value
  - YEAR -> year of observation
  - OPT -> result of COR*SN/MAE

* [OPT]_[PLANT]-[PHASE].csv -> optimal plant-, phase- and year-specific accuracy metric variants with OPT=max
  - MAE -> Mean Absolute Error
  - MSE -> Mean Squared Error
  - COR -> Pearson correlation coefficient
  - RMSE -> Root Mean Squared Error
  - PLANT -> [DWD crop type ID](https://github.com/EMRAgit/fPHASE/blob/master/input/NamesPlant.txt)
  - PHASE -> [DWD phase ID](https://github.com/EMRAgit/fPHASE/blob/master/input/NamesPhase.txt)
  - SN -> Observation sample number 
  - SD -> F.STD value
  - YEAR -> year of observation
  - OPT -> maximum value of COR*SN/MAE