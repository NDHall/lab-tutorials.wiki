# edgeR Analysis

This is a type of differential expression analysis we routinely do in our lab. This walk through can be 
broken down to in 5 major sections:
1. Data Wrangling: put the data into the correct format for EdgeR
2. Data Loading: Put data into R
3. Quality Control: look at the data set limits on what we will analyze
4. Analysis: Run tests for differtial expression
5. Output Data: Write tables back out for downstream processing

During this walkthrough I will highlight portions of the analysis that you may want to consider as you do your own work in EdgeR. 

---------------------------------------------------------------------------------------------------------
# 1. Data Wrangling

I will present  a couple options here. One will be fairly manual and appropriate for small analyses, the other will be appropriate for any number of samples. We will be working on the command line specifically zsh. 
## Example:
We will be  comparing a control sample `S*.sf` to our treatment or in our case herbicide resistant sample 
`R*.sf`. The counts were produced in `Salmon` and the 4th column is in `TPM`. We will be getting this column out. Also `Salmon` outputs `quant.sf` files these have headers. Not all counting programs will return your data with headers so be mindful of this. 

Let's see what we are working with.
``` ls *sf
```
returns 
```

R11.sf	R12.sf	R14.sf	R2.sf	R4.sf	R5.sf	R6.sf	R8.sf	S11.sf	S13.sf	S15.sf	S17.sf	S18.sf	S19.sf	S20.sf	S3.sf
```
We have 16 total samples 8 R and 8 S. Small enough that we could run a simple cut command which could be written by hand.
 ## Manual

```
paste <(cut -f1 S3.sf) <(cut -f4 S3.sf) <(cut -f4 S11.sf)\
      <(cut -f4 S13.sf) <(cut -f4 S15.sf) <(cut -f4 S17.sf) \
      <(cut -f4 S18.sf) <(cut -f4 S19.sf) <(cut -f4 S20.sf) \
      <(cut -f4 R2.sf) <(cut -f4 R4.sf) <(cut -f4 R5.sf) \
      <(cut -f4 R6.sf) <(cut -f4 R8.sf) <(cut -f4 R11.sf) \
      <(cut -f4 R12.sf) <(cut -f4 R14.sf) > count_table
```
I like several things about this. First you will always know exactly what you did. It gives you a chance 
to look at each of your files. Once you execute this command you will need to modify headers, using `vim`, `nano`, `excel`, `emacs`, `gedit` or your favorite text/document editor. Again, a chance to look at your data and make sure you did not make a mistake.


## Semi-automated

We can produce this same command using a `printf` then cut and paste it back into our command line prompt.
command
```
printf "\n paste "; for x in S*sf R*sf ; do printf "<( cut -f4 ${x}) " ; done ; echo; echo 
```
output 
```
paste <( cut -f4 S11.sf) <( cut -f4 S13.sf) <( cut -f4 S15.sf) <( cut -f4 S17.sf) <( cut -f4 S18.sf) <( cut -f4 S19.sf) <( cut -f4 S20.sf) <( cut -f4 S3.sf) <( cut -f4 R11.sf) <( cut -f4 R12.sf) <( cut -f4 R14.sf) <( cut -f4 R2.sf) <( cut -f4 R4.sf) <( cut -f4 R5.sf) <( cut -f4 R6.sf) <( cut -f4 R8.sf) 
```
That gets all the columns together what if also want to get a string that we can cut and paste into our 
`count_table` as headers

```
printf "$( echo GeneID)" ; for x in S*sf R*sf ; do printf "\t$( echo ${x} | sed 's/.sf//' )" ; done ; echo; echo  

``` 
output
```
GeneID	S11	S13	S15	S17	S18	S19	S20	S3	R11	R12	R14	R2	R4	R5	R6	R8
```
Notice that the output and file names are in the same order. This is because the terminal applies the same rules for iterating over files in both cases. So we can trust that our output headers match the output columns.

## Automated
I am going to provide a for do done loop that will produce properly labeled file. We are not going to break this down. It is is just an example of something you could do. 

```
count=0 ; for x in S*sf R*sf
  stem=$( echo ${x} | sed 's/.sf//' )
  if [ $count -eq 0 ]
  then
  cut -f1 ${x} |tail -n +2  > count_table
  cut -f1 ${x} head -n 1 >headers
  count=$(( $count + 1 ))
  fi
  paste count_table $( tail +2 ${x} | cut -f4 ) >tmp
  mv tmp count_table
  paste headers $( echo ${stem} ) >htmp
  mv htmp headers
done && \
cat headers count_table > tmp  &&\
mv tmp count_table 

```

This seems like a a lot of code of a fairly straightforward process. It is also not terribly elegant. So why do it? The reason I write out code loops like this is so that I am sure that everything is uniform. If I have to rename 40 columns in spreadsheet, what are the odds that I will lose my place or introduce a typo? My personal answer is I would rather spend 15 minutes on coding it instead of 30 minutes typing it in by hand only to discover that I made a mistake. Though, everyone has their own preferences.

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
x <- read.table("count_table.txt", header = TRUE, row.names = "GeneID")
```

* Design your experiment, assign columns to groups.  Replicates all get the same number.  Group 1 is always the negative control/what other groups are compared to
```
group <- factor(c(1,1,1,1,1,1,1,1,2,2,2,2,2,2,2,2))
y <- DGEList(counts = x,group = group)
```
* view your construct
```
y$samples
```
--------------------------------------------------------------------------------------------------------
# 3. Quality Control
Counts are in 







 