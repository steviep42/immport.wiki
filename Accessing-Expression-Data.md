First, you will need to install the basic BioConductor package. To do that, execute the following. You only need to do it once. 

     > install.packages("BiocManager")
     > BiocManager::install()

Load the libraries

     > library(ImmuneSpaceR)
     > library(Biobase)

     # Working with microarray data - use SDY80

     > tmp <- CreateConnection("SDY80")

     # See what datasets are available

     > tmp$listDatasets()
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

        # You can specify gene expression

       > tmp$listDatasets(output="expression")

        SDY80_Other_Cohort2_Geo
	SDY80_PBMC_Cohort2_Geo

     # There are two matrices you can get

       > sdy80_other_cohort2 <- tmp$getGEMatrix("SDY80_Other_Cohort2_Geo")

       Downloading matrix..
       Constructing ExpressionSet

       # What you get back is an expression set that can be inspected using methods 
       # from Biobase which is part of the BioConductor library

       > sdy80_other_cohort2
       ExpressionSet (storageMode: lockedEnvironment)
       assayData: 22451 features, 117 samples 
         element names: exprs 
       protocolData: none
       phenoData
       sampleNames: BS630794 BS630857 ... BS630919 (117 total)
       varLabels: study_time_collected study_time_collected_unit ...
        biosample_accession (6 total)
       varMetadata: labelDescription
       featureData
         featureNames: FAM87B LINC01128 ... HLA-DMB (22451 total)
         fvarLabels: FeatureId gene_symbol
         fvarMetadata: labelDescription
       experimentData: use 'experimentData(object)'
     Annotation: 

     # Pull out the actual matrix
     # This might be all we need for the ImmPort project

     > exprs(sdy80_other_cohort2)[1:5,1:5]
                   BS630794 BS630857 BS630795 BS630858 BS630796
         FAM87B    5.764936 5.635085 5.415709 5.540884 5.247798
         LINC01128 6.374157 6.263569 6.363796 6.634145 6.445614
         SAMD11    6.573305 6.959861 6.674295 6.652168 6.543777
         KLHL17    6.846578 6.967871 6.685901 6.797670 6.651982
         PLEKHN1   6.632047 7.180250 6.813897 6.803131 6.642928


        # Here are some other common methods for working with 
        # Expressionsets

        # Get sample names from phenotype data
        > sample.phenoData <- phenoData(sdy80_other_cohort2)
        > pData(sample.phenoData)
     
                          study_time_collected study_time_collected_unit participant_id
        BS630794                    0                      Days   SUB114450.80
        BS630857                    1                      Days   SUB114450.80
        BS630795                    0                      Days   SUB114451.80
        BS630858                    1                      Days   SUB114451.80
        BS630796                    0                      Days   SUB114452.80
        BS63


        # Get a list of all the variable names in the phenoData

        > varLabels(sample.phenoData)
       [1] "study_time_collected"      "study_time_collected_unit"
       [3] "participant_id"            "cohort"                   
       [5] "cohort_type"               "biosample_accession"    


        # Get feature Names
        > featureNames(sample.phenoData)
        [1] "BS630794" "BS630857" "BS630795" "BS630858" "BS630796" "BS630859"
        [7] "BS630797" "BS630860" "BS630798" "BS630861" "BS630799" "BS630862"
        [13] "BS630800" "BS630863" "BS630801" "BS630864" "BS630802" "BS630865"
  
varLabels(sample.phenoData)

# Get the biosample_accession name
sample.phenoData$biosample_accession

# Get the sample names
sampleNames(sample.phenoData)


# Get feature Names
featureNames(sample.phenoData)


