By using this script the users can perform MInOSSE with the case studies reported in the main manuscript
  

WARNING! EcoPast (GPL-2) relies on some functions provided by other packages. Some of these packages cannot be directly installed along with EcoPast because they are distributed under different license types. Please notice, before installing EcoPast, make sure you have installed the following packages:
SDMTools (last version) available at https://cran.r-project.org/src/contrib/Archive/SDMTools/.
chronosphere and rangeBuilder, available on CRAN, can be installed by means of the common installation procedure in R.

Installing the necessary packages

    install.packages("devtools")

Warning!: If you are using R 4.0 or later versions you need to install devtools manually from....

    library(devtools)
    install.packages(c("chronosphere","rangeBuilder"))

Installing the package EcoPast from github. EcoPast is the package containing the main functions of MInOSSE method

    install_github("francesco-carotenuto/EcoPast")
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
    spplot(mam_minosse_dat[[2]])

### Explaining the arguments
The first argument "obj" allows you to fed minosse.data wuth the fossil dataset that must be prepared as explained in the following link: https://github.com/francesco-carotenuto/EcoPast/wiki/Totorial:-preparing-the-dataset.
The "species_name" allows you to specify the name of the target species and the algorithm will automatically set apart its record. "coc.by" allows you to specify if you want to perform the co-occurrence analysis by using any single locality as unit or if you want to consider a cell containing multiple localities as unit of the analysis. With "min.occs" occs you can set the minimum number of occurrences in order to consider a species in the list of valid predictors. In the case you have any environmental variables you want to use to reconstruct target species distribution, you can provide it in the format of a raster or raster stack with the argument "abiotic.covs". If you set "TRUE" combine.covs, then mionosse.data will gather both biotic and abiotic predictors before performing any procedure of predictors dimensionality. This dimensionality reduction can be specified by the argument "reduce_covs_by" by choosing either "pca", or "vari"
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