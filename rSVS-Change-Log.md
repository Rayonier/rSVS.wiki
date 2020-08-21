[Home](Home) ; ... ; Change Log

## rSVS Change Log

* Pending Release 1.0.5 
  * plc/organon stand objects broken when running from outside of development environment
  * some computers may have stub for Python in Microsoft Store when trying to detect currently installed python
  * 2020-08-21: Rename functions to lower case: svs(), svsdata(), svsfiles(), fix path to winsvs.exe in StandViz.py(Viz_StandObject)

* Release 1.0.4 - 2020-06-29
  * 2020-06-29 - Update rSVS_Species.xlsx to include Eucalyptus Spp (510, EUCAL), Eucalyptus grandis (513, EUGR12), and Eucalyptus urophylla x grandis (515, EUUURGR), fix svsdata()
  * 2020-06-26 - Fix FMDObject handling, Re-organize demos to allow running with demo() function
  * 2020-06-19 - Re-organize to alphabetical with internal functions last, rename SVS_ExampleData() to svsdata()
  * 2020-06-18 - Expand demo/rSVS-example1.r and demo/rSVS-example2.r
* Release 1.0.1 - 2020-06-18
  * 2020-06-18 - Fix visualization of SVS_ExampleData() created treelist.csv
  * 2020-06-16 - Update README.md, update StandViz.py to correctly support additional file formats
  * 2020-06-12 - Add support for cut.trees in StandObject data type, and add comments to explain portions of code
  * 2020-06-03:
    * rSVS.R:
      * fix LMSObject2CSV() to include year, 
      * fix SVS() documentation, add pass through of coordinate generation options to StandViz.py script, 
      * streamline data format processing
    * StandViz.py:
      * Update version to 1.0.5
      - Rework command line options to streamline interface
      - Implement output type selection (instead of only svs).  For support of future development and testing
      - Implement coordinate generation options
      - Improve data format detection and handling
      - Fix Postex processing to no be hard coded to one example.  Now generalized to any input filename.
      - Remove dead code
      - Fix FMDObject support on crown ratio and with processing
      - Add LMSObject processing
      - Fix log message on filename in Audit_rSVS_Species_File()
      - Fix log message on filename in Compare_TreeForm_To_rSVS_Species()
      - Update Determine_CSV_Format() to recognize LMSObject
      - Update Create_FIA_TreeForm_File() to include docstring and remove dead code
      - Reorganize ForestData, StandData, PlotData, TreeData, MeasurementData classes and comments
      * Finish converting script to Python 3.x
  * 2020-05-29:
    * DESCRIPTION - Increment version to 1.0.1
    * rSVS.R:
      - Clean up typos in documentation
      - Add debug=FALSE option to SVS() function
      - Update SVS() to pass verbose and debug options to python/StandViz.py
      - Change tr2$PlantClass and tr2$CrownClass to 0 from 1 in TBL2SVS datatype in SVS_ExampleData()
    * StandViz.py:
      - minor format changes to code for readbility
      - Remove dead TIR file format and processing code
  * 2020-04-02 - Fix documentation typos, fix error in SilverFir demo stand
* Release 1.0 - 2020-03-19
  * 2020-03-19 - Minor updates toward public release of package
  * 2020-03-11 - Add example data, finish FIA2NRCS() and NRCS2FIA() species code translation functions
  * 2020-02-28 - Update to support ryn.pacific.tlm/organon stand objects and FMD data formats
  * 2020-02-26 - Move examples from inst/bin to inst/extdata, Add rSVS_Species.xlsx to repository
  * 2020-02-24 - Add python38.zip (zipped distribution of python38) to repository, Update BinaryFiles to support addition of python38.zip to package, Update rSVS_Species.xlsx after complete species audit, Add zzz.R to define .onLoad() to support package load time functionality
  * 2020-02-19 - Move example data to conform to best practices
  * 2020-02-17 - Generate FIA.TRF from NRCS.TRF
  * 2020-02-14 - Add SVS_Demo() function and regional demo files to display examples of different stand types
  * 2020-02-12 - Refine species codes, fix path to SouthernPine.svs demo file, Update README.md
  * 2020-02-10 - Add SVS executable files to repository
  * 2020-02-07 - Update issue templates in GitHub, create README.md
  * 2020-02-06 - Initial commit of rSVS package