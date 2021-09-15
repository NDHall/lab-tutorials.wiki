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

The third column with a value of `ec2-user` names the `group` the user is in. The fourth column gives us the size `89557261`, The fifth column gives us the date it was created `Sep 13 20:58`. The sixth column provides the file name. 


# Getting Protein Names Associated With Terms

![interpro scan screen shot cytochrome P450](https://github.com/NDHall/lab-tutorials/blob/main/images/introduction_cli/interpro_slide.jpg)


For this section we will be using the interpro Accession:IPR036396 for the Cytochrome p450  superfamily, and we will be searching for it in the output provided by `iprscan5 v82`. Documentation on the details of the file format can be found  [here](https://www.ebi.ac.uk/seqdb/confluence/display/JDSAT/Protein+Functional+Analysis+Output+Examples#ProteinFunctionalAnalysisOutputExamples-IPR_TSV_p). What we need to know for this excerise is that 1.) protein names occur more than once. 2.) The protein name will occur in the first column, and the interpro accession will occur the 12th column. So we will begin building our command below to extract all proteins that have been annotated as being in the Cyp450 super-family.
## Finding with `egrep`
* Start with ` egrep 'IPR036396' Erigeron_canadensis.iprscan.tsv` You should see the term highlighted in red. You can let your eyes drift over the output and look at what has been returned. You will no doubt begin to recognize some biological terms.  

* Next try this command ` egrep 'iPR036396' Erigeron_canadensis.iprscan.tsv` . What happened? `egrep` is a very powerful program and part of that power is that it makes very precise matches. Default `egrep` is case sensitive. To get around this try `egrep -i 'iPR036396' Erigeron_canadensis.iprscan.tsv`. The `-i` flag makes it case insensitive. 

## Counting with `egrep`

`egrep` has a `-c` flag that counts the number of lines on which a match occurs. This is different from the number of matches in a file.

for example let's try this code. You can copy and paste the code below into your terminal

```
nano tmp.file
```
You just opened a lightweight text editor.
Paste the words below into the text editor.
```
hello hello hello
helloworld
worldhello ollehdlrow
he head heard hello held 
hi 
hello
```
Now press CTRL+o to save and CTRL+x to exit.

`cat tmp.file` will verify that you were successful it will print the contents of the file to standard out or stdout.

## Excercises with `tmp.file`

* How do the following commands work with the file?
`egrep  'hello' tmp.file` compared to `egrep -c 'hello' tmp.file`

*Notice that it is counting lines that contain at least one instance of `hello` but a line with `hello hello` still only gets counted once.*

* We can use `egrep` to pull all protein names that occur along with the target InterPro accession `IPR036396` .


## Get a list of terms with `egrep` and `cut`

`cut` is a useful program that can return columns based on `\t` delimited columns. So we can return, protein name, interpro accession, and interpro name and ignore all the other columns.

```
$ egrep 'IPR036396' Erigeron_canadensis.iprscan.tsv | cut -f 1,12,13 
g11338.mRNA1	IPR036396	Cytochrome P450 superfamily
g11338.mRNA1	IPR036396	Cytochrome P450 superfamily
g15481.mRNA1	IPR036396	Cytochrome P450 superfamily
g15481.mRNA1	IPR036396	Cytochrome P450 superfamily
g31903.mRNA1	IPR036396	Cytochrome P450 superfamily
g31903.mRNA1	IPR036396	Cytochrome P450 superfamily
g8772.mRNA1	IPR036396	Cytochrome P450 superfamily
g8772.mRNA1	IPR036396	Cytochrome P450 superfamily
g40494.mRNA1	IPR036396	Cytochrome P450 superfamily
g40494.mRNA1	IPR036396	Cytochrome P450 superfamily
g24873.mRNA1	IPR036396	Cytochrome P450 superfamily
```

If we look at this now readable output we can observe something. First of all, looks like protein names sometimes occur more than once.
so if we just counted lines with `egrep -c` we would over count the number of proteins. How can we avoid this? 


`sort|uniq` is powerful pair of programs. First it sorts the output so all identical values are next to each other. Then, `uniq` collapses all identical values that are next to each other. 


```
$ egrep 'IPR036396' Erigeron_canadensis.iprscan.tsv | cut -f 1,12,13 | sort | uniq | head
g10222.mRNA1	IPR036396	Cytochrome P450 superfamily
g102.mRNA1	IPR036396	Cytochrome P450 superfamily
g10300.mRNA1	IPR036396	Cytochrome P450 superfamily
g10314.mRNA1	IPR036396	Cytochrome P450 superfamily
g10370.mRNA1	IPR036396	Cytochrome P450 superfamily
g10371.mRNA1	IPR036396	Cytochrome P450 superfamily
g10373.mRNA1	IPR036396	Cytochrome P450 superfamily
g10378.mRNA1	IPR036396	Cytochrome P450 superfamily
g10379.mRNA1	IPR036396	Cytochrome P450 superfamily
g10380.mRNA1	IPR036396	Cytochrome P450 superfamily
```

We can now see that the names are sorted into alphabetical order and each only occurs once in the list we are viewing. We can use `wc` which returns counts for `<characters> <words> <lines>`. If we want to see just the line count we can use the `-l` flag. 

Try these two commands.

* not uniqued ` egrep 'IPR036396' Erigeron_canadensis.iprscan.tsv | cut -f 1,12,13 |wc -l` did you get `749` ?

* uniqued `egrep 'IPR036396' Erigeron_canadensis.iprscan.tsv | cut -f 1,12,13 |sort | uniq | wc -l ` did you get `348` ?

* If you did not get the expected values, take a minute check through your code, or ask someone close by for help. 


# A list of Proteins 

We will now make a list of proteins and use `samtools`. `samtools` is an extremely useful suite of programs that can be used manipulate short-read alignments, and fasta files.

## getting the list

We will build on the set of commands we used before, with a critical change, see if you can spot it. What does it mean?
`egrep 'IPR036396' Erigeron_canadensis.iprscan.tsv | cut -f 1,12,13 |sort | uniq ` 

If the command worked it made a long list but it printed it to your screen or more formally standard out or stdout. We can catch stdout with  the `>` character, you can call it a redirect. It redirects the output from the screen into a file that you name.

`egrep 'IPR036396' Erigeron_canadensis.iprscan.tsv | cut -f 1,12,13 |sort | uniq > IPR036396_protein_names.txt ` 
 

```
$ ls -thor
total 86M
-rw-r--r-- 1 ec2-user 86M Sep 13 21:04 Erigeron_canadensis.iprscan.tsv
-rw-rw-r-- 1 ec2-user  87 Sep 13 22:58 tmp.file
-rw-rw-r-- 1 ec2-user 18K Sep 14 00:15 IPR036396_protein_names.txt
```

We can see that there are the expected number of protein names in the file.
```
$ wc -l * 
  568996 Erigeron_canadensis.iprscan.tsv
     348 IPR036396_protein_names.txt
       6 tmp.file
  569350 total
(base) [ec2-user@ip-10-0-7-145 iprscan]$ 
```

Now let's see what is in the file.

```
$ head IPR036396_protein_names.txt 
g10222.mRNA1
g102.mRNA1
g10300.mRNA1
g10314.mRNA1
g10370.mRNA1
g10371.mRNA1
g10373.mRNA1
g10378.mRNA1
g10379.mRNA1
g10380.mRNA1
```

We have names now how do we get sequences out. We can use a file of sequences for other analyses such as `blast+`.

## Fasta format

Fasta format is one of my favorite file formats. It is simple, yet so useful. Loosely defined, fasta files have a header line that starts with `>` Which is immediately followed by the sequence name. If there is a space, everything after the space is a note 

```
>g1.mRNA1 this is a note. It can be quite long!
MTLVGSFVGKRLAFPFVRFHAFRLWKNYGLVDVVLNNQGRFYFKFNNAEGMEFVIKNRPWFRNDIPILLK
KREVGIENDRIRPTYVHMWVNIYDLDATMWDYDILSHITSVIGVPVALDRFTEEMIEKKSGRALFARVLI
KVSADHDIPAFVEALVLGKMQKFRLQYIWKPDRCSHCAIFGHKFLDFIDRPKSAEGMEAGAPKATPATEA
GPSGTKTHDSQVPQDEQGLQQPKKRRRRAKKSQVAAGIQIPKPRVRYVPKVTEQPAKSKGKAPITTPDTS
NSTDSFQPVRVTPDTHSGTCATPQQDIPPNSAQGITTNNPYDALCGLNTDDVSIPSAPSTQQDPAYTNLG
EEEDVESDTGGNAQFMKLDG
>g2.mRNA1
MAAVSNEGGGTRINFVQIEGRGETNVVAPSENPNRPLFSFPPHTTATVAPAGHHGVTDGSPQPTLQPDGS
GSGSAAPTDSLRVNVSTENPRSPIFTFLPPITTSSPPPTTTLSATVGSAEITHKLYRTTHVTPLVNLDRM
SDFLQEQLQKANKVNESTFSGSPNPFSYSTNTGATLSHATSLVDQVDDTFSIGVHTSSNDNVNVEIFLDK
ISHAADMQNDINISSAGPTDILDDDGNVRVVLDDDDGVPPITDSHFATSSPKGTQTPNTFANLFKEAANI
HRTGKLRFIPLVFTEIGTRHAVIPDDLIVKQSEKWLLTLVGSFVGKRPAFPFVRFHAFRLWKKYGLVDVV
LNNQGRFYFKFDNTEGMDFVIKNRPWLFNDVPVLLKKWEVGIENDKIRPTYVHMWVNIYDLDATMWDYDI
LSHITSVIGVPIVLDKFTEEMIEKKSGRALFARVLIKAHLALRHMIHRSHRMSRAFRSPRGEGKRAKKAQ
VAAGIQIPKPRVRYVPKVPQQPANSKGKAPITTPDTSDSTDSFQQVRVTPDTHSGTRAAPQQDIPSTSAP
GITTGNPYDALCRLNNDDVSIPSAPSTQQDLTYTDPGEEEDVESDTGGNAQFMKLDG
>g3.mRNA1
MTTAALTSTATVGGGRFNFCGSSASSSSYYCYYYNPPPQRRRRRRRRLVASSSSSSPDPLGNDNDKNKKQ
QQIDDEDDDENQMSVSVIKKRLVDANPVGLGRRSRQLFDEAWRKFSELGQISRTTLTNDDILLIQQGGPM
CEFAIPGAQNTTVLVVGATSRVGRIVVRKLMLRGYSVKALVRNAEQDVVDMLPTSVKIVIGDVGDPATLR
VAVQGCNKIIYCATARSSITVDLNRVDYQGVYNLSKAFQDYNNKLAQLRAGKSSKSKLTLAKFKSADSLN
GWEVRKGTYFQDAVAAKYDGGMDAKFEFSESGDAIFSGYVFTRGGYVELSTKLSLPLGSTLDRYEGLVLS
IGGNGRSYVLIVESASSADTSQSNLYFSRISTKVGFCRVRVPFSSFRAVNPADPPLDPFHIHTLTIRFEP
RRQRPAEGPVGTNQDMRSFQMILEYIKALPTGQETDFILVSCTGSGIESSRREQVLRAKKAGEDSLRRSG
LGYTIIRPGPLMEEPGGQRALIFDQGNRISQGISCADVADICVKALHDSTARNKSFDVCYEYVAEPGKEL
YELVAHLPDKANNYLTPALSALEKNT
```
## `samtools faidx`
Looking at this file structure it will be challenging to get the sequences out using standard bash commands. Though not impossible, it is not the focus of what we are doing here. Let's let `samtools` do the heavy lifting.
```
$ samtools faidx
Usage: samtools faidx <file.fa|file.fa.gz> [<reg> [...]]
Option: 
 -o, --output FILE        Write FASTA to file.
 -n, --length INT         Length of FASTA sequence line. [60]
 -c, --continue           Continue after trying to retrieve missing region.
 -r, --region-file FILE   File of regions.  Format is chr:from-to. One per line.
 -i, --reverse-complement Reverse complement sequences.
     --mark-strand TYPE   Add strand indicator to sequence name
                          TYPE = rc   for /rc on negative strand (default)
                                 no   for no strand indicator
                                 sign for (+) / (-)
                                 custom,<pos>,<neg> for custom indicator
     --fai-idx      FILE  name of the index file (default file.fa.fai).
     --gzi-idx      FILE  name of compressed file index (default file.fa.gz.gzi).
 -f, --fastq              File and index in FASTQ format.
 -h, --help               This message.

```

1. Begin by copying the file into our current directory. use `cp` and the path to the file `~/studies/ipr-select/Erigeron_canadensis.aa`
2. Now index the the .aa file using samtools fasta index utility. `samtools faidx  Erigeron_canadensis.aa` It creates a `.fai` file. The second column of the `.fai` file is the length of each sequence. This is a pretty cool little feature!
3. Give list of protein names to samtools. `samtools faidx -r IPR036396_protein_names.txt  Erigeron_canadensis.aa -o IPR036396_Erigeron_canadensis.aa`
4. confirm that you retrieved `348` accessions using `egrep`

### More `samtools faidx` tricks

1. We can use `sort` to find the 10 longest and 10 shortest proteins in the list. To do this we will have to sort numerically `-n` and use column 2 `-k2`
2.  To get the ten shortest we use `sort -k2 -n  Erigeron_canadensis.aa.fai | cut -f -2 | head `. Did you get `66` for shortest sequence?
3.  To get the ten longest we use `sort -k2 -n  Erigeron_canadensis.aa.fai | cut -f -2 | tail `. Did you get `8304` for the longest?

#### Bonus: What is the likely function of the longest protein? Is it predicted by iprscan?
Can you produce this list?
```
g32480.mRNA1
g32480.mRNA1	IPR000477	Reverse transcriptase domain
g32480.mRNA1	IPR001356	Homeobox domain
g32480.mRNA1	IPR001584	Integrase, catalytic core
g32480.mRNA1	IPR001878	Zinc finger, CCHC-type
g32480.mRNA1	IPR003106	Leucine zipper, homeobox-associated
g32480.mRNA1	IPR009057	Homeobox-like domain superfamily
g32480.mRNA1	IPR012337	Ribonuclease H-like superfamily
g32480.mRNA1	IPR013103	Reverse transcriptase, RNA-dependent DNA polymerase
g32480.mRNA1	IPR017970	Homeobox, conserved site
g32480.mRNA1	IPR021109	Aspartic peptidase domain superfamily
g32480.mRNA1	IPR025724	GAG-pre-integrase domain
g32480.mRNA1	IPR036397	Ribonuclease H superfamily
g32480.mRNA1	IPR036875	Zinc finger, CCHC-type superfamily
g32480.mRNA1	IPR041373	Reverse transcriptase, RNase H-like domain
g32480.mRNA1	IPR041577	Reverse transcriptase/retrotransposon-derived protein, RNase H-like domain
g32480.mRNA1	IPR041588	Integrase zinc-binding domain
g32480.mRNA1	IPR043128	Reverse transcriptase/Diguanylate cyclase domain
g32480.mRNA1	IPR043502	DNA/RNA polymerase superfamily

```

Answer: `egrep 'g32480.mRNA1' Erigeron_canadensis.iprscan.tsv | cut -f 1,12,13 | sort | uniq`

# GO Terms for Target Proteins
 
Now we can use can get the GO Terms associated with the proteins in this InterPro super-family. To do this we will need a little knowledge about regular expressions or regex. Regular expressions provide us with a way to match patterns without knowing ahead of time all possible values. As long as the the text matches the pattern it can be returned. From wikipedia we can get a nice introduction to the characters.




|Metacharacter	|Description|
|--- |--- |
|^     |Matches the starting position within the string. In line-based tools, it matches the starting position of any line.|
|.	|Matches any single character (many applications exclude newlines, and exactly which characters are considered newlines is flavor-, character-encoding-, and platform-specific, but it is safe to assume that the line feed character is included). Within POSIX bracket expressions, the dot character matches a literal dot. For example, a.c matches "abc", etc., but [a.c] matches only "a", ".", or "c".|
|[ ]	|A bracket expression. Matches a single character that is contained within the brackets. For example, [abc] matches "a", "b", or "c". [a-z] specifies a range which matches any lowercase letter from "a" to "z". These forms can be mixed: [abcx-z] matches "a", "b", "c", "x", "y", or "z", as does [a-cx-z].The - character is treated as a literal character if it is the last or the first (after the ^, if present) character within the brackets: [abc-], [-abc]. Note that backslash escapes are not allowed. The ] character can be included in a bracket expression if it is the first (after the ^) character: []abc].|
|[^ ]|	Matches a single character that is not contained within the brackets. For example, [^abc] matches any character other than "a", "b", or "c". [^a-z] matches any single character that is not a lowercase letter from "a" to "z". Likewise, literal characters and ranges can be mixed.|
|$|	Matches the ending position of the string or the position just before a string-ending newline. In line-based tools, it matches the ending position of any line.|
|( )|	Defines a marked subexpression. The string matched within the parentheses can be recalled later (see the next entry, \n). A marked subexpression is also called a block or capturing group. BRE mode requires \( \).|
| \n |	Matches what the nth marked subexpression matched, where n is a digit from 1 to 9. This construct is vaguely defined in the POSIX.2 standard. Some tools allow referencing more than nine capturing groups. Also known as a backreference.|
|*|	Matches the preceding element zero or more times. For example, ab*c matches "ac", "abc", "abbbc", etc. [xyz]* matches "", "x", "y", "z", "zx", "zyx", "xyzzy", and so on. (ab)* matches "", "ab", "abab", "ababab", and so on.|
|{m,n} |	Matches the preceding element at least m and not more than n times. For example, a{3,5} matches only "aaa", "aaaa", and "aaaaa". This is not found in a few older instances of regexes. BRE mode requires \{m,n\}.|  


We can use these patterns to build an `egrep` command that captures all unique GO terms. 

We will build this command one step at a time. I have formatted these for cutting pasting, so you can think about what each step is doing. I encourage you to read the help menus and nail down what each flag does, and what would happen if you changed it.

```
cut -f 14 IPR036396_iprscan.tsv 
``` 

```
cut -f 14 IPR036396_iprscan.tsv  | wc -l 
# The command should return 7407

```

```
 cut -f 14 IPR036396_iprscan.tsv  | sort | uniq 
```

```
 cut -f 14 IPR036396_iprscan.tsv  | sort | uniq | wc -l 
# The command should return 50 
```


```
cut -f 14 IPR036396_iprscan.tsv  | sort | uniq |egrep -o 'GO.[0-9]*' | sort | uniq
```

```
cut -f 14 IPR036396_iprscan.tsv  | sort | uniq |egrep -o 'GO.[0-9]*' | sort | uniq | wc -l   
#  Terms 63

```

```
cut -f 14 IPR036396_iprscan.tsv  | sort | uniq |egrep -o 'GO.[0-9]*' | sort | uniq > IPR036396_GOterms.txt
```

### Things to Consider

1. How does regular expression  'GO.[0-9]*' capture all the GO terms?
2. What is diffrent about how `egrep` is returning matches in this instance?
3. Is this file appropriate for GO Term enrichment analysis?
4. Could it be modified to be appropriate for GO Term enrichment analysis?

# Conclusion

Today you have practiced using the command line to manipulate files and data. This is a valuable skill for dealing with genomic data in a BASH environment, an environment common to genomic analysis. 
