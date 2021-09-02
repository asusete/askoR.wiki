## Gene clustering for Co-expression analysis

ClustAndGO function is based on "coseq" package for gene clustering and enables to highlight DE genes (in at least 1 contrast) that have the same expression profile. Genes profiles are clustered using adapted transformations and mixture models or K-means algorithm. A model selection criteria is proposed to choose an appropriate number of clusters.

Through ClustAndGO, the list of the genes of each cluster is extracted as a table and graphical outputs are produced to visualize cluster profiles. The function provided in AskoR also allows automatically to describe each cluster (gene expression, gene lists shared with several contrasts, GO-enrichmment).

First, you have to define some parameters for the analysis. Here are the parameters to define for gene clustering analysis:

 - ```parameters$coseq_data``` &nbsp;the type of data you want to cluster ... 
    + **"LogScaledData"**: log2(data+1) - for this you have to put ```parameters$coseq_transformation="none"```
    + **"ExpressionProfiles"**: sample expression / sum of expression in all samples - choosen default approach by coseq creators.

 - ```parameters$coseq_model``` &nbsp;the algorythm for the clustering 'kmeans', 'Normal' (gaussian mixture model).

 - ```parameters$coseq_transformation``` &nbsp;the transformation applied to the expression profiles for the clustering - sample expression / sum of expression in all samples, ("voom", "logRPKM", "arcsin", "logit", "logMedianRef", "logclr", "clr", "alr", "ilr", "none").

 - ```parameters$coseq_ClustersNb``` &nbsp;the number of clusters to be build ...
    + **a fixed number** from 2 to 25, i.e. ```parameters$coseq_ClustersNb=4```.
    + [by default] fixed range **2:25**, i.e. ```parameters$coseq_ClustersNb=2:25```. Coseq choose a number chosen between 2 to 25 clusters based on the Integrated Completed Likelihood (ICL) criterion (in the case of the Gaussian mixture model) or on the slope heuristics (in the case of the K-means algorithm). 

 - ```parameters$coseq_HeatmapOrderSample``` &nbsp;choose "TRUE" if you don't want the samples to be clustered and prefer to keep the initial sample order.

**Note:** If a GO annotation file has been provided by the user, don't forget also to define parameters for GO enrichment analysis in each cluster ([Cf. GO enrichment Section](#GO) for parameters).

You can then run clustering analysis to highlight co-expression profiles:
```r
# Parameters for gene clustering
parameters$coseq_data = "ExpressionProfiles"
parameters$coseq_model = "kmeans"     
parameters$coseq_transformation = "clr"
parameters$coseq_ClustersNb = 4   
parameters$coseq_HeatmapOrderSample = FALSE

# Parameters for GO enrichment 
parameters$GO_threshold = 0.05
parameters$GO_min_num_genes = 10
parameters$GO_algo = "weight01"
parameters$GO_stats = "fisher"

# Parameters for GO enrichment graphs
parameters$GO_max_top_terms = 10
parameters$GO_min_sig_genes = 2
parameters$Ratio_threshold = 2

# run analysis
clust<-ClustAndGO(asko_norm,resDEG,parameters, data)
```

A directory **"DEG_test/Clustering/OnDEgenes/"** is created, in which you will find one directory per analysis (the name will depend on the model, the transformation, and the number of clusters chosen).

### Recommendations

 - Coseq is designed to clusterize expression profiles (sample expression / sum of expression in all samples) with one of the transformations available but some users may want to clusterize directly the scaled log+1 expression. In that case, set ```parameters$coseq_data="LogScaledData"``` and<br/>```parameters$coseq_transformation="none"```.
 
 - "K-means" model is widely used and quite fast but it is a particular case of a gaussian mixture model where samples are suposed to be independant (correlation between samples = 0 and same variance). If you want to use a more flexible model, you set the ```parameters$coseq_model="Normal"``` to apply a global gaussian mixture model.
 
 - When using "K-means" model, the "clr" transformation is recommended by coseq in many cases but, if you are trying to identify very specific clusters (for example tissue specific clusters) you can test the "logclr" transformation. 
 
 - When using "Normal" model, "arcsin" or "logit" transformations should be tested at the beginning.
 
 - Analyze your results of GO-enrichment very carefully if you have **less than 100 genes** in the cluster.

### Global outputs

Several files (tables and plots) are saved in the directory of the analysis and one directory per cluster is created (which contains detailed files for each cluster).

#### Tables

A global table is generated including the name of the genes, their cluster, their expression in all experimental conditions (normalized counts, in CPM), their DE status in all contrasts, and their description if an annotation file is provided.

```{r table5, echo=FALSE}
dt<-read.table("../inst/extdata/DEG_test/Clustering/OnDEgenes/kmeans_clr_4clusters/DEG_test_ClusteringSUMMARY_kmeans_clr.txt", header=TRUE, sep="\t", row.names=1)
kableExtra::kable(dt[1:5,], "html") %>% kableExtra::kable_styling(bootstrap_options = c("hover", "condensed", "responsive"), full_width=FALSE) %>% kableExtra::column_spec(18, width_min = "25em")%>% kableExtra::scroll_box(width="595px", box_css="margin-left: 65px; margin-right: 5px;")
```

#### Plots

A boxplot is produced to visualize the log scaled expression of all the genes in each cluster and each experimental condition:

```{r ClustAndGOboxplot, fig.cap="Boxplots of log scaled gene expression in all clusters", echo=FALSE, fig.align= "center", out.width='65%',  out.extra='style="display:inline-block;margin:0;padding:0;"'}
knitr::include_graphics("../inst/extdata/DEG_test/Clustering/OnDEgenes/kmeans_clr_4clusters/DEG_test_Boxplots_ScaledCPM_kmeans_clr.png")
```

This is also represented as a heatmap, which can more easily enable to see gene proportion in each cluster and each experimental condition:

```{r ClustAndGOheatmap, fig.cap="Heatmap of log scaled gene expression in all clusters", echo=FALSE, out.width='90%', fig.align= "center", out.extra='style="display:inline-block;margin:0;padding:0;"'}
knitr::include_graphics("../inst/extdata/DEG_test/Clustering/OnDEgenes/kmeans_clr_4clusters/DEG_test_Heatmap_ScaledCPM_kmeans_clr.png")
```

Coseq package produces probability graphs that are concatenated in one graph in ClustAndGO function. On the left you can see if clusters are robusts (if the gene is affiliated to the same cluster for more than 80% of the iterations it appears in black and its affiliation is supposed to be robust - the affiliation of red genes is less robust). On the right, you can see the number (and so evaluate the proportion) of robust and non-robust genes in each cluster:<br/><br/>

```{r ClustAndGOboxplot2, fig.cap="Probability graph in all clusters", echo=FALSE, fig.align= "center", out.width='90%',  out.extra='style="display:inline-block;margin:0;padding:0;"'}
knitr::include_graphics("../inst/extdata/DEG_test/Clustering/OnDEgenes/kmeans_clr_4clusters/DEG_test_ClusterProbabilities_kmeans_clr_Threshold0.8.png")
```


### Per-cluster outputs

In the directory of the clustering analysis, a supplementary directory is created for each cluster in which you can find tables, plots, and a sub-directory which contains the lists of the genes for each GO-term enriched in the cluster.

#### Scaled-expression boxplot

First, for each cluster, log scaled expression is represented for the genes of the cluster. <br/><br/>

```{r ScaledExprBoxplot, fig.cap="Log scaled gene expression in all clusters", echo=FALSE, fig.align= "center", out.width='50%',  out.extra='style="display:inline-block;margin:0;padding:0;"'}
knitr::include_graphics("../inst/extdata/DEG_test/Clustering/OnDEgenes/kmeans_clr_4clusters/Cluster_3/DEG_test_ScaledExpression_kmeans_clr_Cluster_3.png")
```

#### GO-enrichment

If a GO-annotation file is provided by the user, ClustAndGO performs automatically GO-term enrichment analysis for each cluster. 

**A) Graphical outputs**

Barpgraphs for each GO category are saved with the information of the enrichment ratio, the number of genes behind the enrichment and the p-value :<br/><br/>

```r
knitr::include_graphics("../inst/extdata/DEG_test/Clustering/OnDEgenes/kmeans_clr_4clusters/Cluster_3/DEG_test_GOEnrichment_kmeans_clr_Cluster_3_BP.png")
knitr::include_graphics("../inst/extdata/DEG_test/Clustering/OnDEgenes/kmeans_clr_4clusters/Cluster_3/DEG_test_GOEnrichment_kmeans_clr_Cluster_3_CC.png")
knitr::include_graphics("../inst/extdata/DEG_test/Clustering/OnDEgenes/kmeans_clr_4clusters/Cluster_3/DEG_test_GOEnrichment_kmeans_clr_Cluster_3_MF.png")
```

And a synthetic plot concatenates the 3 categories :<br/><br/>

```r
knitr::include_graphics("../inst/extdata/DEG_test/Clustering/OnDEgenes/kmeans_clr_4clusters/Cluster_3/DEG_test_Ratio_BUBBLESgraph_kmeans_clr_Cluster_3.png")
```


**B) Tabular outputs**

Tabular outputs are created, identical to those produced by the GOenrichment function. [Cf. GO enrichment Section](#GOtables)

#### Enrichment of contrast-specific genes

Since not all genes are DE in all contrasts (clustering performed on the list of DE genes in at least 1 contrast of the experiment), a representation highlighting the number of DE genes in each cluster is created. 

The plot shows, for each contrast of interest, the percentage of DE genes in the contrast in the cluster compared to the total number of DE genes in the contrast : "\*" indicates whether the contrast is enriched in genes of the cluster. To define this significance, a Chi2 test is performed between 1) the (observed) proportion of genes in each contrast belonging to the cluster relative to the total number of genes in the contrast, and 2) the (expected) proportion of total genes in the cluster relative to the total number of DE genes in at least 1 of the contrasts (total number of genes used for clustering). If the Chi2 p-value is less than 0.05, and the observed proportion is greater than the expected proportion in a particular contrast, the contrast is statistically significantly enriched in genes of the cluster (data embedded in the graph: "\***" 0.001; "\**" 0.01; "\*" 0.05). 

For example in cluster 3, the following plot shows that more than 750 genes are DE in contrast AC1vsAC3 and account for 40.5% of the total DE genes in contrast AC1vsAC3 (whereas the cluster 3 represents only 16.8% of the total number of total DE genes); this proportion shows that contrast AC1vsAC3 is significantly ("\***") enriched in genes of the cluster 3 (the contrast would not have been significantly enriched with genes of the cluster 3 if 16.8% of its genes had belonged to cluster 3, according to a random distribution of genes in the contrasts).

**Be careful**: the lower the number of genes (in the contrast and/or in the cluster), the less reliable the Chi2 test is. The interpretation of the significance is then difficult. <br/><br/>

```{r EnrichContrastCluster, fig.cap="Barplot of gene enrichment in contrasts", echo=FALSE, fig.align= "center", out.width='65%',  out.extra='style="display:inline-block;margin:0;padding:0;"'}
knitr::include_graphics("../inst/extdata/DEG_test/Clustering/OnDEgenes/kmeans_clr_4clusters/Cluster_3/DEG_test_GenesInContrasts_kmeans_clr_Cluster_3.png")
```

#### UpSet plot of DEGs in contrasts

To identify in each cluster the DE genes specific to each contrast or common to several, the intersections between DE gene lists are represented with the UpSetR package.<br/><br/>

```{r UpSetCluster, fig.cap="UpSet graph (intersection of gene lists in contrasts)", echo=FALSE, fig.align= "center", out.width='85%',  out.extra='style="display:inline-block;margin:0;padding:0;"'}
knitr::include_graphics("../inst/extdata/DEG_test/Clustering/OnDEgenes/kmeans_clr_4clusters/Cluster_3/DEG_test_UpSet_kmeans_clr_Cluster_3.png")
```

### To go further : Include genes that are NOT DE

If you want, then you can include genes that are not DE in an additional (artificial) cluster and visualize it with the clusters identified on the DE genes with ClustAndGO function. This will also realize a GO-enrichment on these genes in a "NOT_DE" folder.<br/>

NOTE: you have to run this function after creating "clust" object with your ClustAndGO analysis (you can create multiple "clust" objects with different names and run the function on it).
```{r Clustering2, results='hide', eval=F}
IncludeNonDEgenes_InClustering(data, asko_norm, resDEG, parameters, clust)
```

It can allow you to visualize the profile of the genes that are not DE and their proportion in the whole experiment:<br/><br/>

```{r ClustAndGOboxplotNonDE, fig.cap="Boxplots of log scaled gene expression in all clusters", echo=FALSE, fig.align= "center", out.width='65%',  out.extra='style="display:inline-block;margin:0;padding:0;"'}
knitr::include_graphics("../inst/extdata/DEG_test/Clustering/OnDEgenes/kmeans_clr_4clusters/DEG_test_Boxplots_ScaledCPM_WithNonDEgenes_kmeans_clr.png")
```

```{r ClustAndGOheatmapNonDE, fig.cap="Heatmap of log scaled gene expression in all clusters", echo=FALSE, out.width='90%', fig.align= "center", out.extra='style="display:inline-block;margin:0;padding:0;"'}
knitr::include_graphics("../inst/extdata/DEG_test/Clustering/OnDEgenes/kmeans_clr_4clusters/DEG_test_Heatmap_ScaledCPM_WithNonDEgenes_kmeans_clr.png")
```

## Tips and tricks

### How to perform a GO-enrichment analysis on a specific gene list ?

If you want, you can also perform GO-enrichment on a specific list of genes (list of interest from another study, list of genes hightly expressed, ...). In this case, you can use the GOenrichment function with two supplementary parameters: the list of the names of the genes you want to analyze and the name you want to set for this list. This function produces the same outputs than the GOenrichment function used on contrasts in 'GO Enrichment Analysis' part.The directory used for the outputs is **"DEG_test/GOenrihcment/OnSpecificList_NameOfTheList/"**. Here is an example on the 1000 first genes of the list:

```{r GeneInformation0, results='hide', eval=F}
list=rownames(resDEG[1:1000,])
GOenrichment(resDEG, data, parameters, list, "First1000genes")

```

### How to perform a clustering analysis on a specific gene list ?

On the same way, you can perform clustering on a specific list of genes (list of interest from another study, list of genes hightly expressed, ...). In this case, you can use the ClustAndGO function with two supplementary parameters: the list of the names of the genes you want to analyze and the name you want to set for this list. This function produces the same outputs than the ClustAndGO function used on all the DE genes in 'Gene clustering for Coexpression analysis' part. The directory used for the outputs is **"DEG_test/Clustering/OnSpecificList_NameOfTheList/"**.Here is an example on the 1000 first genes of the list:

```{r ClusteringOnList, results='hide', eval=F}
list=rownames(resDEG[1:1000,])
ClustAndGO(asko_norm,resDEG,parameters, data, list, "First1000genes")
```

### How to extract gene informations from a specific gene list ?

Another function have been developed to enable the user to obtain heatmap expression and summary table (with all informations generated during the analysis : name of the genes, normalized expression in CPM in each experimental condition, DE status in contrasts, gene description, and cluster membership).

In addition to the objects "resDEG" and "data", the function needs a list containing the names of the genes you want to analyze and a name for the list. A **"DEG_test/GeneListExplore/NameOfTheList/"** directory is created. 

First, you can draw a heatmap with scaled expression (CPM) of a specific gene list of interest together with the status (OVER/UNDER-differentially expressed or not). Here is an example with the first 25 genes of the dataset:

```{r GeneInformation, echo=TRUE, results='hide', eval=F}
list=rownames(resDEG[1:25,])
GeneInfo_OnList(list, resDEG, data,"First25genes")
```

```{r GeneInformation2, fig.cap="Heatmap for all experimental condtions and contrasts", echo=FALSE, out.width='80%', fig.align= "center", out.extra='style="display:inline-block;margin:0;padding:0;"'}
knitr::include_graphics("../inst/extdata/DEG_test/GeneListExplore/First25genes/First25genes_Complete_heatmap.png")
```

In this heatmap, a hierarchical clustering in performed on the genes (default clustering of the Heatmap() function of the ComplexHeatmap package). But if you had run ClustAndGO analysis and so created "clust" object, you can also sort the genes by clusters by adding "clust" as a supplementary parameter:

```{r GeneInformation3, echo=TRUE, results='hide', eval=F}
GeneInfo_OnList(list, resDEG, data, "First25genes_WithClust", clust)
```

```{r GeneInformation4, fig.cap="Heatmap for all experimental condtions and contrasts with cluster membership", echo=FALSE, out.width='80%', fig.align= "center", out.extra='style="display:inline-block;margin:0;padding:0;"'}
knitr::include_graphics("../inst/extdata/DEG_test/GeneListExplore/First25genes_WithClust/First25genes_WithClust_Complete_heatmap.png")
```

Finally, you can select the experimental conditions and/or the contrasts you want to appear in the graph (the file created contains "Subset" suffix):
```{r GeneInformation5, echo=TRUE, results='hide', eval=F}
conditionsToDraw = c("AC1", "AC2", "AC3")
contrastToDraw = c("AC1vsAC2","AC1vsAC3","AC2vsAC3")

GeneInfo_OnList(list, resDEG, data,"First25genes_WithClust", clustering=clust, conditions=conditionsToDraw, contrasts=contrastToDraw)
```

```{r GeneInformation6, fig.cap="Heatmap for selected experimental condtions and contrasts with cluster membership", echo=FALSE, out.width='80%', fig.align= "center", out.extra='style="display:inline-block;margin:0;padding:0;"'}
knitr::include_graphics("../inst/extdata/DEG_test/GeneListExplore/First25genes_WithClust/First25genes_WithClust_Subset_heatmap.png")
```
