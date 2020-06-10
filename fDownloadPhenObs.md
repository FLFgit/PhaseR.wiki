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
* [Plant-ID]_[annual,immediate].txt -> file name of downloaded annual or immediate observation data set
  - Columns
    - Qualitetsniveau -> DWD quality level 
    - STATION_ID -> ID of a phenological observation station
    - Referenzjahr -> year of observation 
    - Objekt_id.Pflanze -> plant ID (DWD code)
    - Phase_id.Phase -> phase ID (DWD code)
    - Eintrittsdatum -> date of a beginning phenological phase
    - Eintrittsdatum_QB -> quality flag
    - Jultag -> day of the year (DOY) of a beginning phenological phase 