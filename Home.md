# Welcome to the fPHASE wiki!
The PHASE model enables the automatic derivation of Germany-wide raster data representing beginning phenological development stages of natural and cultivated plants (phases). The wiki provides information about the R functions' inputs, outputs and parameters. Figure 1 illustrates the relations for the derivation of Germany-wide and gridded phenological phases. The functions are implemented within the programming environment of [**R**](https://www.r-project.org!). 
The procedure starts with the download of all crop-specific phenological observations (DownloadPhenObs). Then, the observations are coupled with daily temperatures (fPhaseStation, fLoadTemp). For each phase-specific observation, a temperature sum is calculated (fTeffSumm). By applying a optimization procedure, different variants of statistically filtered temperature sums are derived, which are used for the calculation of Krige cross-validation parameters (fPhaseKrigeCV). Applying the fFilterAssessment function leads to observations, which are optimal regarding both observation number and validation paranmeters. The final filtering variant goes into an interpolation algorithm (fPhaseInterpolation), which results a year- and phase-specific spatial data set.


<figure>
 <img src="https://github.com/EMRAgit/fPHASE/blob/master/_input/fPhase.png" out.width=50% />
 <div<figcaption>Figure 1: Relations between fPHASE functions</figcaption></div>
</figure>

