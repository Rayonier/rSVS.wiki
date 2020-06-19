[Home](Home) ; [Data Formats](Data-Formats) ; [StandViz.py](StandViz.py) ; [Design Notes](https://github.com/Rayonier/rSVS/wiki/rSVS-Design-Notes)

## rSVS Package Implementation Details

This rSVS package includes the following functions:
* svs() - main function for performing visualizations
* svsdata() - generate treelist data for visualizations
* svsfiles() - list files and clean out the svsfiles temporary folder used for visualizations 
* SVS_Environment() - check package environment and returns path to components
* SVS_Example() - show regional example visualizations
* SVS_Species() - list known species
* Translate_FIA2NRCS() - convert species codes from FIA # to NRCS code
* Translare_NRCS2FIA() - convert species codes from NRCS code to FIA #

The package supports either species identified by FIA number or NRCS Plants Database species code. The default behavior can be configured by setting either hidden variable `.UseFIA <- TRUE` or `.UseNRCS <- TRUE`. NOTE: Depending on the source data, setting the incorrect treeform file will cause trees to be displayed as an Unknown tree species (e.g. red)

## Included Example files

The following example input files are provided and are displayed with the SVS_Example() function:
|Example file|Description|
|------------|-----------|
| BottomlandHardwood.svs | mixed bottomland hardwood from southeast |
| Douglas-fir.svs        | Douglas-fir from Pacific Northwest |
| LodgepolePine.svs      | Lodgepole pine from Rocky Mountains |
| MixedConifer.svs       | Mixed conifer stand from California |
| MontaneOak-Hickory.svs | Oak/Hickory forest |
| SilverFir-Hemlock.svs  | Pacific silver fir/hemlock stand from Pacific Northwest |
| Redwood.svs            | Redwood stand from California |
| SouthernPine.svs       | Southern pine stand from southeast |
| Spruce-Fir.csv         | Spruce/Fir from Rocky Mountains |

|Example file|Description|
|------------|-----------|
| SouthernPine.csv       | Same tree data as SouthernPine.svs, but in SVScsv format |
| SouthernPine2.csv      | Abreviated version of SouthernPine without 4 crown dimensions, but including X,Y coordinates |
| SouthernPine3.csv      | Abreviated version of SouthernPine without X, Y coordinates |

NOTE: This package includes a number of executable programs that will be run as part of the package, limiting where the package can be hosted (e.g NOT on CRAN).

The package understands a number of data formats and can create visualizations for single or multiple stands and years based on what information is contained in the specific data format. Files for visualizations are created in the 'svsfiles' folder in the current working directory for R. These temporary files (*.asc, *.bmp, *.csv, *.png, *.SVS, *.opt) are intermediate files used for creating the visualizations. The current files in the folder can be displayed using svsfiles() and the folder can be cleaned out using svsfiles(clean=TRUE).

NOTE: SVS is a Windows only program, limiting this package to only work on Windows computers.

## Future Plans
* If the reticulate package is NOT installed locally, the R package will continue to use .csv files to communicate between the R and Python components of the system
* If the reticulate package installed on local computer R functions will use that for work by running class interface of StandViz.py program
