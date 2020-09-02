## Filtering data
For the filters the CPM method is used, you can set the cutoff values you want to:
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
The filtered data is saved in a structure called here: **asko_filt**. In the folder **DEG_test/images/**, you should find the images representing your data before and after filtering.<br/>

<img src="https://github.com/asusete/askoR/blob/master/inst/extdata/DEG_test/images/DEG_test_boxplot_logcpm_before_filtering.png" alt="boxplot1" width="400px"/>
<img src="https://github.com/asusete/askoR/blob/master/inst/extdata/DEG_test/images/DEG_test_boxplot_logcpm_after_filtering.png" alt="boxplot2" width="400px"/>
<img src="https://github.com/asusete/askoR/blob/master/inst/extdata/DEG_test/images/DEG_test_barplot_logcpm_before_filtering.png" alt="barplot1" width="400px"/>
<img src="https://github.com/asusete/askoR/blob/master/inst/extdata/DEG_test/images/DEG_test_barplot_logcpm_after_filtering.png" alt="barplot2" width="400px"/>
<img src="https://github.com/asusete/askoR/blob/master/inst/extdata/DEG_test/images/DEG_test_raw_data_1.png" alt="rawdata" width="400px"/>
<img src="https://github.com/asusete/askoR/blob/master/inst/extdata/DEG_test/images/DEG_test_filtered_data_1.png" alt="filtered" width="400px"/>

You notice that the legend of the density graphs is very low compared to the graph. You can correct this with the options ```parameters$densinset``` which modifies the position of the legend, it is also possible to define the number of columns with ```parameters$legendcol```. Finally, restart "GEfilt" function.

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
Once the filters have been made, we can proceed to the normalization of the data. At this step, you can generate file with normalize factor values for each sample ```parameters$norm_factor=TRUE``` and/or generate with normalize counts ```parameters$norm_counts=TRUE```.

```r
# run normalization
asko_norm<-GEnorm(asko_filt, asko_data, data, parameters)
```
Normalized data is saved in a structure called here : **asko_norm**. In the folder **DEG_test/images/**, you should find the images representing your data after normalization. Two files are automatically generated because they will be used for co-expression analysis: _"DEG_test_CPMNormCounts.txt"_ and _"DEG_test_CPM_NormMeanCounts.txt"_.<br/>

<img src="https://github.com/asusete/askoR/blob/master/inst/extdata/DEG_test/images/DEG_test_boxplot_logcpm_after_norm.png" alt="boxplot" width="400px"/>
<img src="" alt="" width="400px"/>
<img src="https://github.com/asusete/askoR/blob/master/inst/extdata/DEG_test/images/DEG_test_heatmap_CPMcounts_per_sample.png" alt="heatmap1" width="400px"/>
<img src="https://github.com/asusete/askoR/blob/master/inst/extdata/DEG_test/images/DEG_test_heatmap_meanCounts_per_condi.png" alt="heatmap2" width="400px"/>
<br/><br/>

## Correlation
From the filtered and normalized data, we can re-correlate the correlation between our samples.
```r
GEcorr(asko_norm,parameters)
```
Several graphics will be saved in the **DEG_test/images/** folder, including MDS and PCA plots. Axis1 vs axis2 differentiate our A and B samples.
<br/><br/>
<img src="https://github.com/asusete/askoR/blob/master/inst/extdata/DEG_test/images/DEG_test_MDS_corr_axe1_2.png" alt="MDS" width="400px"/>
<img src="https://github.com/asusete/askoR/blob/master/inst/extdata/DEG_test/images/DEG_test_PCA_axe1_2.png" alt="PCA" width="400px"/>

