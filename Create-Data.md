[Home](Home) ; [Examples](Examples)

## Creating Data with SVS_ExampleData()

List known data format types by using `datatype=NULL`.

```R
> SVS_ExampleData( datatype=NULL )     # force function to return known data types
[1] "Known data types are: StandViz (default) and TBL2SVS."
```
Create a StandViz data frame with 2 species:

```R
SV <- SVS_ExampleData( species=c(202,263), tpa=c(300,275), dbh=c(7.8,4.7) )
SVS( SV )
```
[[images/SVS_ExampleData-Demo-small.png]]

