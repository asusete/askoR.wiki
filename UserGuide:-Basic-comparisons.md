To visually compare your lists of DEGs in a simplistic way, you can create Venn and/or UpSetR plots. Venn diagrams allow you to compare up to 4 lists while Upset allows you to make wider comparisons. However, if you have too many lists to display the graph may be unreadable.<br/><br/>
To display the **Venn diagrams**, you need to specify the type of comparison wanted: **all DEGs, gene expressed "down", gene expressed "up", or gene expressed "up" and "down"** (in the same graph). Next, you must provide a list of the comparisons to display, but for last type of comparison you can provide only two contrasts.<br/><br/>
For **UpSetR graphs**, you need to specify the type of comparison wanted: **all DEGs, gene expressed "up", gene expressed "down" or gene expressed "up" and "down"** (in the same graph). After, there are two methods available: display all contrast and/or display multiples graphs based on list of contrasts.<br/><br/>

## Venn diagram
To display the Venn diagrams, you need to specify the type of comparison wanted ```parameters$VD```:
 - "all"  : Create VennDiagrams for all differentially expressed genes
 - "up"   : Create VennDiagrams for gene expressed UP
 - "down" : Create VennDiagrams for gene expressed DOWN
 - "both" : Create VennDiagrams for gene expressed UP and DOWN (in the same graph)

Next, you must provide a list of the comparisons to display: ```parameters$compaVD```. For exemple :
```r
# this create 1 venn diagram
parameters$compaVD=c("Ctrast1-Ctrast2-Ctrast3") 
# this create 3 venn diagrams
parameters$compaVD=c("Ctrast1-Ctrast2-Ctrast3", 
                     "Ctrast4-Ctrast5-Ctrast6",
                     "Ctrast7-Ctrast8-Ctrast9")
```
Be careful, with the VD="both" you will only have to provide two contrasts. Example:
```r
# this create 1 venn diagram
parameters$compaVD=c("Ctrast1-Ctrast2") 
# this create 3 venn diagrams
parameters$compaVD=c("Ctrast1-Ctrast2", 
                     "Ctrast1-Ctrast3",
                     "Ctrast2-Ctrast3")
```
With our data, we will make 3 Venn diagrams for the different types (all, up and down).
```r
parameters$compaVD = c("AC1vsAC2-AC1vsAC3-AC2vsAC3",
                       "BC1vsBC2-BC1vsBC3-BC2vsBC3",
                       "AC1vsBC1-AC2vsBC2-AC3vsBC3")

# graph type "all"
parameters$VD = "all"
VD(resDEG, parameters, asko_data)

# graph type "up"
parameters$VD = "up"
VD(resDEG, parameters, asko_data)

# graph type "down"
parameters$VD = "down"
VD(resDEG, parameters, asko_data)
```
To use the VD="both" option, we can provide list of two contrasts.
```r
# graph type "both"
parameters$compaVD = c("AC1vsBC1-AC2vsBC2",
                       "AC1vsBC1-AC3vsBC3",
                       "AC2vsBC2-AC3vsBC3")
parameters$VD = "both"
VD(resDEG, parameters, asko_data)
```
All graphs will appear in a folder named **"DEG_test/vennDiagrams/"**. Some example of venn diagrams :<br/><br/>

<img src="https://github.com/asusete/askoR/blob/master/inst/extdata/DEG_test/vennDiagram/AC1vsBC1-AC2vsBC2-AC3vsBC3_all.png" alt="venn1" width="400px"/>
<img src="https://github.com/asusete/askoR/blob/master/inst/extdata/DEG_test/vennDiagram/AC1vsBC1-AC2vsBC2-AC3vsBC3_up.png" alt="venn2" width="400px"/>
<img src="https://github.com/asusete/askoR/blob/master/inst/extdata/DEG_test/vennDiagram/AC1vsBC1-AC2vsBC2-AC3vsBC3_down.png" alt="venn3" width="400px"/>
<img src="https://github.com/asusete/askoR/blob/master/inst/extdata/DEG_test/vennDiagram/AC1vsBC1-AC2vsBC2_mixed.png" alt="venn4" width="400px"/>
<br/><br/>

## Upset graphs
You can display all contrast, you just need to specify the type of comparison wanted ```parameters$upset_basic```:
 - "all"   : Create chart for all differentially expressed genes
 - "up"    : Create chart for gene expressed UP
 - "down"  : Create chart for gene expressed DOWN
 - "mixed" : Create chart for gene expressed UP and DOWN (in the same graph)
 - NULL    : Don't make graphs
You can display multiples graphs based on list of contrast ```parameters$upset_list```, you need to precise the type of comparison ```parameters$upset_type```. Example:
```r
# Precise type of comparison: all, down, up, mixed.
parameters$upset_type = "all"

# Give a list of contrast, for example:
# this create 1 graphs
parameters$upset_list = c("Ctrast1-Ctrast2-Ctrast3")   
# this create 3 graphs
parameters$upset_list = c("Ctrast1-Ctrast2-Ctrast3",  
                          "Ctrast4-Ctrast5-Ctrast6",
                          "Ctrast1-Ctrast2-Ctrast3-Ctrast4-Ctrast5")
```
With our data, we will make several upset charts for the different types (all, up, down and mixed), with all contrast and list of contrast.
```r
parameters$upset_list = c("AC1vsAC2-AC1vsAC3-AC2vsAC3",
                          "BC1vsBC2-BC1vsBC3-BC2vsBC3",
                          "AC1vsBC1-AC2vsBC2-AC3vsBC3")

# graphs type "all"
parameters$upset_basic = "all" # all contrast
parameters$upset_type = "all"  # list of contrast
UpSetGraph(resDEG, data, parameters)

# graphs type "mixed"
parameters$upset_basic = "mixed" # all contrast
parameters$upset_type = "mixed"  # list of contrast
UpSetGraph(resDEG, data, parameters)

# graphs type "up"
parameters$upset_basic = "up" # all contrast
parameters$upset_type = "up"  # list of contrast
UpSetGraph(resDEG, data, parameters)

# graphs type "down"
parameters$upset_basic = "down" # all contrast
parameters$upset_type = "down"  # list of contrast
UpSetGraph(resDEG, data, parameters)
```
Some example of upset graphs (from subset _"AC1vsBC1-AC2vsBC2-AC3vsBC3"_):<br/><br/>
<img src="https://github.com/asusete/askoR/blob/master/inst/extdata/DEG_test/UpSetR_graphs/Subset_upset/DEG_test_UpSetR_AC1vsBC1-AC2vsBC2-AC3vsBC3_allDEG.png" alt="upset1" width="400px"/>
<img src="https://github.com/asusete/askoR/blob/master/inst/extdata/DEG_test/UpSetR_graphs/Subset_upset/DEG_test_UpSetR_AC1vsBC1-AC2vsBC2-AC3vsBC3_upDEG.png" alt="upset2" width="400px"/>
<img src="https://github.com/asusete/askoR/blob/master/inst/extdata/DEG_test/UpSetR_graphs/Subset_upset/DEG_test_UpSetR_AC1vsBC1-AC2vsBC2-AC3vsBC3_downDEG.png" alt="upset3" width="400px"/>
<img src="https://github.com/asusete/askoR/blob/master/inst/extdata/DEG_test/UpSetR_graphs/Subset_upset/DEG_test_UpSetR_AC1vsBC1-AC2vsBC2-AC3vsBC3_mixedDEG.png" alt="upset4" width="400px"/>

Intersections of DEGs lists between contrasts. DEGs lists in each contrast and their size are shown in the horizontal histograms. The lines connected by dots represent the intersection between these lists. The vertical histograms represent the number of DEGs in each intersection. Colors (green/red) represents UP- and DOWN- regulated DEGs.

An **"DEG_test/UpsetGraphs/"** directory will be created with two subdirectories **"DEG_test/UpsetGraphs/Global_upset/"** and **"DEG_test/UpsetGraphs/Subset_upset/"**.<br/><br/>