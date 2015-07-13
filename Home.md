# Welcome to the Calloc_generalscripts wiki!





      
### Some notes on Spatial Data in R
If you have not worked with spatial data in R before, there are a couple things to know before hand.
The packages the Ameriflux_SpatialDataExtraction requires at a minimum are:
[raster](http://cran.r-project.org/web/packages/raster/index.html),
[rgdal](http://cran.r-project.org/web/packages/rgdal/index.html),
[maptools](http://cran.r-project.org/web/packages/maptools/index.html),
[maps](http://cran.r-project.org/web/packages/maps/index.html),
and their dependencies

*NOTE: For rgdal to work, you must first install [gdal](http://www.gdal.org) on your machine.*

If you have been using QGIS or something similar, you have probably already installed goal.
If running on a mac, everything you need is bundled together in a user-friendly installer by [KyngChaos](http://www.kyngchaos.com/software:frameworks).

*Another note:* I've had some trouble that certain spatial packages dependencies (most notably rgeos) were having trouble finding X11 after updating R on my Mac.  The following solved this problem for me: 
$ sudo ln -s /opt/X11 /usr/X11
