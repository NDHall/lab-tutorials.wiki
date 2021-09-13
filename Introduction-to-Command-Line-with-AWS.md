# Motivation

As Biologists it is common to come across a published genome, and even some functional analysis. Here I outline how command line tools 
`egrep`, `awk`, `cut`, and `samtools` can help you generate a list of proteins based on the output of functional annotation program `iprscan`.

During this walk through you will also learn how, how to access an EC2 instance using AWS service workbench, and navigate the file structure.


# Accessing Service Workbench.

1. Login to your account.
2. Create an SSH key.
3. Download the SSH key to a secure directory.
3. `chmod 600  <SSH key>`  If this is not done, AWS will reject your key because it is not secure.
4. Click the connection button.
5. Choose the machine to which you will connect.
6. Click the connection button.
7. Copy the link connect. 
8. Make sure you are in the same directory as your SSH key and paste the link into your terminal window.


# Navigating the EC2 Instance

Let's start by looking around.
```
(base) [ec2-user@ip-10-0-7-145 ~]$ pwd
/home/ec2-user
```
Notice first the command prompt has a section called `(base)` this tells us that `conda` is installed and activated. `conda` is a very useful way to manage program installation, particularly for bioinformatics software. We don't have time to work through `conda` here but keep it in mind as you attack new projects in the future. 

Next, the prompt gives us our username `ec2-user` and the machine name `ip-10-0-7-145`

Finally I entered `pwd` which stands for _print working directory_ and the diretory we are in is `/home/ec2-user`



For this tutorial we will be using public data mounted to our instance as part of a storage device called and S3 bucket this is happening behind the scenes. The important detail is that you can not read or write into the s3 bucket as it is currently configures. 


# Set Up

We are now going to create a directory and copy data into it.

First, list out the contents of the directory.
```
$ ls
miniconda3  studies

```

Second, make a new directory

```
$ mkdir results

$ cd results

$ mkdir iprscan

$ cd iprscan

$ pwd
/home/ec2-user/results/iprscan

```

Third, copy the results of a previous InterProscan run to our current working directory. For this we will use a relative path that goes through our home directory.

```
$ cp ~/studies/ipr-select/Erigeron_canadensis.iprscan.tsv  ./
```

* `cp` is the copy command

* ` ~/` is shorthand for ${HOME} or the home directory. Home is where your stuff is. You can see where your home is at any time by typing * * `echo ${HOME}` into the terminal.

* `~/studies/ipr-select/Erigeron_canadensis.iprscan.tsv` path to file we want to copy


* `./` this is the designator for the current directory. We are telling `cp` to put the file `Erigeron_canadensis.iprscan.tsv` in the current directory without renaming it. We could rename it if we wanted. Also, something worth noting is that `cp` is a destructive command it will overwrite a file named `Erigeron_canadensis.iprscan.tsv` if it is in the current directory. `mv` for move functions similarly except the file is moved instead of copied. 

below I have listed out the directory showing all the hidden files. There are Permissions in the first column. By modifying permission we can ensure no one overwrites files.
* `d` is for directory
* `r` is for read 
* `w` is for write
* `x` is for execute as in run this program. Directories are files and do have executable properties in unix systems.

 
```
$ ls -al 
total 87460
drwxrwxr-x 2 ec2-user ec2-user       45 Sep 13 20:58 .
drwxrwxr-x 3 ec2-user ec2-user       21 Sep 13 20:52 ..
-rw-r--r-- 1 ec2-user ec2-user 89557261 Sep 13 20:58 Erigeron_canadensis.iprscan.tsv
```

If we look at `-rw-r--r-- 1 ec2-user ec2-user 89557261 Sep 13 20:58 Erigeron_canadensis.iprscan.tsv` the permissions sections the first three characters after the `d` column tells what the owner of the file can do with the file. Specifically it tells us that it is not a the user can read and write this file.

The next column `ec2-user` indicates the owner of the file. In this case it us. 

The third column with a value of 'ec2-user` names the `group` the user is in. The fourth column gives us the size `89557261`, The fifth column gives us the date it was created `Sep 13 20:58`. The sixth column provides the file name. 


# Getting Protein Names Associated With Terms

![interpro scan screen shot cytochrome P450](https://github.com/NDHall/lab-tutorials/blob/main/images/introduction_cli/interpro_slide.jpg)


For this section we will be using the interpro Accession:IPR036396 for the Cytochrome p450  superfamily, and we will be searching for it in the output provided by `iprscan5 v82`. Documentation on the details of the file format can be found  [here](https://www.ebi.ac.uk/seqdb/confluence/display/JDSAT/Protein+Functional+Analysis+Output+Examples#ProteinFunctionalAnalysisOutputExamples-IPR_TSV_p). What we need to know for this excerise is that 1.) protein names occur more than once. 2.) The protein name will occur in the first column, and the interpro accession will occur the 12th column. So we will begin building our command below to extract all proteins that have been annotated as being in the Cyp450 super-family.
## Finding with `egrep`
* Start with ` egrep 'IPR036396' Erigeron_canadensis.iprscan.tsv` You should see the term highlighted in red. You can let your eyes drift over the output and look at what has been returned. You will no doubt begin to recognize some biological terms.  

* Next try this command ` egrep 'iPR036396' Erigeron_canadensis.iprscan.tsv` . What happened? `egrep` is a very powerful program and part of that power is that it makes very precise matches. Default `egrep` is case sensitive. To get around this try `egrep -i 'iPR036396' Erigeron_canadensis.iprscan.tsv`. The `-i` flag makes it case insensitive. 






