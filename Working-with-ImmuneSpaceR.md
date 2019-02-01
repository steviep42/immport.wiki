ImmuneSpaceR is a thin wrapper around Rlabkey to access the [ImmuneSpace](https://www.immunespace.org/) database from R. ImmuneSpace provides a set of standardized modules to explore datasets, and perform specific analyses. We can use the ImmuneSpaceR package to get this information from with R itself. Some setup is require to do this. 

## User Credentials on ImmuneSpace

First, create a user id on the [ImmuneSpace](https://www.immunespace.org/) site itself. We need this credential to access the site from R which will use this information.

## Install ImmuneSpaceR 

Install the package by following the instructions [given here](https://github.com/RGLab/ImmuneSpaceR) which should be considered authoritative although I will summarize here:

## Start an R Session

     > source("https://bioconductor.org/biocLite.R")
     > biocLite("ImmuneSpaceR")

## Setup your .netrc file

The database will be accessed using the userid / password pair your created to access the IummuneSpace site. 
The R package will want to read a file from your home folder/directory called .netrc which contains your login and password information. So, in your home directory, create a file called **.netrc** Note that there is a leading period in front. On a Mac your home directory is simply your default folder when you log in. If you are in doubt then simply do:

    > Sys.getenv("HOME")
     [1] "/Users/esteban"

The format of the **.netrc** file will look like the following though you will need to replace the login and password with your information.

     machine www.immunespace.org
     login myUser@mySite.com
     password superSecretPassword

After this you should be able to use the package. Here is an example session using one of the example studies from Immport.

     > library(ImmuneSpaceR)
     > study <- CreateConnection("SDY80")
     > study$listDatasets()
       datasets
	    fcs_analyzed_result
	    cohort_membership
	    demographics
	    elispot
	    neut_ab_titer
	    gene_expression_files
       Expression Matrices
	    SDY80_Other_Cohort2_Geo
	    SDY80_PBMC_Cohort2_Geo

Let's fetch the **fcs_analyzed_result** file that was used in the example on the Google storage for SDY80. 

       > fcs_analyzed_result <- study$getDataset("fcs_analyzed_result")
       > head(fcs_analyzed_result)[1:4,1:10]
         participant_id age_reported gender  race  cohort study_time_collected study_time_collected_unit
         1:   SUB114469.80           56 Female White Cohort2                   -7                      Days
         2:   SUB114476.80           33   Male White Cohort2                    0                      Days
         3:   SUB114477.80           21 Female White Cohort2                    0                      Days
         4:   SUB114496.80           24 Female White Cohort2                    0                      Days
         population_cell_number cell_number_unit population_definition_reported
         1:                   56.8       percentage                      CD45+CD3+
         2:                   2.07       percentage         CD45+CD3+CD4+CD8-CD25+
         3:                   96.7       percentage         CD45+CD3+CD8+CD4-CD27+
         4:                   1.63       percentage         CD45+CD3+CD4+CD8-CD38+

We could then use this as input to the [converter program we wrote](https://github.com/steviep42/immport/blob/master/src/R/fcs_converter.Rmd) to generate the annotation and data matrix for the fcs data. 

