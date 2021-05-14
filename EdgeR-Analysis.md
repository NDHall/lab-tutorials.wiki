# edgeR Analysis

This is a type of differential expression analysis we routinely do in our lab. This walk through can be 
broken down to in 5 major sections:
1. Data Wrangling: put the data into the correct format for EdgeR
2. Data Loading: Put data into R
3. Quality Control: look at the data set limits on what we will analyze
4. Analysis: Run tests for differential expression
5. Output Data: Write tables back out for downstream processing

During this walkthrough I will highlight portions of the analysis that you may want to consider as you do your own work in EdgeR. 

---------------------------------------------------------------------------------------------------------
# 1. Data Wrangling

I will present  a couple options here. One will be fairly manual and appropriate for small analyses, the other will be appropriate for any number of samples. We will be working on the command line specifically zsh. 
## Example:
We will be  comparing a control sample `S*.sf` to our treatment or in our case herbicide resistant sample 
`R*.sf`. The counts were produced in `Salmon` and the 4th column is in `TPM` and the 5th column is `Estimated Counts`. We will be using the 5th column. Also `Salmon` outputs `quant.sf` files these have headers. Not all counting programs will return your data with headers so be mindful of this. 
>Note that normalization in edgeR is model-based, and the original read counts are not themselves transformed. This means that users **should not transform the read counts in any way**
before inputing them to edgeR. For example, users should not enter RPKM or FPKM values to edgeR in place of read counts. Such quantities will prevent edgeR from correctly
estimating the mean-variance relationship in the data, which is a crucial to the statistical
strategies underlying edgeR. Similarly, users should not add artificial values to the counts
before inputing them to edgeR.
edgeR is not designed to work with estimated expression levels, for example as might be
output by Cufflinks. edgeR can work with expected counts as output by RSEM, but raw
counts are still preferred. [edgeR User's Guide Section 2.8.6](https://bioconductor.org/packages/release/bioc/vignettes/edgeR/inst/doc/edgeRUsersGuide.pdf)

Let's see what we are working with.
``` ls *sf
```
Returns: 
```

R11.sf	R12.sf	R14.sf	R2.sf	R4.sf	R5.sf	R6.sf	R8.sf	S11.sf	S13.sf	S15.sf	S17.sf	S18.sf	S19.sf	S20.sf	S3.sf
```
We have 16 total samples 8 R and 8 S. Small enough that we could run a simple cut command which could be written by hand.
 ## Manual

```
paste <(cut -f1 S3.sf) <(cut -f5 S3.sf) <(cut -f5 S11.sf)\
      <(cut -f5 S13.sf) <(cut -f5 S15.sf) <(cut -f5 S17.sf) \
      <(cut -f5 S18.sf) <(cut -f5 S19.sf) <(cut -f5 S20.sf) \
      <(cut -f5 R2.sf) <(cut -f5 R4.sf) <(cut -f5 R5.sf) \
      <(cut -f5 R6.sf) <(cut -f5 R8.sf) <(cut -f5 R11.sf) \
      <(cut -f5 R12.sf) <(cut -f5 R14.sf) > count_table
```
I like several things about this. First you will always know exactly what you did. It gives you a chance 
to look at each of your files. Once you execute this command you will need to modify headers, using `vim`, `nano`, `excel`, `emacs`, `gedit` or your favorite text/document editor. Again, a chance to look at your data and make sure you did not make a mistake.


## Semi-automated

We can produce this same command using a `printf` then cut and paste it back into our command line prompt.
command
```
printf "\n paste "; for x in S*sf R*sf ; do printf "<( cut -f5 ${x}) " ; done ; printf " >count_table ; echo 
```
Output: 
```
 paste <( cut -f5 S11.sf) <( cut -f5 S13.sf) <( cut -f5 S15.sf) <( cut -f5 S17.sf) <( cut -f5 S18.sf) <( cut -f5 S19.sf) <( cut -f5 S20.sf) <( cut -f5 S3.sf) <( cut -f5 R11.sf) <( cut -f5 R12.sf) <( cut -f5 R14.sf) <( cut -f5 R2.sf) <( cut -f5 R4.sf) <( cut -f5 R5.sf) <( cut -f5 R6.sf) <( cut -f5 R8.sf)  >count_table
```
That gets all the columns together what if also want to get a string that we can cut and paste into our 
`count_table` as headers

```
printf for x in S*sf R*sf ; do printf "\t$( echo ${x} | sed 's/.sf//' )" ; done ; echo ;echo

``` 
Output:
```
S11	S13	S15	S17	S18	S19	S20	S3	R11	R12	R14	R2	R4	R5	R6	R8
```
Notice that the output and file names are in the same order. This is because the terminal applies the same rules for iterating over files in both cases. So we can trust that our output headers match the output columns. We can paste those together now. After some work in your text editor output should look something like this.
```
S11     S13     S15     S17     S18     S19     S20     S3      R11     R12     R14     R2      R4      R5      R6      R8
0.000   0.000   1.000   0.000   0.000   0.000   1.000   0.000   0.000   0.000   0.000   0.000   0.000   0.000   0.000   0.000
0.000   0.000   0.000   0.000   0.000   0.000   0.000   0.000   0.000   0.000   0.000   0.000   0.000   0.000   0.000   0.000
0.000   0.000   0.000   0.000   0.000   0.000   0.000   0.000   0.000   0.000   0.000   0.000   0.000   0.000   0.000   0.000
0.000   0.000   0.000   0.000   0.000   0.000   0.000   0.000   0.000   0.000   0.000   0.000   0.000   0.000   0.000   0.000
0.000   0.000   0.000   0.000   0.000   0.000   0.000   181.629 2.082   10.117  0.000   8.394   0.000   17.396  12.713  0.000
0.000   0.000   0.000   0.000   0.000   0.000   0.000   0.000   0.000   0.000   0.000   0.000   0.000   0.000   0.000   0.000
0.000   0.000   0.000   0.000   0.000   0.000   0.000   0.000   0.000   0.000   0.000   0.000   0.000   0.000   0.000   0.000
0.000   0.000   0.000   0.000   0.000   0.000   0.000   224.976 339.387 179.808 0.000   256.519 205.027 285.967 269.753 237.322
0.000   0.000   0.000   0.000   0.000   0.000   0.000   0.000   0.000   0.000   0.000   0.000   2.103   2.034   3.123   0.000
0.000   0.000   0.000   0.000   0.000   0.000   0.000   0.000   0.000   0.000   0.000   0.000   0.000   0.000   0.000   0.000
0.000   0.000   0.000   0.000   0.000   0.000   0.000   0.000   0.000   0.000   0.000   0.000   0.000   0.000   0.000   1.805
3.000   8.644   4.898   2.000   4.507   2.802   2.848   5.000   5.728   5.999   1.000   1.000   5.135   1.249   2.474   6.653
0.000   0.000   3.000   0.000   0.000   0.000   0.000   0.000   1.188   0.000   3.000   0.000   0.000   0.000   0.000   1.000
```
Now we need to add first column 
```
paste ( cut -f1 S11.sf ) count_table >final_count_table  
```
One more trip to the text editor to modify the name so that `final_count_table` looks like this
```
GeneID  S11     S13     S15     S17     S18     S19     S20     S3      R11     R12     R14     R2      R4      R5      R6      R8
Eindica.UnT043714.1     0.000   0.000   1.000   0.000   0.000   0.000   1.000   0.000   0.000   0.000   0.000   0.000   0.000   0.000   0.000   0.000
Eindica.UnT043715.1     0.000   0.000   0.000   0.000   0.000   0.000   0.000   0.000   0.000   0.000   0.000   0.000   0.000   0.000   0.000   0.000
Eindica.UnT043662.1     0.000   0.000   0.000   0.000   0.000   0.000   0.000   0.000   0.000   0.000   0.000   0.000   0.000   0.000   0.000   0.000
Eindica.UnT043661.1     0.000   0.000   0.000   0.000   0.000   0.000   0.000   0.000   0.000   0.000   0.000   0.000   0.000   0.000   0.000   0.000
Eindica.UnT043658.1 ...
```
---------------------------------------------------------------------------------------------------------
# 2. Loading the Data into R

We are now off the command line and working in R. You could this R studio or similar. If you really want to you can do this from the command line as well, though this method is not quite as nice as using an IDE like R studio. Now once in R...
## Set up your environment
* set your working directory, where all your datasets are store
```
setwd("~/data/e_indica_rnaseq/")
```
* load edgeR

```
library(edgeR)
```
* Read in your count table.  Make sure you label the first column the same as defined in 
`row.names = `. In this case we have the first column to be `"GeneID"` before starting the program.
```
x <- read.table("final_count_table", header = TRUE, row.names = "GeneID")
```

* Design your experiment, assign columns to groups.  Replicates all get the same number.  Group 1 is always the negative control/what other groups are compared to
```
group <- factor(c(1,1,1,1,1,1,1,1,2,2,2,2,2,2,2,2))
y <- DGEList(counts = x,group = group)
```
* view your list of samples
```
y$samples
```
--------------------------------------------------------------------------------------------------------
# 3. Quality Control
Counts are in now we need normalize them and look at quality control. edgeR is designed to handle counts. There are good reasons to start with counts detailed by a paper by [Zhao et al. 2020](https://rnajournal.cshlp.org/content/early/2020/04/13/rna.074922.120.full.pdf) and a blog post by [Lior Pachter](https://liorpachter.wordpress.com/2017/08/02/how-not-to-perform-a-differential-expression-analysis-or-science/). Both sources are worth reading through. 

## Filter out genes with relatively low expression

```
keep <- filterByExpr(y)
```
`filterByExpr()` adjusts counts to be `cpm` or counts per million, before it filters. See the documentation:
>More precisely, the filtering keeps genes that have count-per-million (CPM) above k in n samples, where k is determined by min.count and by the sample library sizes and n is determined by the design matrix.
```
summary(keep)
```
Summary output: Those entries with `FALSE` are kept while `TRUE are excluded.
```
   Mode   FALSE    TRUE 
logical   34538   20704 
```
```
table(keep)
``` 
Table output
```
keep
FALSE  TRUE 
34538 20704 
``` 
* Remake your DGE with filtered gene list
```
y <- y[keep, , keep.lib.sizes=FALSE]
y$samples
```
## Normalize and Recalculate
* Normalize your data, correct for library size, and to account for highly-expressed genes overwhelming data from lower-expressed genes
```
y <- calcNormFactors(y)
y$samples

```
Normalization here is to control for the effect a small number of highly expressed genes can have on the differential expression calculation. 

>The calcNormFactors function normalizes the library sizes by finding a set of scaling factors
for the library sizes that minimizes the log-fold changes between the samples for most genes.
The default method for computing these scale factors uses a trimmed mean of M-values
(TMM) between each pair of samples. [edgeR User's Guide Section 2.8.3](https://bioconductor.org/packages/release/bioc/vignettes/edgeR/inst/doc/edgeRUsersGuide.pdf)

## Define Model 
* Put data into a matrix
```
design <- model.matrix(~group, data = y$samples)
```
* estimate dispersion with "robustification" against potential outlier genes, report the dispersion 
(this takes some computation time), and plot
* dispersion  `groups` should cluster in a MDS/PC plot if their is significant differences in your groups


## Estimate Dispersion
For a single factor experiment.

```
y <- estimateDisp(y, design, robust = TRUE)
y$common.dispersion
```
>edgeR uses the quantile-adjusted conditional maximum likelihood (qCML) method for experiments with single factor. 
Note: That if we are working with more than one state, we need to adjust how we estimate dispersion.
>However, the qCML method is only applicable on datasets with a single factor design since it
fails to take into account the effects from multiple factors in a more complicated experiment.
When an experiment has more than one factor involved, we need to seek a new way of
estimating dispersions [edgeR User's Guide Section 2.10.1](https://bioconductor.org/packages/release/bioc/vignettes/edgeR/inst/doc/edgeRUsersGuide.pdf)


In the case of estimating dispersion for more complex consider using a `glm` model see edgeR User User's Guide Section 2.11.
Here we are using a glm. We are using a `glm` approach that should also work for our simple comparison.
 
* Perform quasi-likelihood F-tests and plot QL dispersion, again with "robustification"
```
fit <- glmQLFit(y, design, robust=TRUE)
```
* Plot your data dispersion and MDS
```
plotQLDisp(fit)
```
![plotQLDisp output](https://github.com/NDHall/lab-tutorials/blob/main/images/edgeR_Analysis/RplotQMeanDev.png)
Shows relationship of raw and adjusted data to predicted values.
```
plotMDS(y)
```
![plotMDS output](https://github.com/NDHall/lab-tutorials/blob/main/images/edgeR_Analysis/RplotLeadingLogFCdim.png)
Show the clustering of the reads. It is evident the the `S3` sample is not a good fit. We could potentially, exclude this sample, or investigate why. For this example, I happen to know that it was collected under different conditions.  

 ### Detailed Description from `help("plotMDS")`
>This function uses multidimensional scaling (MDS) to produce a principal coordinate (PCoA) or principal component (PCA) plot showing the relationships between the expression profiles represented by the columns of x. If `gene.selection = "common"`, or if the top is equal to or greater than the number of rows of x, then a PCA plot is constructed from the top genes with largest standard deviations across the samples.
>
>If `gene.section = "pairwise"` and top is less than `nrow(x)` then a PCoA plot is produced and distances on the plot represent the leading log2-fold-changes. The leading log-fold-change between a pair of samples is defined as the root-mean-square average of the top largest log2-fold-changes between those two samples. The PCA and PCoA plots produced by `gene.selection="common"` and `gene.selection="pairwise"`, respectively, use similar distance measures but the PCA plot uses the same genes throughout whereas the PCoA plot potentially selects different genes to distinguish each pair of samples. The pairwise choice is the default. It potentially gives better resolution than a PCA plot if different molecular pathways are relevant for distinguishing different pairs of samples.

-----------------------------------------------------------------------------------------------------------------------------------

# 4. Analysis: Run tests for differential expression
```
qlf.groupB.v.groupA <- glmQLFTest(fit, coef=2)
```



# 5. Output Data: Write tables back out for downstream processing

Write your DEG 
```
tablewrite.table(qlf.groupB.v.groupA$table, "e.ind.RvsS.txt")
 ```