[Home](Home) ; [Data Formats](Data-Formats) ; [StandViz.py](StandViz.py) ; [Design Notes](https://github.com/Rayonier/rSVS/wiki/rSVS-Design-Notes)

## rSVS Package Implementation Details

This rSVS package includes the following functions:
* SVS() - main function for performing visualizations
* SVS_Environment() - check package environment and returns path to components
* SVS_Example() - show regional example visualizations
* SVS_ExampleData() - generate stand data for visualizations
* SVS_Species() - list known species
* svsfiles_clean() - clean out svsfiles folder containing temporary files for visualizations
* svsfiles_list() - display files currently in the svsfiles folder
* FIA2NRCS() - convert species codes from FIA # to NRCS code
* NRCS2FIA() - convert species codes from NRCS code to FIA #

The package supports either species identified by FIA number or NRCS Plants Database species code. The default behavior can be configured by setting either hidden variable `.UseFIA <- TRUE` or `.UseNRCS <- TRUE`. NOTE: Depending on the source data, setting the incorrect treeform file will cause trees to be displayed as an Unknown tree species (e.g. red)

## Included Example files

The following example input files are provided:
|Example file|Description|
|------------|-----------|
| BottomlandHardwood.svs | SVS format file of mixed bottomland hardwood from southeast |
| Douglas-fir.svs        | SVS format file of Douglas-fir from Pacfic Northwest |
| LodgepolePine.svs      | SVS format file of Lodgepole pine from Rocky Mountains |
| MixedConifer.svs       | SVS format file of Mixed conifer stand from California |
| MontaneOak-Hickory.svs | SVS format file of Oak/Hickory forest |
| SilverFir-Hemlock.svs  | SVS format file of Pacific silver fir/hemlock stand from Pacfic Northest |
| Redwood.svs            | SVS format file of Redwood stand from Calinornia |
| SouthernPine.svs       | SVS format file of Southern pine stand from southeast |
| SouthernPine.csv       | Same as above, but in SVScsv format |
| SouthernPine2.csv      | Abreviated version of SouthernPine without 4 crown dimensions, but including X,Y coordinates |
| SouthernPine3.csv      | Abreviated version of SouthernPine without X, Y coordinates |
| Spruce-Fir.csv         | SVS format file of Spruce/Fir from Rocky Mountains |

NOTE: This package includes a number of executable programs that will be run as part of the package, limiting where the package can be hosted (e.g NOT on CRAN).

The package understands a number of data formats and can create visualizations for single or multiple stands and years based on what information is contained in the specific data format. Files for visualizations are created in the svsfiles folder in the current working directory for R. These temporary files (*.asc, *.bmp, *.csv, *.png, *.SVS, *.opt) are intermediate files used for creating the visualizations. This folder can be cleaned out using the svsfiles_clean() function.  The current files in the folder can be displayed using svsfiles_list().

NOTE: SVS is a Windows only program, limiting this package to only work on Windows computers.

## Future Plans
* If the reticulate package is NOT installed locally, the R package will continue to use .csv files to communicate between the R and Python components of the system
* If the reticulate package installed on local computer R functions will use that for work by running class interface of StandViz.py program
