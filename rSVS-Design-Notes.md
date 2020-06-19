Design Ideas for rSVS

* R package that will run Python code to do file formatting
* should SVS be opened by python or R?
  * Opened by R for package demo files
  * Opened by Python if processing/formatting is required
* support the BMP conversion to web page? Future

### Interface

SVS( Data, output='svs', random=TRUE, randomness=NULL, clumpiness=NULL, clumpratio=NULL )

* Date: data frame with:
* Output: SVS|html|csv|BMP|PNG
* Coordinate Generation:
    * Clumped: TRUE | FALSE
    * Random: TRUE | FALSE
    * Row: TRUE | FALSE
    * Uniform: TRUE | FALSE
    * RandomnessFactor: 0=perfect rows, 0.4-0.8=plantation, >.8=clumps.
    * ClumpinessFactor: default 0.75
    * ClumpRatio: (0.01-0.15)*TPA

Data Format:

Stand, Year, Species, TreeNo, X, Y, DBH, Height, CrownRatio, CrownRadius, TPA, Live, Status, svsStatus, Condition, Bearing, BrokenHeight, BrokenOffset, DMR, LeanAngle, RootWad

## Future Ideas
* Use reticulate package if available.  This allows for passing of data via memory.  Otherwise pass via .csv file
  * If the reticulate package is NOT installed locally, the R package will continue to use .csv files to communicate between the R and Python components of the system
  * If the reticulate package installed on local computer R functions will use that for work by running class interface of StandViz.py program

## Issues
* SVS was crashing on some .svs files.  This was an issue with wrong path to pallet and treeform files.

