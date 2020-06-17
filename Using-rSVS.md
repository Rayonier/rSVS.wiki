[Home](Home) ; [Install](Installing) ; [Examples](Examples) ; Using rSVS: ( [Reading Data](Reading-Data), [Translating Species](Translating-Species), Capture Images, [Mark/Treat](Marking-and-Treatment) ); [Details](Implementation)

## Using rSVS

New landing page for examples and use case of package.

### Reading Data

#### Loading example data provided in package (demo/example1.r)


#### Loading inventory information (demo/example2.r)

### Translating Species

Species codes in loaded datasets can easily be translated between FIA # and NRCS names using the FIA2NRCS() and NRCS2FIA() functions.  NOTE: The FIA2NRCS() and NRCS2FIA() functions currently only support conversion of StandViz data objects.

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
> TreesFIA <- NRCS2FIA( Trees )    # convert using NRCS2FIA and save as TreesFIA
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
> TreesNRCS <- FIA2NRCS(TreesFIA)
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

### Mark/Treat