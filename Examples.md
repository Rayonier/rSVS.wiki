[Home](Home) ; [SVS Files](SVS-Files) ; [Create Data][Create-Data)

A number of example files are provided to demonstrate the visualization capabilities of the Stand Visualization Systemd and the rSVS package.

## SVS_Example() files:

See the [SVS Files](SVS-Files) page to see examples and how to display them.

Also included are a number of files containing treelist data in several formats to allow users to load, examine, and modify data and create visualizations.  In addition the package includes a treelist generator in the **SVS_ExampleData()** function.

## SVS_ExampleData() Examples:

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

