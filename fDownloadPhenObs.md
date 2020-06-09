Download phenological observations from the [DWD Climate Data Centre](https://www.dwd.de/EN/climate_environment/cdc/cdc_node.html) (CDC) Open Data

## Source
https://github.com/EMRAgit/fPHASE/blob/master/function/fDownloadPhenObs.R

## Parameters
* PLANT -> DWD [crop type ID](https://github.com/EMRAgit/fPHASE/blob/master/_input/AvailablePhases.txt)
* URL -> [URL](ftp://opendata.dwd.de/climate_environment/CDC/observations_germany/phenology/) from where current and historical phenological observations can be downloaded 
* annual=TRUE -> download of annual (TRUE) or immediate observations (FALSE)
* OUT.DIR -> directory of resulting observation data sets
* replace=TRUE -> new observation data sets replace older ones (TRUE) or not (FALSE)

## Results
* [Plant-ID]_[annual,immediate].txt -> file name of downloaded observation data set
  - Columns
    - Qualitetsniveau
    - STATION_ID
    - Referenzjahr
    - Objekt_id.Pflanze
    - Phase_id.Phase
    - Eintrittsdatum
    - Eintrittsdatum_QB
    - Jultag