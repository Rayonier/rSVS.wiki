[Home](Home) ; [Implementation](https://github.com/Rayonier/rSVS/wiki/Implementation) ; Data Formats ; [R functions](R-functions) ; [StandViz.py](https://github.com/Rayonier/rSVS/wiki/StandViz.py)

## Data Formats Supported

The rSVS package and SVS() function supports multiple data format types, including:

* FMD data frame - a data frame with at least PlotKey, TreeKey, Species, MeasDate, Status, DBH, Height, CrownRatio, and TPA
* LMS Object - a list with stand, measurement, and treelist slots
* StandObject - a list with header, treelist, and management slots
* SVScsv - a data frame or .csv file containing: Species, PlantID, PlntClass, CrwnClass, TreeStat, DBH, Height, LAng, FAng, EndDia, CRad1, CRat1, CRad2, CRat2, CRad3, CRat3, CRad4, CRat4, TPA, MarkCode, X, Y, Z
* StandViz - a data frame or .csv file containing: Stand, Year/Age, Species, TreeNo, Live/Dead, Status, Condition, DBH, Height, CrownRatio, CrownRadius, TPA
* StandVizExtended - a data frame or .csv file containing: Stand, Year/Age, Species, TreeNo, Live/Dead, Status, Condition, DBH, Height, CrownRatio, CrownRadius, TPA, BrokenHt, Offset, Bearing, Lean, RootWad, X, Y
* TBL2SVS data frame - a data frame or .csv file containing: Species, DBH, Height, CrownRatio, CrownRadius, Status, PlantClass, CrownClass, TPA

### FMD data frame details:

A FMD data frame is designed to include plot re-measurement data.  It must include the following columns in the data frame: PlotName, TreeNo, Species, MeasDate, MeasAge, Status, Condition, Damage, and DBH, Height, CrownRatio, and TPA.  Visualizations are created for each combination of PlotKey and MeasDate.
```R
head(fbt,n=3)
       PlotKey               TreeKey Species MeasDate Status Condition Damage  DBH Height CrownRatio TPA
1 BLACKR000007 BLACKR000007010000001     202     1953   Live        NA     NA 8.19     NA         NA   1
2 BLACKR000007 BLACKR000007010000001     202     1954   Live        NA     NA 8.39     NA         NA   1
3 BLACKR000007 BLACKR000007010000001     202     1955   Live        NA     NA 8.50     NA         NA   1
```

### LMS object details:

A LMS object is a list with $stand, $measurement, and $treelist slots. The $stand slot must contain $STANDNAME, the $measurement must contain $MEASDATE where year can be extracted from the first 4 character positions. The $treelist slot must contain tree, species, tpa, dbh, height, and cr columns in that order.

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

