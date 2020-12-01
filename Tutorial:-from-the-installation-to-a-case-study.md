# Installation of the packages
  
EcoPast (GPL-2) is the R software package that includes the MInOSSE method. You need to install it in order to run MInOSSE functions

Instructions for installing EcoPast package with R versions >= 4.0.0

Warning! We are encountering some problems with the new R v. 4.0.3 and the latest version of sf, units, udunits2 and plotKML (v. 0.6-1) packages. As regards the sf, units and udunits2 packages, this issue can be solved by first installing "udunits2" and then sf package, as described by the lines below. As regards the latest version of plotKML, this is issue is restricted to some users only. Once installed EcoPast, users can load the plotKML package and if they get a message error, they can remove this package, remove.packages("plotKML"), restart R and then manually install the last but one plotKML version downlodable at: https://cran.r-project.org/src/contrib/Archive/plotKML/plotKML_0.6-0.tar.gz

    install.packages("udunits2")    
    library(udunits2)
    install.packages("sf")
    library(sf)
    install.packages("backports")
    install.packages("devtools")
    library(devtools)
    install_github("francesco-carotenuto/EcoPast",force=TRUE,dependencies = TRUE)
    
If you get the following message:
    These packages have more recent versions available.
    It is recommended to update all of them.
    Which would you like to update?

    1: All                              
    2: CRAN packages only               
    3: None                             
    4: backports (x -> y) [CRAN]
    5: ......
    Enter one or more numbers, or an empty line to skip updates:

### Please type 3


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
![](https://raw.githubusercontent.com/francesco-carotenuto/EcoPast/master/Wiki%20files/Images/preds.jpg)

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
![](https://raw.githubusercontent.com/francesco-carotenuto/EcoPast/master/Wiki%20files/Images/target.jpg)