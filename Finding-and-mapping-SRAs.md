# Introduction

As researchers we often need to download publicly available datasets and use them in our own research. The Sequence Read Archive or [SRA](https://www.ncbi.nlm.nih.gov/sra) is a publicly accessible repository of genomic data. In this tutorial I will demonstrate how to identify a dataset on the SRA and how to use [hisat2](http://daehwankimlab.github.io/hisat2/) to map it. 

# Identification of a Target Dataset

There are multiple effective ways to search the SRA, I am going to demonstrate how to do it starting from the [NCBI Taxonomy](https://www.ncbi.nlm.nih.gov/taxonomy/) page. 

* Begin by entering your organism of interest
![Species Page](https://github.com/NDHall/lab-tutorials/blob/main/images/hisat2_sra_tutorial/Ecor_tax_search.png)



* Navigate to the species page and select SRA Experiments from the Entrez records
![Image of NCBI Taxonomy Search for Eleusine coracana](https://github.com/NDHall/lab-tutorials/blob/main/images/hisat2_sra_tutorial/Ecor_tax_page.png)

* Select `Send results to Run selector` at the top of the screen
![Selection of run selector](https://github.com/NDHall/lab-tutorials/blob/main/images/hisat2_sra_tutorial/select_run_selector.png)

* Select Runs that match your criteria. You can use Facets from the `Filters List`, or just check boxes in the `Found Items` results and download results as an `Accession List`
![get list of accessions](https://github.com/NDHall/lab-tutorials/blob/main/images/hisat2_sra_tutorial/run_selector.png)

* Now use the SRA Accessions to build your hisat2 mapping. Below is a template of a script for running an SRA mapping job on a Torque queue. You may need to play with mapping flags. It is worth it to read through the [hisat2 manual](http://daehwankimlab.github.io/hisat2/manual/) or help screen.

```
## -l flag tells the queue how many processors to give to the job. 
##    Here we are telling it we want 1 Node and on that node we want 40 processors.
##    If you are on an HPCC with multiple nodes you can play around with the number of nodes.
#PBS -l nodes=1:ppn=40 
##
## -d directory the script will execute in  
#PBS -d ~/data/my_awesome_project/mapping_results
##
## -n gives the name of the job
#PBS -n myCorCanMap

module load HISAT2

hisat2 -x <hisat2 index> \
       --threads 40 \ 
       -S Ecor_ERR2040788.sam \
       --sra-acc ERR2040788

``` 

# What if I don't have a `hisat2` index

For those in our lab, most of the time you will be working on pre-made hisat2 indices. If you have to make your own `hisat2` index 
never fear, it is really straight forward.

* move to the directory you want to create the index in 

`cd ~/data/my_awesome_project/mapping_results`


* make sure you have access to `hisat2-build` here we will use the following command `module load HISAT2`

* now make the index `hisat2-build <PATH to input genome> <output name>`




 
