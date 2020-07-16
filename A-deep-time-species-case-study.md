In this example we will show how to use perform MInOSSE with a deep time species and how using a very useful function to generate a prediction ground of the past.
We are going to model the spatial distribution of the extinct mammal species  during a 2 million years time window from 9 to 10 million years ago. 

    install.packages("RCurl")
    library(RCurl)
    URL <- "https://raw.githubusercontent.com/francesco-carotenuto/EcoPast/master/Wiki%20files/Data/deino.txt"
    x <- getURL(URL)
    deino<-read.table(textConnection(x),header=TRUE)
    c(-18,180,6,90)->ext1
    library(EcoPast)
    map10<-mapofpast(Ma=10,domain="land",ext=ext1,projection = "laea")
    dev.off()

 
![](https://raw.githubusercontent.com/francesco-carotenuto/EcoPast/master/Wiki%20files/Images/extent.jpg)






![](https://raw.githubusercontent.com/francesco-carotenuto/EcoPast/master/Wiki%20files/Images/maps.jpg)