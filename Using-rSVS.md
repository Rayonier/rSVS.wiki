[Home](Home) ; [Change log](https://github.com/Rayonier/rSVS/wiki/rSVS-Change-Log) ; [Install](Installing) ; [Examples](Examples) ; Using rSVS ; [Details](Implementation)   
Using rSVS: [Reading Data](https://github.com/Rayonier/rSVS/wiki/Using-rSVS/#reading-data) ; [Translating Species](https://github.com/Rayonier/rSVS/wiki/Using-rSVS/#translating-species) ; [Capture Images](https://github.com/Rayonier/rSVS/wiki/Using-rSVS/#capture-images) ; [Mark and Treat](https://github.com/Rayonier/rSVS/wiki/Using-rSVS/#mark-and-treat)

## Using rSVS
This page includes some details on using the rSVS to create visualizations from several example files provided in the package.

### Reading Data

#### Loading example data provided in package (demo/loadcsv.R)

The following can be run individually by following the examples below or using the `demo(loadcsv,package="rSVS")` function.

##### SouthernPine.csv
```
sp <- system.file( "extdata", "SouthernPine.csv", package="rSVS" )  # get filename
```
##### SouthernPine2.csv
```
sp2 <- system.file( "extdata", "SouthernPine2.csv", package="rSVS" )   # get filename
```

##### SouthernPine3.csv
```
sp3 <- system.file( "extdata", "SouthernPine3.csv", package="rSVS" )   # get filename
```

#### Loading other inventory information (demo/loadother.R)

##### Postex_016.csv

### Translating Species (demo/translatespecies.R)

Species codes in loaded datasets can easily be translated between FIA # and NRCS names using the Translate_FIA2NRCS() and Translate_NRCS2FIA() functions.  NOTE: The Translate_FIA2NRCS() and Translate_NRCS2FIA() functions currently only support conversion of StandViz data objects.  The examples shown below are contained in the demo/translatespecies.R file which can be opened in R or run using `demo(translatespecies, package="rSVS")`.

The following example shows loading a dataset and then converting the NRCS species codes in the StandViz data frame the orginal NRCS species codes to FIA numbers:

```R
> Trees <- read.csv(system.file("extdata", "SouthernPine2.csv", package="rSVS"))  # read file provided with package
> head(Trees)    # display first 6 rows of Trees data frame
         Stand Year.Age Species TreeNo Live.Dead TreeStat CrwnClass DBH Height Cradius Cratio TPA
1 SouthernPine     2000    PITA    100         0        1         1  12     60     7.5   0.45   1
2 SouthernPine     2000    PITA    101         0        1         1  12     60     7.5   0.45   1
3 SouthernPine     2000    PITA    102         0        1         1  12     60     7.5   0.45   1
4 SouthernPine     2000    PITA    103         0        1         1  12     60     7.5   0.45   1
5 SouthernPine     2000    PITA    104         0        1         1  12     60     7.5   0.45   1
6 SouthernPine     2000    PITA    105         0        1         1  12     60     7.5   0.45   1
       X      Y
1 190.67  42.36
2 206.60  18.56
3  22.53   0.22
4 137.71  24.78
5  28.52 170.53
6 162.97  70.49
> TreesFIA <- Translate_NRCS2FIA( Trees )    # convert using NRCS2FIA and save as TreesFIA
> head(TreesFIA)
         Stand Year.Age Species TreeNo Live.Dead TreeStat CrwnClass DBH Height Cradius Cratio TPA
1 SouthernPine     2000     131    100         0        1         1  12     60     7.5   0.45   1
2 SouthernPine     2000     131    101         0        1         1  12     60     7.5   0.45   1
3 SouthernPine     2000     131    102         0        1         1  12     60     7.5   0.45   1
4 SouthernPine     2000     131    103         0        1         1  12     60     7.5   0.45   1
5 SouthernPine     2000     131    104         0        1         1  12     60     7.5   0.45   1
6 SouthernPine     2000     131    105         0        1         1  12     60     7.5   0.45   1
       X      Y
1 190.67  42.36
2 206.60  18.56
3  22.53   0.22
4 137.71  24.78
5  28.52 170.53
6 162.97  70.49
```

The TreesFIA data frame can be converted back to NRCS names using the FIA2NRCS() function:

```R
> TreesNRCS <- Translate_FIA2NRCS(TreesFIA)
> head(TreesNRCS)
         Stand Year.Age Species TreeNo Live.Dead TreeStat CrwnClass DBH Height Cradius Cratio TPA
1 SouthernPine     2000    PITA    100         0        1         1  12     60     7.5   0.45   1
2 SouthernPine     2000    PITA    101         0        1         1  12     60     7.5   0.45   1
3 SouthernPine     2000    PITA    102         0        1         1  12     60     7.5   0.45   1
4 SouthernPine     2000    PITA    103         0        1         1  12     60     7.5   0.45   1
5 SouthernPine     2000    PITA    104         0        1         1  12     60     7.5   0.45   1
6 SouthernPine     2000    PITA    105         0        1         1  12     60     7.5   0.45   1
       X      Y
1 190.67  42.36
2 206.60  18.56
3  22.53   0.22
4 137.71  24.78
5  28.52 170.53
6 162.97  70.49
```

### Capture Images

SVS visualizations can be capture for including in presentations a number of ways:
* Ctrl-PrtScr/PrtSc - capture whole screen to clipboard
* Alt-Ctrl-PrtScr - capture window to clipboard
* Image Capture Software (Windows Snipping Tool, Greenshot, Snagit, etc.)
* SVS - Edit/Copy screen image to clipboard Ctrl-C - captures current visualization size
* SVS - File/Save image as... - to clipboard or file, can specify size and file type

The advantage of using the SVS - File/Save image as.. approach is you can capture images at a consistent size between uses of the sofware and across computers.  This allows for combining images into animations.

The rSVS package will also be enhanced to support additional output formats (bitmap|csv|svs(default)|web) instead of just running the SVS program.  Previous visualization tools had the capability to run SVS to capture bitmap copies of the images.  One of the uses of that process was to create web page output that would automatically generate the pictures at two resolutions (web friendly and high resolution) and assemble all the data in a single web page showing health and growth impacts.  This allowed for rapid review of visualizations with live update to distant partners during collaboration.  These capabilities will be turned back on as this package is enhanced.

### Mark and Treat

The Mark and Treat capabilities of SVS allow you to simulate different thinning alternatives for visualizations.  They are currently "one way", which means you can apply treatments but they only are stored in the created .svs file.  A future enhancement of the rSVS package will extract the mark codes from .svs files and bring that data back into R so that treatments can be evaluated and incorporated into growth model estimates.

Examples of the Mark and Treat interface are show below.

[[images/SVS-Douglas-fir.png]]

[[images/SVS-Douglas-fir-Mark-Treat.png]]

[[images/SVS-Douglas-fir-Thinned.png]]
