## Initialize and load data
Now that we have our input files, look at the script, you should have these first lines:
```r
# Path to askoR file 
library(askoR)

# Sets defaults parameters
parameters<-Asko_start()
```
Don't forget to r}place the paths, the first one to the _askoR.R_ script and the second one to your working directory (containing the **input** folder).
<br/><br/>
Once this step has been completed, you will be able to indicate the names of the analysis files:
```r
# output directory name (default DE_analysis)
parameters$analysis_name="DEG_test"

# input files:
# matrix of different contrasts desired
parameters$contrast_file = "Contrasts.txt"    
# file containing the functional annotations for each gene
parameters$annotation = "Genes_annotations.txt"      
# GO annotation files
parameters$geneID2GO_file = "GO_annotations.txt"   
```
 - If you use a counts matrix :
```r
# matrix of count for all samples/conditions
parameters$fileofcount = "CountsMatrix.txt"  
# file describing all samples
parameters$sample_file = "Samples_CountsMatrix.txt"  
```
 - If you use files of counts :
```r
# file describing all samples
parameters$sample_file = "Samples_CountsFiles.txt"
# column with the gene names (default 1)
parameters$col_genes = 1          
# column with the counts values (default 7)
parameters$col_counts = 7 
# field separator (default "\t")
parameters$sep = "\t" 
```
We are informed that two samples, "AC3R2" and "BC3R3", had problems during the experiments, it is requested to extract it from our analysis. No need to redo all the files, just use the parameter: ```parameters$rm_sample```.  You can provide a list of samples **"c("sample1","sample2","sample3",...)**, or a single sample **c("sample1")**. In the same way, if you only want to work on a part of your samples, you can use ```parameters$select_sample```.
```r
# delete sample AC3R2 
parameters$rm_sample = c("AC3R2","BC3R3")
```
It's time to load your data:
```r
data<-loadData(parameters)
##
##  Create directories:
##   ../inst/extdata//DEG_test/ 
##   ../inst/extdata//DEG_test/images/ 
##   ../inst/extdata//DEG_test/Askomics/ 
## 
## Samples:
##  [1] "AC1R1" "AC1R2" "AC1R3" "BC1R1" "BC1R2" "BC1R3" "AC2R1" "AC2R2" "AC2R3"
## [10] "BC2R1" "BC2R2" "BC2R3" "AC3R1" "AC3R3" "BC3R1" "BC3R2"
## 
## Conditions :
##  [1] AC1 AC1 AC1 BC1 BC1 BC1 AC2 AC2 AC2 BC2 BC2 BC2 AC3 AC3 BC3 BC3
## Levels: AC1 AC2 AC3 BC1 BC2 BC3
## 
## Contrasts:
##     AC1vsAC2 AC1vsAC3 AC2vsAC3 BC1vsBC2 BC1vsBC3 BC2vsBC3 AC1vsBC1 AC2vsBC2
## AC1        +        +        0        0        0        0        +        0
## AC2        -        0        +        0        0        0        0        +
## AC3        0        -        -        0        0        0        0        0
## BC1        0        0        0        +        +        0        -        0
## BC2        0        0        0        -        0        +        0        -
## BC3        0        0        0        0        -        -        0        0
##     AC3vsBC3
## AC1        0
## AC2        0
## AC3        +
## BC1        0
## BC2        0
## BC3        -
```
You can see that two folders have been created in DEG_test:
  
 - **images:** You can see that two folders have been created in DEG_test.
 - **Askomics:** will contain the results of the differential analysis for each contract. All these files are in a format readable by askomics. 
