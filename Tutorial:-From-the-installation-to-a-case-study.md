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

Explaining the arguments
The first argument of this function is "obj". This must be a data frame with 5 columns, the first of which named "spec" and indicating the name of the species in the record. The second and the third columns have to be named "x" and "y" indicating the longitude and latitude respectively and expressed in decimal degrees of WGS84 format (for instance, x=45.00 and y= 14.00). The fourth columns must indicate the age of the record in million years (i.e. 3 stands for 3 million years, whereas 0.3 stands for three thousands years). The last column, named "loc_id", must indicate a locality id (i.e. something like "b32"). Following there is an example of a proper data frame record:

                            spec      x     y    age loc_id
    1382 Coelodonta_antiquitatis 130.00 61.00 0.0140   a215
    1385 Coelodonta_antiquitatis 158.70 68.70 0.0142   a216
    1386 Coelodonta_antiquitatis  60.07 59.47 0.0142   a217
    1387          Alopex_lagopus  33.00 50.10 0.0144   a218
    1388           Bison_priscus  33.00 50.10 0.0144   a218
    1389             Canis_lupus  33.00 50.10 0.0144   a218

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