# Welcome to the fPHASE wiki!
The PHASE model enables the automatic derivation of Germany-wide raster data representing beginning phenological development stages of natural and cultivated plants (phases). The wiki provides information about the R functions' inputs, outputs and parameters. Figure 1 \ref{Fig1} illustrates the relations for the derivation of Germany-wide and gridded beginning phenological phases. The functions are implemented within the programming environment of [**R**](https://www.r-project.org!). 
The procedure starts with the download of all crop-specific phenological observations. Then, the observations are coupled with daily temperatures. For each phase-specific observation, a temperature sum is calculated. All temperature sums are statistically filtered. The remaining observations are used for the interpolating of year-specific phases. 

<div id="fig:lalune">
![A voyage to the moon\label{fig:lalune}](fPhase.png)

</div>

[The voyage to the moon](#fig:lalune).

* **fPHASE.R** - The wrapper file enables the import, parametrization and excecution of all sub-functions. There, global settings have to be made concerning working directories or sub-folders storing input and output data.
* **fLoadInstall.R** - The function defines the function *fLoadInstall()* for an automatic  download and installation of all required packages.
* **fImportPhenObs.R** - 
* **fPhaseStation.R** -
* **fLoadPhaseStation.R** -


<figure>
 <img src="https://github.com/EMRAgit/fPHASE/blob/master/_input/fPhase.png" out.width=50% />
 <div<figcaption>Figure 1: Relations between fPHASE functions \label{Fig1}</figcaption></div>
</figure>

