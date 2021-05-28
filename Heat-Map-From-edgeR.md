# Introduction

Visualization can be challenging when running multi-factorial differential expression experiments. Heatmaps offer a sensible way to cluster a set of select genes by their response across all treats, and identify the presence or absence of interesting patterns in your analysis. 


# Data Prep

I will document data prep two ways. First, I will provide instructions for working with the data in Excel or your favorite spreadsheet, and I will provide a series of shell commands that will produce the same result. 

## Get the counts
### Spreadsheet
     There are couple options we can use here. You could do it by eye reading and searching your data that you have opened in your spreadsheet
     or you can use forumula `=VLOOKUP()`. Here is a link to a video introduction to [VLOOKUP](https://www.youtube.com/watch?v=OoNEoSARCh4)