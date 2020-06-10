# fPHASE wiki
The PHASE model enables the automatic derivation of Germany-wide raster data representing beginning phenological development stages of natural and cultivated plants (phases). The wiki provides information about the R functions' inputs, outputs and parameters. The functions are implemented within the programming environment of [**R**](https://www.r-project.org). 
Figure 1 illustrates the relations of the functions. After activating all necessary packages (function [fLoadAndInstall](https://github.com/EMRAgit/fPHASE/wiki/fLoadAndInstall)), the procedure starts with the download of all crop-specific phenological observations (function [DownloadPhenObs](https://github.com/EMRAgit/fPHASE/wiki/fDownloadPhenObs)). Then, the observations are coupled with daily temperatures (functions fPhaseStation and fLoadTemp). For each phase-specific observation, a year-specific temperature sum is calculated (fTeffSumm). By applying an optimization procedure, different variants of statistically filtered temperature sum distributions are derived (function fDoyCrit), which are used for the calculation of Krige cross-validation parameters (function fPhaseKrigeCV). Excecuting function fFilterAssessment leads to observations, which are optimal regarding both observation number and validation parameters. The final filtering variant goes into an interpolation algorithm (fPhaseInterpolation), which results in a year- and phase-specific raster data set.

<figure>
 <img src="https://github.com/EMRAgit/fPHASE/blob/master/input/fPHASE.png" out.width=50% />
 <div<figcaption>Figure 1: Relations between fPHASE functions for the derivation of year- and plant-specific phenological phases (P = Phases, F = Filter variants)</figcaption></div>
</figure>

