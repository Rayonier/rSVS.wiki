This rSVS package includes the following functions:
* SVS() - main function for performing visualizations
* SVS_Environment() - check package environment and returns path to components
* SVS_Example() - show regional example visualizations
* SVS_ExampleData() - generate stand data for visualizations
* SVS_Species() - list known species
* svsfiles_clean() - clean out svsfiles folder containing temporary files for visualizations
* FIA2NRCS() - convert species codes from FIA # to NRCS code
* NRCS2FIA() - convert species codes from NRCS code to FIA #

The package supports either species identified by FIA number or NRCS Plants Database species code. The default behavior can be configured by setting either hidden variable `.UseFIA <- TRUE` or `.UseNRCS <- TRUE`. NOTE: Depending on the source data, setting the incorrect treeform file will cause trees to be displayed as an Unknown tree species (e.g. red)

The SVS() function supports multiple data format types, including:
* FMD data frame - a data frame with at least TreeKey, Species, MeasDate, Status, DBH, Height, CrownRatio, and TPA
* LMS Object - a list with stand, measurement, and treelist slots
* StandObject - a list with header, treelist, and management slots
* SVScsv - a data frame or .csv file containing: Species, PlantID, PlntClass, CrwnClass, TreeStat, DBH, Height, LAng, FAng, EndDia, CRad1, CRat1, CRad2, CRat2, CRad3, CRat3, CRad4, CRat4, TPA, MarkCode, X, Y, Z
* StandViz - a data frame or .csv file containing: Stand, Year/Age, Species, TreeNo, Live/Dead, Status, Condition, DBH, Height, CrownRatio, CrownRadius, TPA
* StandVizExtended - a data frame or .csv file containing: Stand, Year/Age, Species, TreeNo, Live/Dead, Status, Condition, DBH, Height, CrownRatio, CrownRadius, TPA, BrokenHt, Offset, Bearing, Lean, RootWad, X, Y
* TBL2SVS data frame - a data frame or .csv file containing: Species, DBH, Height, CrownRatio, CrownRadius, Status, PlantClass, CrownClass, TPA

### FMD data frame details:

A FMD data frame contains PlotName in column 3, TreeNo, Species, MeasDate, MeasAge in columns 9-12, and Status, Condition, Damage, Screen, DBH, Height, CrownRatio in columns 14-21.
```R
head(fbt,n=3)
  DataSource ProjectKey      PlotKey EstabDate BirthYear PlantingDate StockType StandOrigin
1     BLACKR         NA BLACKR000007      1953        NA           NA        NA          NA
2     BLACKR         NA BLACKR000007      1953        NA           NA        NA          NA
3     BLACKR         NA BLACKR000007      1953        NA           NA        NA          NA
                TreeKey Species MeasDate MeasAge MeasBHAge Status Condition Damage Screen  DBH
1 BLACKR000007010000001     202     1953      36        31   Live        NA     NA     NA 8.19
2 BLACKR000007010000001     202     1954      37        32   Live        NA     NA     NA 8.39
3 BLACKR000007010000001     202     1955      38        33   Live        NA     NA     NA 8.50
  Height CrownRatio TPA CrownBaseHt  Region State County  FIPS  TreeComment MeasComment     PlotList
1     NA         NA   1          NA Pacific    OR   Polk 41053 Orig. Spp=DF          NA BLACKR000007
2     NA         NA   1          NA Pacific    OR   Polk 41053 Orig. Spp=DF          NA BLACKR000007
3     NA         NA   1          NA Pacific    OR   Polk 41053 Orig. Spp=DF          NA BLACKR000007
```

LMS object details:

A LMS object is a list with $stand, $measurement, and $treelist slots. The $stand slot must contain $STANDNAME, the $measurement must contain $MEASDATA where year can be extracted from the first 4 character positions. The $treelist slot must contain tree, species, tpa, dbh, height, and cr columns in that order.
```R
```

### StandObject details:

A StandObject is a list that contains at a minimum $header and $treelist slots. The $header slot must contain $standid and $ysp (years since planting) fields. The $treelist slopt must contain treeid, species, tpa, dbh, height, and cr columns in that order.
```R
> names(s)
[1] "header"        "treelist"      "thins"         "past.thinning" "ferts"         "release"      
[7] "browse"       
> names(s$header)
 [1] "standid"      "ysp"          "bhage"        "dfsi"         "whsi"         "site.species"
 [7] "dfht"         "whht"         "gdval"        "ghval"        "dfret"       
> head(s$treelist)
  treeid species tpa  dbh height        cr radgro
1      1     202  10 0.00   2.33 0.9987484     NA
2      2     202  10 0.00   3.83 0.9984546     NA
3      3     202  10 0.00   2.83 0.9986407     NA
4      4     202  10 0.57   6.83 0.9987004     NA
5      5     202  10 0.32   5.33 0.9986844     NA
6      6     202  10 0.42   5.83 0.9987132     NA
```

### StandViz data frame details:

A data frame or .csv file containing: Stand, Year/Age, Species, TreeNo, Live/Dead, Status, Condition, DBH, Height, CrownRatio, CrownRadius, TPA
```R
> head(t)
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

### StandVizExtended details:

A data frame or .csv file containing: Stand, Year/Age, Species, TreeNo, Live/Dead, Status, Condition, DBH, Height, CrownRatio, CrownRadius, TPA, BrokenHt, Offset, Bearing, Lean, RootWad, X, Y.

This format can be used for visualizing mapped stand data and supports a variety of enhancedments that allow for improved visualizations of forest health conditions, including broken trees (BrokenHt, Offset, Bearing), dead top trees(Condition, BrokenHt), blown down trees (RootWad). If TPA > 1 then coordinates are generated for the stand. To provide a mapped stand all TPA values must be 1.0 and X,Y locations filled in.

### TBL2SVS details:

A data frame or .csv file containing: Species, DBH, Height, CrownRatio, CrownRadius, Status, PlantClass, CrownClass, TPA [, X, Y, MarkCode, FAng, SDia]

Status Codes:

0 or 10	Plant is cut, has branches, on ground
1 or 11	plant is standing
2 or 12	stump
3 or 13	plant is cut, has no branches, on ground

## Example files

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

The package understands a number of data formats and can create visualizations for single or multiple stands and years based on what information is contained in the specific data format. Files for visualizations are created in the svsfiles folder in the current working directory for R. These temporary files (*.asc, *.bmp, *.csv, *.png, *.SVS, *.opt) are intermediate files used for creating the visualizations. This folder can be cleaned out using the svsfiles_clean() function.

NOTE: SVS is a Windows only program, therefor limiting this package to only work on Windows computers.

## Future Plans
* If the reticulate package is NOT installed locally, the R package will continue to use .csv files to communicate between the R and Python components of the system
* If the reticulate package installed on local computer R functions will use that for work by running class interface of StandViz.py program
