# Installation of the packages
  
WARNING! EcoPast (GPL-2) is the package that include the MInOSSE method and it relies on some functions provided by other packages. Some of these packages cannot be directly installed along with EcoPast because they are distributed under different license types. Please notice, before installing EcoPast, make sure you have installed the following packages:
SDMTools (last version) available at https://cran.r-project.org/src/contrib/Archive/SDMTools/.
chronosphere and rangeBuilder, available on CRAN, can be installed by means of the common installation procedure in R.
With R versions older than 4.0

    install.packages("devtools")
if you get the following error:

    Error: package or namespace load failed for ‘devtools’:
    .onLoad failed in loadNamespace() for 'pkgload', details:
    call: loadNamespace(i, c(lib.loc, .libPaths()), versionCheck = vI[[i]])
    error: there is no package called ‘backports’

You need to install manually packages "pkgload" and "backports" before installing "devtools"

Then you can install "chronosphere" and "rangeBuilder packages
    
    install.packages(c("chronosphere","rangeBuilder"))

Installing the package EcoPast from github. EcoPast is the package containing the main functions of MInOSSE method

    library(devtools)
    install_github("francesco-carotenuto/EcoPast")
    
If you get the following message:
    These packages have more recent versions available.
    It is recommended to update all of them.
    Which would you like to update?

    1: All                              
    2: CRAN packages only               
    3: None                             
    4: backports (1.1.7 -> 1.1.8) [CRAN]

    Enter one or more numbers, or an empty line to skip updates:

Please type 3


Then load EcoPast

    library(EcoPast)
    
Loading the fossil record of the large mammals that lived in Eurasia approximately during the Last Glaciation

    data(lgm)

Loading the raster map of Eurasia contours during the Last Glaciation that will be used as spatial domain for all the reconstructions

    library(raster)
    raster(system.file("exdata/prediction_ground.gri", package="EcoPast"))->prediction_ground

# Geographic range reconstruction of _Mummuthus primigeniuis_ in Eurasia during the Last Galciation
## First step: running minosse.data function of the package EcoPast to create the ecological predictors and select apart the target species occurrences

    mam_minosse_dat<-minosse.data(
    obj=lgm, 
    species_name="Mammuthus_primigenius", 
    domain=NULL,
    coc.by="cell",
    min.occs=3, 
    abiotic.covs=NULL, 
    combine.covs=TRUE, 
    reduce_covs_by=NULL,
    covs_th=0.95,
    c.size="mean",
    bkg.predictors="presence",
    min.bkg=100,
    sampling.by.distance=TRUE,
    prediction.ground=prediction_ground,
    crop.by.mcp=FALSE,
    projection=NULL,
    lon_0=NULL,
    lat_0=NULL,
    n.clusters="automatic",
    seed=625)
    plot(mam_minosse_dat[[2]])

### A plot of the predictor species
![](https://raw.githubusercontent.com/francesco-carotenuto/EcoPast/master/Wiki%20images/predi.jpg)

## Second step: running minosse.target function with the output of minosse.data in order to reconstruct the target species geographic range.

    mam_minosse_res<-minosse.target(
    resp=mam_minosse_dat[[1]],
    predictors=mam_minosse_dat[[2]],
    bkg="presence",
    min.bkg = 100,
    n.sims=10,
    sampling.by.distance=TRUE,
    n.folds=1,
    n.sims.clusters="automatic",
    seed=625)

Extracting the indices that tell about the model's performance

    mam_minosse_res$validation 

Generating the polygon of the reconstructed target species' geographic range (which is a raster object in the output of minosse.target)

    minosse.poly(mam_minosse_res)

Plotting the results

    library(ggplot2)
    minosse.plot(mam_minosse_res)

### A very nice plot of the target species distribution (according to the authors...)
![](https://raw.githubusercontent.com/francesco-carotenuto/EcoPast/master/Wiki%20images/target.jpg)