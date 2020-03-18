A number of example files are provided or you can use an internal treelist generator in the SVS_ExampleData() function to create StandViz or TBL2SVS data frames.

### SVS_ExampleData() Example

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

### The following example files are also included

* BottomlandHardwood

* Douglas-fir

```R
SVS_Example( 'Douglas-fir' )
```
[[images/SVS-Douglas-fir-small.png]]

* LodgepolePine

* MixedConifer

* MontaneOak-Hickory

* SilverFir-Hemlock

* Redwood

* SouthernPine

* Spruce-Fir