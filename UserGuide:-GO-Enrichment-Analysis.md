We uses the GOs annotations file to perform enrichment analysis on differentially expressed gene. For this, you define :
 - ```parameters$GO_threshold``` &nbsp;the significant threshold used to filter p-values
 - ```parameters$GO_max_top_terms``` &nbsp;the maximum number of GO terms plot
 - ```parameters$GO_min_num_genes``` &nbsp;the minimum number of genes for each GO terms
 - ```parameters$GO``` &nbsp;gene set chosen for analysis 'up', 'down', 'both' (up+down)
 - ```parameters$GO_algo``` &nbsp;algorithms for runTest function ("classic", "elim", "weight", "weight01", "lea", "parentchild")
 - ```parameters$GO_stats``` &nbsp;statistical tests for runTest function ("fisher", "ks", "t", "globaltest", "sum", "ks.ties")
 - ```parameters$Ratio_threshold``` &nbsp;the min ratio for display GO in graph

After that, we can run Go enrichment analysis:
```r
# Parameters
parameters$GO_threshold = 0.05
parameters$GO_max_top_terms = 10
parameters$GO_min_num_genes = 10
parameters$GO = "both"
parameters$GO_algo = "weight01"
parameters$GO_stats = "fisher"
parameters$Ratio_threshold = 1

# run analysis
GOenrichment(resDEG, data, parameters)
```
An **"DEG_test/GO_images/"** directory will be created with all GO images and tables of statistics.<br/>
Example of graph:<br/><br/>

<img src="https://github.com/asusete/askoR/blob/master/inst/extdata/DEG_test/GO_images/AC1vsBC1_Pvalue_BUBBLESgraph.png" alt="go1" width="400px"/>
<img src="https://github.com/asusete/askoR/blob/master/inst/extdata/DEG_test/GO_images/AC1vsBC1_Ratio_BUBBLESgraph.png" alt="go2" width="400px"/>

<br/><br/>Example of one statistical table:
GO.ID      | Term                | Annotated | Significant | Expected | statisticTest | Ratio        | GO_cat |
-----------|---------------------|-----------|-------------|----------|---------------|--------------|--------|
GO:0003735 | structural const... |       135 |          36 |    10.81 |       4.6e-11 | 3.3302497687 | MF     |
GO:0000155 | phosphorelay sen... |        22 |           7 |     1.76 |        0.0012 | 3.9772727272 | MF     |
GO:0003729 | mRNA binding        |        13 |           5 |     1.04 |        0.0024 | 4.8076923076 | MF     |
GO:0036094 | small molecule b... |      1327 |         105 |   106.24 |        0.0038 | 0.9883283132 | MF     |
... |

<br/><br/>Explications of some columns:
 - **Annotated:** number of genes in your genome are annotated with the GO-term.
 - **Significant:** number of genes belonging to your input which are annotated with the GO-term.
 - **Expected:** show an estimate of the number of genes a node of size Annotated would have if the significant genes were to be randomly selected from the gene universe.
 - **statisticTest:** result of fisher test
