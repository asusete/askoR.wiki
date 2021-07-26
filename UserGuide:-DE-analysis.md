## Differential gene expression analysis

Differential expression analysis is made with edgeR. AskoR uses the calcNormFactors function of the edgeR library, for scaling the data  among all libraries and removing the effects of outliers. The default method of this normalization procedure uses a trimmed mean of M-values (TMM) between each pair of samples, but can be changed by the users to Relative Log expression (RLE) or upperquartile. For general experiments, edgeR uses the Cox-Reid profile-adjusted likelihood method in estimating dispersion. This method is based on the idea of approximate conditional likelihood. It takes care of multiple factors by fitting generalized linear models (GLM) with a design matrix. After that we can proceed with testing procedures for determining differential expression using the _"likelihood ratio test"_ (LRT) or _"quasi-likelihood ratio f-test"_ (QLF). The  testing  can  be  done  by  using  the  glmLRT() or functions glmFit().<br/>

For each contrast, results of the test are displayed and a file is created to store information about all the tested genes and also about the differentially expressed genes (DEGs). These files are in a format readable by Askomics to facilitate the integration of these data in this tool. The function also generates graphical outputs (Volcano, Mean-Difference plots and Heatmap plot of top list of the DEGs).<br/>

Several parameters can be used :

```r
# FDR threshold
parameters$threshold_FDR = 0.05
# logFC threshold
parameters$threshold_logFC = 0
# normalization method
parameters$normal_method = "TMM"
# p-value adjust method
parameters$p_adj_method = "BH"
# GLM method
parameters$glm = "lrt"
```
You can decide to get the Volcano or Mean-Difference Plots for each contrast:
```r
# Mean-Difference Plot of Expression Data (aka MA plot)
parameters$plotMD = TRUE
# Volcano plot for a specified coefficient/contrast of a linear model
parameters$plotVO = TRUE
```
Once our parameters are defined, we can start the analysis.
```r
# run differential expression analysis
resDEG<-DEanalysis(asko_norm, data, asko_data, parameters)

## 
## AC1<AC2 AC1=AC2 AC1>AC2 
##    1747    8358     886
## 
## AC1<AC3 AC1=AC3 AC1>AC3 
##    1323    9074     594
## 
## AC2=AC3 
##   10991
## 
## BC1<BC2 BC1=BC2 BC1>BC2 
##      45   10203     743
## 
## BC1=BC3 
##   10991
## 
## BC2<BC3 BC2=BC3 BC2>BC3 
##       1   10989       1
## 
## AC1<BC1 AC1=BC1 AC1>BC1 
##     635   10055     301
## 
## AC2<BC2 AC2=BC2 AC2>BC2 
##    2175    6599    2217
## 
## AC3<BC3 AC3=BC3 AC3>BC3 
##    1230    8126    1635
## 
## Create Summary file
##
```
For each contrast, you will find the number of over- or under-expressed genes. Genotype B does not show any major effects of the treatment, unlike genotype A. We also observe a certain number of differentially expressed genes between the genotypes.<br/>
<br/>
A file named **"DEG_test_summary_DE"** is located in the **DEG_test/** folder, which contains for each gene whether it is over-expressed (**1**) or under-expressed (**-1**) or neutral (**0**) for a given contrast. If you had provided an annotation file, these will be found in the last columns.<br/>
<br/>
First lines of the :
|  | AC1vsAC2 | AC1vsAC3 | **...** | AC2vsBC2 | AC3vsBC3 | Description |
|:-|:-:|:-:|:-:|:-:|:-:|:-|
|Gene_000002 | 0 | 0 | **...** | 0 | 0 | hypothetical protei...|
|Gene_000003 | -1 | 0 | **...** | 0 | 0 | histone-lysine n-m...|
|Gene_000004 | 1 | 1 | **...** | -1 | 0 | hypothetical prote...|
|**...** |

You'll find in **"DEG_test/images/"** directory, les Volcano, MD plots and heatmap for each contrast.<br/><br/>
<img src="https://github.com/asusete/askoR/blob/master/inst/extdata/DEG_test/images/AC3vsBC3_MeanDifference_of_ExpressionData.png" alt="DEplot1" width="400px"/>
<img src="" alt="" width="400px"/>
<img src="https://github.com/asusete/askoR/blob/master/inst/extdata/DEG_test/images/AC3vsBC3_VolcanoPlot.png" alt="DEplot2" width="400px"/>
<img src="https://github.com/asusete/askoR/blob/master/inst/extdata/DEG_test/images/AC3vsBC3_topDGE_heatmap.png" alt="DEplot3" width="400px"/>

