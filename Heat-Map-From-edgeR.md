# Introduction

Visualization can be challenging when running multi-factorial differential expression experiments. Heatmaps offer a sensible way to cluster a set of select genes by their response across all treats, and identify the presence or absence of interesting patterns in your analysis. 


# Data Prep in Spreadsheet

There are couple options we can use here. You could do it by eye reading and searching your data that you have opened in your spreadsheet
or you can use the  `=VLOOKUP()` formula. I have seen this performed on genome scale datasets, so it most cases it can server our purposes. Here is a link to a video introduction [=VLOOKUP()](https://www.youtube-nocookie.com/embed/OoNEoSARCh4).  It is insanely useful, if  you haven't used it yet, I suggest taking a moment and working with it. 

Once you have all your gene values together, look over the list of genes and filter them based on a sensible set of criteria. It's important that you record your criteria, so they can be reported when publish results! make gene list that only has log fold change (lfc) for my three comparisons for all significantly DE genes expressed in all 7 comparisons, then read it into `R`.

---------------------------------------------------------------------------
# In R

## Control Your Environment
Turn on debugging mode
```
options(error = recover) #You can probably get away without this but just to be safe we will leave it on.
```
remove any data that R loaded from your last session. 
```
rm(list=ls())
```
Set your working directory. Optional but setting your working directory close to your data means fewer very long path names in your history
```
setwd("~/Desktop/MyAwesomeProject") 
```
Load the needed libraries.  You may have to install these, I had to install several as they are not default packages in most R distributions.

```
library(pheatmap)
library(magrittr)
library(viridis)
library(dendsort)
library(RColorBrewer)
```

## Load Data
When loading the data, 
*  `header = TRUE` indicates we have labeled our data in the first row.
* `stringsAsFactors = FALSE` This is to avoid reading in numbers as strings. We want numbers to have numeric properties when read into our matrix
* `sep = "\t"` tells `R` which character delimits columns
* `row.names = "GeneID"` is a the name in column that contains the gene ids.
```
genelist <- read.delim("stress_counts.txt",
                       header = TRUE,
                       stringsAsFactors = FALSE,
                       sep = "\t",
                       row.names = "GeneID") %>%
  as.matrix()
```
 

## Normalize data by calculating z score.
Something to note here, is that if all samples are over-expressed or under-expressed to the same degree for a gene they will get a score of ~ 0. So there are instances when this type of normalization can hide a signal you may be looking for. I highly suggest looking at your data before and after this process!


## Define function for Z score calculation

```
cal_z_score <- function(x){
   (x-mean(x)) / sd(x)
}
```
### Apply this function to the data matrix

```
genelist_norm <- t(apply(genelist, 1, cal_z_score))
```
## Cluster by response similarity. (Optional)
Here we are using Hierarchical Clustering over a couple steps primarily using `hclust`
> Hierarchical cluster analysis on a set of dissimilarities and methods for analyzing it. (R Help)
###Details:
>This function performs a hierarchical cluster analysis using a set of dissimilarities for the n objects being clustered. Initially, each object is assigned to its own cluster and then the algorithm proceeds iteratively, at each stage joining the two most similar clusters, continuing until there is just a single cluster. At each stage distances between clusters are recomputed by the Lance–Williams dissimilarity update formula according to the particular clustering method being used. (R Help, More details there)

```
hc <- hclust(dist(genelist_norm))
```
Sort according to clustering with `dendsort`
>dendsort sorts a dendrogram object which is typically a result of hierarchical clustering (hclust). The subtrees in the resulting dendrogram are sorted based on the average distance of subtrees at every merging point. The tighter cluster, in other words the cluster with smaller average distance, is placed on the left side of branch. When a leaf merge with a cluster, the leaf is placed on the right side. (R Help)

```
genelist_sorted <- dendsort(hc, type = "min")
```
## Repeat with Columns

```
cols_cluster <- hclust(dist(t(genelist_norm)))
sort_hclust <- function(...) as.hclust(dendsort(as.dendrogram(...), type = "min"))
cols_cluster <- sort_hclust(cols_cluster)

```
## Plot Heatmap 

I will highlight some of the less obvious options, that I had to look into. 

* `color` vector of colors used in heatmap in this case `magma` is a vector colors from `viridis`  which is designed with consideration for color blindness. 
>Use the color scales in this package to make plots that are pretty, better represent your data, easier to read by those with colorblindness, and print well in gray scale. (From viridis R Help)
It is much easier to use this package then to try and design your own palette. 

* `cutree_rows`	
>number of clusters the rows are divided into, based on the hierarchical clustering (using cutree), if rows are not clustered, the argument is ignored (R help)


* `cutree_cols`	
>similar to cutree_rows, but for columns (R help)

```
pheatmap(genelist_norm, \
         color = magma(299), \
         cluster_rows = genelist_sorted, \
         cluster_cols = cols_cluster, \
         show_rownames = FALSE, \
         cutree_rows = 4, \
         gaps_col = c(3,6,9,12))
```
### Example Output
Here we some hypothetical family of genes in plants responding to a series of experimental stressors.
![hypothetical stresses for plant genes](https://github.com/NDHall/lab-tutorials/blob/main/images/pheatmap/DeResponseToStressors.png)
 

## Output the sorted gene list in sorted heatmap order
```
out <- pheatmap(genelist_norm, 
		cluster_rows = genelist_sorted,
                show_rownames = TRUE,
                cluster_cols = FALSE)
ordered.rownames <- rownames(genelist_norm[out$tree_row[["order"]],])
write.table(ordered.rownames, "ordered.rownames.txt", sep="\t")
```