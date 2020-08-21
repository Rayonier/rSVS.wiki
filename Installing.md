[Home](Home) ; [Change log](https://github.com/Rayonier/rSVS/wiki/rSVS-Change-Log) ; Install ; [Examples](Examples) ; [Using rSVS](https://github.com/Rayonier/rSVS/wiki/Using-rSVS) ; [Details](https://github.com/Rayonier/rSVS/wiki/Implementation)

## Installing and Building the rSVS Package

You can use the rSVS package by downloading and installing the package one of two ways.  Both require at a minimum a copy of R that is at least version 3.5.2.  rSVS is currently being developed and tested with R 4.0.  RStudio is recommended but not required, but all examples in this Wiki are using the RStudio environment.

## Installing From Binary Distribution

Check the Release link the rSVS repository Code tab for the most recent version.

[[images/rSVS-Release-small.png]]

From the Release Page you can download the appropriate .zip file used for installation.

[[images/rSVS-Release-Page-small.png]]

The easiest way to install the binary distribution is to use the Install button on the Packages tab in RStudio.  On the Install Packages dialog change Install from: to "Package Archive File (.zip; .tar.gz)" and browse to where you saved the download .zip file, confirm Install to library, and click the Install button.

[[images/RStudio-Install-From-File.png]]

Use "Install package(s) from local files" on the Packages menu if you are using RGui.

## Installing From Downloaded/Cloned Repository

You can either select the Download button on the GitHub repository page or copy the URL and provide that to your local Git client (Git GUI, Git Bash, TortoiseGit, GitHub Desktop, etc.) to clone the repository.  If you use the download button you will need to un-archive the file before doing the build and install.

[[images/rSVS-Download-Repo-small.png]]

NOTE: You will need devtools and dependencies to build the package from the repository.

Open RStudio and navigate to the repository directory using Session/Set Working Directory.
```R
require(devtools)
devtools::build(binary=TRUE)
```

## Getting Started with rSVS

Once installed you can get an overview of the package by looking at the package documentation.
```R
library(rSVS)
help("rSVS-package")
```

NOTE: The first time you run many of the functions in rSVS the package will check to see if you have a Python distribution available.  If not, the package will prompt you to allow it to install (unzip) a package internal copy of Python so that it's "back-end" can do it's work.  Example visualizations from the SVS_Example() function will work without this step so that you can demo the package.