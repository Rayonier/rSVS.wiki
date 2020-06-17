Welcome to the rSVS package wiki!

The rSVS package will create stand level visualizations using the Stand Visualization System (SVS, Robert J. McGaughey, USDA Forest Service, PNW Research Station) Windows software.  This package includes the executable files necessary to run SVS out of the package along with a distribution of Python which is used for much of the data processing and visualization file setup.  rSVS supports FIA # and NRCS species codes.

For questions and more information about the rSVS package contact Jim McCarter (jim.mccarter@rayonier.com).

Visualization is done with the **SVS()** function by passing appropriately formatted data or file names to the function.

SVS( Data, ... )

[[images/SVS-Douglas-fir-small.png]]

The **SVS()** function can create stand visualizations from a data frame that includes the minimum of Species, DBH, and TPA. The following assumptions are made on missing data to create visualizations:

* If Height is missing it is imputed using Ht = DBH * DHFactor (default 6)
* If CrownRatio is missing it is imputed using CrownRatio = CRFactor (default 0.45) * Height
* If CrownWidth is missing it is imputed using CrownWidth = 
* Default Species codes are FIA #, but an internal variable can be used to set default species codes to NRCS.

See the other Wiki pages for examples, workflows for creating visualizations, and how to use different imputation values.
