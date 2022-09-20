In this example we will show how to run MInOSSE with a deep time fossil species and how using the mapofpast function in order to generate a past world map to be used as geographic domain for predictions.
We are going to model the spatial distribution of the extinct mammal species _Deinotherium giganteum_ during a 2 million years time window, from 9 to 11 million years ago. 
First step, download the occurrences dataset

    install.packages("RCurl")
    library(RCurl)
    URL <- "https://raw.githubusercontent.com/francesco-carotenuto/EcoPast/master/Wiki%20files/Data/deino.txt"
    x <- getURL(URL)
    deino<-read.table(textConnection(x),header=TRUE)

Then, we have to create a ground where performing our predictions. By using the function mapofpast included in the package EcoPast we can load in our environment several maps of all the phanerozoic. For this case study we are  going to load the Earth's map of 10 million years ago. In the mapofpast function we have to specify the age of the map expressed in million years unit (10 in this case), if we want to perform prediction onto "land" or "sea", the geographic equal area projection of the map to be produced (see the finctions details to read more about preset projections and formats) and a geographic extent used to specify the continent or the sea portion where to perform all the predictions.
We can set the geographic extent by two different procedures: by setting a numeric vector including the wgs84 coordinates of the minimum and maximum longitude extension and the minimum and maximum latitude extension, or manually by interactively drawing on a map.

### Mode 1: Setting a geographic extent by a numeric vector.
Setting the geographic extent is very easy and can be useful when the study area is less than a continent. The numeric vector can be created as follows: 

    c(-18,180,6,90)->ext1

Then, we can set this numeric vector as the value of the argument "ext" in the mapofpast function.

    library(EcoPast)
    map10<-mapofpast(Ma=10,domain="land",ext=ext1,projection = "laea")
    dev.off()

At first, this function lets you to inspect the territory of the map intersected by the provided extent
 
![](https://raw.githubusercontent.com/francesco-carotenuto/EcoPast/master/Wiki%20files/Images/extent.jpg)

Then, it shows you the output made by a two-layers stack, with the first including prediction ground and the second including a paleo DEM as provided by Scotese, C. R., & Wright, N. (2018). PALEOMAP Paleodigital Elevation Models (PaleoDEMS) for the Phanerozoic.


![](https://raw.githubusercontent.com/francesco-carotenuto/EcoPast/master/Wiki%20files/Images/maps.jpg)


### Mode 2: Setting a geographic extent by interactively drawing a polygon.
### WARNING! We are currently having problems with the "locator" function of the package "graphics" and the latest version of RStudio, so, for now, we discourage using this method untill the locator's bug will be fixed. We apologize for this problem but it doesn't depend on us!

    map10<-mapofpast(Ma=10,domain="land",projection = "laea")

Draw a polygon's vertices enclosing your study area by clicking on the map with the left button of your mouse and then press "Esc" on the keyboard to complete the drawing procedure.
 
![](https://raw.githubusercontent.com/francesco-carotenuto/EcoPast/master/Wiki%20files/Images/ezgif.com-gif-maker.gif)


The output of the mapofpast function showing, on the left, the prediction ground and, on the right, the DEM of the Eurasia Continent.

![](https://raw.githubusercontent.com/francesco-carotenuto/EcoPast/master/Wiki%20files/Images/interactive_dem.jpg)


# Running MInOSSE
Creating the ecological predictors

    deino_minosse_dat<-minosse.data(
    obj=deino, 
    species_name="Deinotherium_giganteum", 
    domain=NULL,
    time.overlap=0.72,
    coc.by=NULL,
    min.occs=3, 
    abiotic.covs=NULL, 
    combine.covs=TRUE, 
    reduce_covs_by=NULL,
    covs_th=0.95,
    c.size="mean",
    bkg.predictors="presence",
    min.bkg=100,
    sampling.by.distance=TRUE,
    prediction.ground=map10$ground,
    crop.by.mcp=FALSE,
    projection=NULL,
    lon_0=NULL,
    lat_0=NULL,
    n.clusters="automatic",
    seed=625)

Plotting the predictors' maps    

    plot(deino_minosse_dat[[2]])

![](https://raw.githubusercontent.com/francesco-carotenuto/EcoPast/master/Wiki%20files/Images/deino_predictors.jpg)


Predicting the target species spatial distribution

    deino_minosse_res<-minosse.target(
    resp=deino_minosse_dat[[1]],
    predictors=deino_minosse_dat[[2]],
    bkg="presence",
    min.bkg = 100,
    n.sims=10,
    sampling.by.distance=TRUE,
    n.folds=1,
    n.sims.clusters="automatic",
    seed=625)
 
Plotting the target species' distribution map

    
    minosse.plot(deino_minosse_res)

![](https://raw.githubusercontent.com/francesco-carotenuto/EcoPast/master/Wiki%20files/Images/deino_target.jpg)