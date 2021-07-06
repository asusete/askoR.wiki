## Filtering data
Some genes are not expressed in any samples. Others are expressed at extremely low levels. We need to remove these genes from further analysis. Here counts are converted to Counts Per Million (CPM) values using the cpm function in edgeR. CPMs are calculated by normalizing the read counts by the total counts per sample. By default, a gene has to have more than 0.5 CPM in at least 3 samples. Otherwise, the gene is removed. 
<br/><br/>
You can specify another "CPM threshold" or "minimum samples" by changing this options, and next run GEfilt function:
```r
# CPM's threshold 
parameters$threshold_cpm = 0.5  
# minimum of sample which are upper to cpm threshold 
parameters$replicate_cpm = 3 # we have 3 replicates

# run filtering 
asko_filt<-GEfilt(data, parameters)

# Total number of filtered genes: 
dim(asko_filt$counts)[1]
## [1] 10991
```
The filtered data is saved in a structure called here: **asko_filt**.<br/>
In the folder **DEG_test/DataExplore/**, you should find the images representing your data before and after filtering.<br/>

<img src="https://github.com/asusete/askoR/blob/master/inst/extdata/DEG_test/images/DEG_test_boxplot_logcpm_before_filtering.png" alt="boxplot1" width="400px"/>
<img src="https://github.com/asusete/askoR/blob/master/inst/extdata/DEG_test/images/DEG_test_boxplot_logcpm_after_filtering.png" alt="boxplot2" width="400px"/>
<img src="https://github.com/asusete/askoR/blob/master/inst/extdata/DEG_test/images/DEG_test_barplot_logcpm_before_filtering.png" alt="barplot1" width="400px"/>
<img src="https://github.com/asusete/askoR/blob/master/inst/extdata/DEG_test/images/DEG_test_barplot_logcpm_after_filtering.png" alt="barplot2" width="400px"/>
<img src="https://github.com/asusete/askoR/blob/master/inst/extdata/DEG_test/images/DEG_test_raw_data_1.png" alt="rawdata" width="400px"/>
<img src="https://github.com/asusete/askoR/blob/master/inst/extdata/DEG_test/images/DEG_test_filtered_data_1.png" alt="filtered" width="400px"/>

These graphs allow you to check that you are filtering your data correctly or sufficiently. If, however, the peak of non-expressed or very weakly expressed genes remains high, you can modify "CPM threshold" and/or "minimum samples" options.
<br/><br/>
You notice that the legend of the density graphs is too far below compared to the graph. You can correct this with the options ```parameters$densinset``` which modifies the position of the legend, it is also possible to define the number of columns with ```parameters$legendcol```. Sometimes you will have to test different values to get a correct position.
<br/><br/>
Finally, re-run "GEfilt" function:
```r
# Set position the legend in bottom density graphe
parameters$densinset = 0.20
# Set numbers of column for legends
parameters$legendcol = 8
# run filtering
asko_filt<-GEfilt(data, parameters)
```
<img src="https://github.com/asusete/askoR/blob/master/inst/extdata/DEG_test/images/DEG_test_raw_data.png" alt="rawdata" width="400px"/>
<img src="https://github.com/asusete/askoR/blob/master/inst/extdata/DEG_test/images/DEG_test_filtered_data.png" alt="filtered" width="400px"/>

## Normalize data
Since the sequencing depth might differ between samples, a per-sample library size normalization must be performed before samples can be compared.<br/>
By default, we use the TMM (trimmed mean of M values) normalization method to calculate effective libraries sizes, which are then used as part of the per-sample normalization. This normalization method is based on the hypothesis that most genes are not differentially expressed and it's implemented in the edgeR Bioconductor package as the default normalization method.<br/>
You can choose another normalization method by modify ```parameters$normal_method="TMM"``` (allowed methods: TMM, RLE, upperquartile or "none").

```r
# run normalization
asko_norm<-GEnorm(asko_filt, asko_data, data, parameters)
```
Normalized data is saved in a structure called here : **asko_norm**. <br/>
In the folder **DEG_test/DataExplore/**, you should find the images representing your data after normalization. Two files are automatically generated, in **DEG_test/NormCounts/** folder, because they will be used for co-expression analysis: _"DEG_test_CPMNormCounts.txt"_ and _"DEG_test_CPM_NormMeanCounts.txt"_.<br/>

<img src="https://github.com/asusete/askoR/blob/master/inst/extdata/DEG_test/images/DEG_test_boxplot_logcpm_after_norm.png" alt="boxplot" width="400px"/>
<img src="" alt="" width="400px"/>
<img src="https://github.com/asusete/askoR/blob/master/inst/extdata/DEG_test/images/DEG_test_heatmap_CPMcounts_per_sample.png" alt="heatmap1" width="400px"/>
<img src="https://github.com/asusete/askoR/blob/master/inst/extdata/DEG_test/images/DEG_test_heatmap_meanCounts_per_condi.png" alt="heatmap2" width="400px"/>
<br/><br/>

## Correlation
Before proceeding with the computations for differential expression, it is possible to produce a plot showing the sample relations based on multidimensional scaling. The ideal being that the intergroup variability, representing the differences between the experimental conditions, is greater than the intragroup variability, which can represent the technical or biological variability.<br/>
One way to visualize the variation in a dataset is to use Multi-dimensional Scaling (MDS) or Principal Component Analysis (PCA) graphs. Results are typically presented as a two-dimensional plot in which the data is visualized along axes that describe the variation within the data set. In this way, a PCA or MDS graph can help visualize clustering among replicas and help identify technical or biological outliers.
```r
GEcorr(asko_norm,parameters)
```
Several graphics will be saved in the **DEG_test/DataExplore/** folder.<br/>
<br/><br/>
<img src="https://github.com/asusete/askoR/blob/master/inst/extdata/DEG_test/images/DEG_test_MDS_corr_axe1_2.png" alt="MDS" width="400px"/>
<img src="https://github.com/asusete/askoR/blob/master/inst/extdata/DEG_test/images/DEG_test_PCA_axe1_2.png" alt="PCA" width="400px"/>
<br/><br/>
In this dataset, it can be seen that the samples cluster well within the experimental groups on dimensions 1 and 2, all condition B samples are on one side of the diagonal and condition A samples are on the other side.
