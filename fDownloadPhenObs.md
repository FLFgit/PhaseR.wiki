Download [phenological observations](https://github.com/EMRAgit/fPHASE/blob/master/input/DESCRIPTION_obsgermany_phenology_annual_reporters_crops_historical_en.pdf) from the [DWD Climate Data Centre](https://www.dwd.de/EN/climate_environment/cdc/cdc_node.html) (CDC) Open Data server

## Source
https://github.com/EMRAgit/fPHASE/blob/master/function/fDownloadPhenObs.R

## Parameters
* PLANT -> DWD [crop type ID](https://github.com/EMRAgit/fPHASE/blob/master/_input/AvailablePhases.txt)
* URL -> [URL](ftp://opendata.dwd.de/climate_environment/CDC/observations_germany/phenology/) from where current and historical phenological observations can be downloaded 
* annual=TRUE -> download of annual (TRUE) or immediate observations (FALSE)
* OUT.DIR -> directory of resulting observation data sets
* replace=TRUE -> new observation data sets are replaced by older ones (TRUE) or not (FALSE)

## Output
* [PLANT]_[annual,immediate].txt -> file name of downloaded annual or immediate observation data set
  - Definition of new column names, which are related to the [phenological observations' description](see https://github.com/EMRAgit/fPHASE/blob/master/input/DESCRIPTION_obsgermany_phenology_annual_reporters_crops_historical_en.pdf)
    - QL -> DWD quality level (Qualitaetsniveau)
    - STATION -> ID of a phenological observation station (Stations_id)
    - YEAR-> year of observation (Referenzjahr)
    - PLANT -> DWD plant code (Objekt_id)
    - PHASE -> DWD phase code (Phase_id)
    - DATE -> date of a beginning phenological phase (Eintrittsdatum)
    - QF -> quality flag (Eintrittsdatum_QB)
    - DOY -> day of the year (DOY) of a beginning phenological phase (Jultag)