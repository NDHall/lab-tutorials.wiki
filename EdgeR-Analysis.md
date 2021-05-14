# EdgeR Analysis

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
`R*.sf`.

Let's see what we are working with.
``` ls *sf
```
returns 
```

R11.sf	R12.sf	R14.sf	R2.sf	R4.sf	R5.sf	R6.sf	R8.sf	S11.sf	S13.sf	S15.sf	S17.sf	S18.sf	S19.sf	S20.sf	S3.sf
```
We have 16 total samples 8 R and 8 S. Small enough that we could run a simple cut command could be written by hand.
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

## Automated
I am going to provide a for do done loop that will produce properly labeled file.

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

Th
is s





 