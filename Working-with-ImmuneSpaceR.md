## ImmuneSpaceR

ImmuneSpaceR is a thin wrapper around Rlabkey to access the [ImmuneSpace](https://www.immunespace.org/) database from R. ImmuneSpace provides a set of standardized modules to explore datasets, and perform specific analyses. We can use the ImmuneSpaceR package to get this information from with R itself. Some setup is require to do this. 

### Userid on ImmuneSpace

First, create a user id on the [ImmuneSpace](https://www.immunespace.org/) site itself. We need this credential to access the site from R which will use this information.

### Install ImmuneSpaceR 

Install the package by following the instructions [given here](https://github.com/RGLab/ImmuneSpaceR) which should be considered authoritative although I will summarize here:

#### Start an R Session

     > source("https://bioconductor.org/biocLite.R")
     > biocLite("ImmuneSpaceR")

### Setup your .netrc file

The database is accessed with your credentials. A .netrc file storing login and password information is required.
In your home directory, create a file called **.netrc** Note that there is a leading period in front. On a Mac your home directory is simply your default folder when you log in. If you are in doubt then simply do:

    > Sys.getenv("HOME")
    [1] "/Users/esteban"

