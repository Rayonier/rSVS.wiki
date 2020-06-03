[Home](Home) ; [Implementation Details](https://github.com/Rayonier/rSVS/wiki/Implementation-Details) ; [R functions](R-functions) ; [Data Formats](Data-Formats)

## StandViz.py

The StandViz.py script provides and interface to creating stand level visualizations with the USDA Forest Service Stand Visualization System (McGaughey 19??).  The script provides both a command line interface and a programmatic (class based interface) for creating visualizations and managing SVS treeform files.

Typically the StandViz.py program is from from the R package, so users don't usually need to know about the interface and command line options.  The command line arguments are grouped into Output, Coordinate generation, Treeform, and General categories.

## Output formats

The following output formats are defined:

* bitmap - create visualization, capture to BMP and convert to PNG file format (not fully implemented)
* csv - output to Excel compatible .csv file format (not implemented)
* svs - Stand Visualization System (default)
* web - generate html (web page) with embedded PNG images for visualization (not fully implemented)

## Coordinate generation

Locations of trees in the visualizations can be provided by the user or generated automatically by the StandViz.py program.  If the input file format does not include tree coordinates StandViz.py will automatically generate coordinates using one of the following methods:

* clumped (-g clumped) - generate clumped coordinates.  Use Clump Factor (-cf) and Clump Ratio (-cr) control behavior 
* fixed (-g fixed) - generate coordinates at fixed spacing (in rows)
* random (-g random) - generate random coordinates (default)
* uniform (-g uniform) - generate coordinates on a uniform grid

## Treeform files

The rSVS package comes with two SVS treeform files (FIA and NRCS) with contain expanded plant class and crown class definitions for visualizing forest health issued.  To help manage and use the appropriate file the following command line options are provided:

* -CF - create FIA.trf from rSVS_Species.xlsx (only needed if the rSVS_Species.xlsx file has been modified)
* -F - Use the FIA.trf for visualizations
* -N - Use NRCS.trf for visualizations
* -ta - Audit rSVS_Species.csv file
* -tc FIA|NRCS - compare .trf file to rSVS_Species.xlsx file

## Running StandViz.py

Running StandViz.py from a MS-DOS command window with no arguments generates the following help screen

```
> python.exe StandViz.py
usage:  StandViz.py [-o bitmap|csv|svs|web] [-g clumped|fixed|random|uniform] [-cf #] [-cr #] [-rf #] file [file [...]]
        StandViz.py [-v] [-F|-N] [-w worksheet] excelfile [excelfile [...]]
        StandViz.py [-v] [-ta] [-tc FIA|NRCS] [-CF]

positional arguments:
  FILELIST    Files [File [...]]

Output arguments:
  -D          Debug output
  -n          Notify progress in DOS window
  -o format   Output format (bitmap|csv|svs(default)|web)
  -v          Verbose output

Coordinate generation arguments:
  -cf #       Clumpiness Factor (default 0.75)
  -cr #       Clump Ratio (n clumps = (0.01-0.5)*TPA)
  -g method   generate [clumped|fixe|random|uniform] coordinates
  -rf #       Randomness Factor (0=perf rows, 0.4-0.8=plantation, <.8=clumps)

Treeform arguments:
  -CF         Create FIA.TRF from NRCS.trf
  -F          Use FIA treeform file
  -N          Use NRCS treeform file (default FIA)
  -ta         Audit rSVS_Species.csv file
  -tc TRFile  Compare treeform file versus rSVS_Species.xlsx

General arguments:
  -ds factor  Diameter scaling: dbh*factor; 25:50 dbh>10*1.25, dbh>20*1.50
  -cd factor  Crown Dubbing from height: CR=Height*Factor
  -h          display help
  -hd factor  Height Dubbing from DBH: Height(ft)=DBH(in)*Factor
  -t          Test and debugging option
  -w name     worksheet name for Excel input
```





