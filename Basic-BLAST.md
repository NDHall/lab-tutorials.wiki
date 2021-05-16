# Motivation

Blast is extremely useful tool. Its use is basis for many bioinformatics analyses and pipelines. You will want to be able to use the BLAST+ suite of programs so that you can perform local searches on unpublished sequences or batch searches of thousands of sequences on custom databases. In the Patterson Lab, you may be asked to locate and extract genes or proteins from a dataset. Here I will model a way to do just this from scratch. 
----------------------------------------------------------------------------------
# Objectives
 1. Load BLAST+
 2. Build a blast database
 3. Use BLAST+ to identify a target sequence
 4. Extract Target sequence
 5. Modify BLAST+ output so it contains the fields we want 
-----------------------------------------------------------------------------------
# Example
Here we are working with the genome of kochia (*Bassia scoparia*). Kochia is a troublesome weed that we frequently work on in the Patterson Lab. In this case, we will query the kochia genome to identify proteins that may share function with the ABCC8 transporter identified in *Echinochloa colona* (MT249005.1 *Echinochloa colona* isolate A ABCC8 (ABCC8) mRNA, complete cds)

# 1. Load BLAST+

Begin by loading the module that contains all the BLAST+ programs 
```
$ module load BLAST+
```
# 2. build blastdb

* go to your working directory
```
$ cd /data/run/my_awesome_project
```
* copy or link to sequences from your working directory.
```

$ cp ~/some_dir/Bs_v2.OGS.protein.faa ./

$ cp ~/some_dir/Bs_v2_genome.fasta ./

``` 

*  Use `makeblastdb` to produce a protein and nucleotide databases.  Notice that we need to tell it if we are working with proteins or nucleotides.

```
$ $ makeblastdb -help 
USAGE
  makeblastdb [-h] [-help] [-in input_file] [-input_type type]
    -dbtype molecule_type [-title database_title] [-parse_seqids]
    [-hash_index] [-mask_data mask_data_files] [-mask_id mask_algo_ids]
    [-mask_desc mask_algo_descriptions] [-gi_mask]
    [-gi_mask_name gi_based_mask_names] [-out database_name]
    [-blastdb_version version] [-max_file_sz number_of_bytes]
    [-logfile File_Name] [-taxid TaxID] [-taxid_map TaxIDMapFile] [-version]

DESCRIPTION
   Application to create BLAST databases, version 2.10.0+

REQUIRED ARGUMENTS
 -dbtype <String, `nucl', `prot'>
   Molecule type of target db


```

* protein database

```
$ makeblastdb -in Bs_v2.OGS.protein.faa -dbtype prot
```

* nucleotide database

```
$ makeblastdb -in Bs_v2_genome.fasta -dbtype nucl 
```


# 3. Use BLAST+ to identify a target sequence

* Our query sequences are saved as a protein sequence `ABCC8.prot.fasta`, and CDS sequence `ABCC8.nucl.fasta`

## Protein -> Protein (blastp)

### command and sample output

```
 blastp -query ABCC8.prot.fasta  -db Bs_v2_OGS.protein.faa -outfmt 7 -task blastp
```

Output:

```
# BLASTP 2.10.0+
# Query: MT249005.1 Echinochloa colona isolate A ABCC8 (ABCC8) Proteins
# Database: Bs_v2_OGS.protein.faa
# Fields: query acc.ver, subject acc.ver, % identity, alignment length, mismatches, gap opens, q. start, q. end, s. start, s. end, evalue, bit score
# 384 hits found
MT249005.1	Bs.00g231860.m01	44.890	1272	615	9	218	1428	239	1485	0.0	1110
MT249005.1	Bs.00g231830.m01	43.769	1332	654	13	153	1426	179	1473	0.0	1106
MT249005.1	Bs.00g231820.m01	42.561	1398	694	19	103	1426	121	1483	0.0	1105
MT249005.1	Bs.00g231840.m01	43.584	1278	616	10	204	1426	226	1453	0.0	1086
MT249005.1	Bs.00g231840.m01	22.150	307	200	5	1137	1430	595	875	7.88e-13	73.9

```

* So there is a lot of information here to deal with. First notice that we are only looking at the first 10 lines of output. This is to make the output more bitesized. The full output is 390 lines long. A fairly small output for computers, but a real pain to scroll through. I have also chosen `-outfmt 7` this outputs blast results in a tab delimited format with labels. The labels are really useful especially as you are starting out, or if you are using custom columns. More on this later. The final flag I used was `-task blastp`.

### `-task`
The task flag allows you to control how the database is searched. For example in `blastp` we have following options.
> -task <String, Permissible values: 'blastp' 'blastp-fast' 'blastp-short' >
>   Task to execute
>   Default = `blastp'


While the `blastp` flags are fairly descriptive I want to take some time to dig into the the `blastn` options. In `blastn` we find the following options:
> -task <String, Permissible values: 'blastn' 'blastn-short' 'dc-megablast'
>                'megablast' 'rmblastn' >

From How To BLAST Guide:
>megablast: for sequence identification, intra-species comparison

>discontiguous megablast: for cross-species comparison, searching with coding sequences 

>blastn: for searching with shorter queries, cross->species comparison

rmblast is for `repeatmasker` and `repeatmodeler`. From BLAST Release Notes:
> RMBlast is a RepeatMasker compatible version of the standard
> NCBI BLAST suite.  The primary difference between this 
> distribution and the NCBI distribution is the addition of a new
> program "rmblastn" for use with RepeatMasker and RepeatModeler. 

Finally `blastn-short` is for short sequences:

For more information on all these options see [Table C2](https://www.ncbi.nlm.nih.gov/books/NBK279684/table/appendices.T.blastn_application_options/)


### Output Breakdown

I have put in some arrows highlighting how field labels relate to columns. A couple things to note. This output format may have multiple hits per query or subject sequence. This is something to consider as you filter for best blast hits. 

![Screen shot of above output with arrows highlighting the connection between label and column](https://github.com/NDHall/lab-tutorials/blob/main/images/basic_blast/Labeled_BLAST_outfmt7.png)

## Nucleotide {Query} -> Protein {Subject} (blastx)
```
$  blastx -query ABCC8.nucl.fasta -db Bs_v2_OGS.protein.faa  -outfmt 7  | head 
# BLASTX 2.10.0+
# Query: MT249005.1 Echinochloa colona isolate A ABCC8 (ABCC8) mRNA, complete cds
# Database: Bs_v2_OGS.protein.faa
# Fields: query acc.ver, subject acc.ver, % identity, alignment length, mismatches, gap opens, q. start, q. end, s. start, s. end, evalue, bit score
# 345 hits found
MT249005.1	Bs.00g231860.m01	44.961	1270	613	9	652	4278	239	1483	0.0	1102
MT249005.1	Bs.00g231830.m01	44.558	1277	629	10	607	4278	223	1473	0.0	1095
MT249005.1	Bs.00g231820.m01	44.323	1277	630	12	619	4278	231	1483	0.0	1089
MT249005.1	Bs.00g231840.m01	43.584	1278	616	10	610	4278	226	1453	0.0	1075
MT249005.1	Bs.00g231840.m01	22.150	307	200	5	3409	4290	595	875	7.78e-13	74.3
```
## Other blast comparisons
* {Query} -> {Subject} (program)
* Nucleotide -> Nucleotide (blastn) For closely related query and subjects sequences
*  Nucleotide -> Nucleotide (tblastx) For less related query and subjects sequences. Blast will translate both query and subject into 6 frames and compare those. This is last resort blast for larger comparisons, since it often requires a large set of computational resources.
* Nucleotide -> Protein (blastx) 
* Protein -> Nucleotide (tblastn)


# 4. Extracting Target Sequence
There are several methods for getting target sequences. Here we will give one example. The samtools fasta indexer tool `samtools faidx` is particularly useful.
```
$ module load SAMTools
$ samtools faidx -h 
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
 -f, --fastq              File and index in FASTQ format.
 -h, --help               This message.
```
 If you want the whole the contig just specify as below.

```
$ samtools faidx -n <wrap length> <fasta file> <contig name>

# I like to set the wrap length to a number large enough that the whole sequence
# ends up on one line. This helps if you want to do simple text searches or do
# some text editor alignments. I this case it just wraps to the end of the terminal emulator. 

$ samtools faidx -n 20000 Bs_v2_OGS.protein.faa  Bs.00g231860.m01
>Bs.00g231860.m01
MMEDLWTVFCGDSNCSDVNNTEPCASQFLSLAHPSSCINHASIICFDVLILAVLLFILIAKITSKTVELRAHYRRFSTLQISSAVYNGCLGLVYIVLGIWIFYEKMRNDHSASPIHWWLLFFFQGVTWILVAITVSLRGECFPRTSLRILSIFVFVSAGIFCLLALFAALFYHETTVKSALDILSFLGASLLLLCTYKGYGNEENRENNNGSALYTPLNAEANSSFKKDSTGQYSLFAEAGLFSNLTFWWLNPLMKHGMQKNLEEEDIPKLRDAERAENCYLQFTNQLNKRKKDESSSQSSLLWTIVACHCSDILLSGFFALLKVLTLTAGPLLLNAFIEVAEGNEAFKYEGYVLAITLFVTKTLESLSQRQWYFRSRTVGLKVRSLLTAAIYRKQLRLSNNARVNHSSGEILNYVTVDAYRIGEFPYWFHQTWTTSLQLCIALLILIHSVGFATFAALAVIVLTVICNTPLAKLQQKYQSKLMVAQDARLKACSEALVNMKVLKLYAWETYFRDVIEGLRKVELKWLKTLQLWKAYNGFLFWSSPVLVSAATFGACYFLKVPLHASNVFTFVATLRLVQDPIRAIPDVISVVIQAKVSFARITKFLEAPELQSENVKKKSSMGSLKHAEHAIIMRSANLSWDINPSKPTLRNINLEVQPGEKVAICGEVGSGKSTLLAAILGEVPYMEGTVEVYGRTAYVSQTAWIQTGTIRENILFGSSMDELRYQETLRRCSLMKDLELLPYRDMTEIGERGVNLSGGQKQRIQLARALYQDADVYLLDDPFSAVDAHTATSLFNEYVMEALSMKTVLLVTHQVDFLPAFNNCLLMSDGKILQSGPYHKLLASSQEFLDLVNAHKETAGTERLAEVSETERHSNSVKEIKKPDIEKQPSNSESNQLIKREEKEMGDTGLKPYFLYLNQNKGYLYISIAALCHLVFVTCQISQNAWLASSVDDPHVSTLKLIVVYLIIGACSTVFLLTRSLFAVTLGITASTSLFYRMLFSLFRAPMSFYDSTPLGRVLSRVSVDLSIVDIDVPFSLLLSVAVTMNACASLGVLTVITWQVLFVSIPVIYMIIRLQRYYFATAKELMRINGTTKSYVANHLAESIAGAMTIRAFGEEERFFAKNLDIIDTNASPYFHNFAANEWLIQRLETLCATVLAAAALCMVLLPTGTFSSGERVHWNGLSYGLALNMTMVFAIQNQCTLANYIICVERLDQYMHIPSEAPVVIEDRRPSENWPSVGKVEISNLQIRYRPNTPLVLKGISCTFEGGDKIGIVGRTGSGKTTLIGALFRLVEPVGGTIIVDGIDICSIGLHDLRSRVGIIPQDPTLFNGTVRFNLDPLCQHDDEQLWEVLAKCQLKEAVQEKEQGLDSFVMDDGSNWSMGQRQLFCLGRAILRRSRVLVLDEATASIDNATDTILQKTIRTEFASCTVITVAHRIPTVMDCTKVLAISDGKLVEYDEPTTLMKREDSLFGQLVKEYWSHFRSADQSH
```
* get the blast region (Notice that samtools helpfully puts the coordinates in the output. 

```
$ samtools faidx -n 20000 /data/run/hallna12/b.scoparia/seqs/Bs_v2_OGS.protein.faa  Bs.00g231860.m01:239-1483
>Bs.00g231860.m01:239-1483
EAGLFSNLTFWWLNPLMKHGMQKNLEEEDIPKLRDAERAENCYLQFTNQLNKRKKDESSSQSSLLWTIVACHCSDILLSGFFALLKVLTLTAGPLLLNAFIEVAEGNEAFKYEGYVLAITLFVTKTLESLSQRQWYFRSRTVGLKVRSLLTAAIYRKQLRLSNNARVNHSSGEILNYVTVDAYRIGEFPYWFHQTWTTSLQLCIALLILIHSVGFATFAALAVIVLTVICNTPLAKLQQKYQSKLMVAQDARLKACSEALVNMKVLKLYAWETYFRDVIEGLRKVELKWLKTLQLWKAYNGFLFWSSPVLVSAATFGACYFLKVPLHASNVFTFVATLRLVQDPIRAIPDVISVVIQAKVSFARITKFLEAPELQSENVKKKSSMGSLKHAEHAIIMRSANLSWDINPSKPTLRNINLEVQPGEKVAICGEVGSGKSTLLAAILGEVPYMEGTVEVYGRTAYVSQTAWIQTGTIRENILFGSSMDELRYQETLRRCSLMKDLELLPYRDMTEIGERGVNLSGGQKQRIQLARALYQDADVYLLDDPFSAVDAHTATSLFNEYVMEALSMKTVLLVTHQVDFLPAFNNCLLMSDGKILQSGPYHKLLASSQEFLDLVNAHKETAGTERLAEVSETERHSNSVKEIKKPDIEKQPSNSESNQLIKREEKEMGDTGLKPYFLYLNQNKGYLYISIAALCHLVFVTCQISQNAWLASSVDDPHVSTLKLIVVYLIIGACSTVFLLTRSLFAVTLGITASTSLFYRMLFSLFRAPMSFYDSTPLGRVLSRVSVDLSIVDIDVPFSLLLSVAVTMNACASLGVLTVITWQVLFVSIPVIYMIIRLQRYYFATAKELMRINGTTKSYVANHLAESIAGAMTIRAFGEEERFFAKNLDIIDTNASPYFHNFAANEWLIQRLETLCATVLAAAALCMVLLPTGTFSSGERVHWNGLSYGLALNMTMVFAIQNQCTLANYIICVERLDQYMHIPSEAPVVIEDRRPSENWPSVGKVEISNLQIRYRPNTPLVLKGISCTFEGGDKIGIVGRTGSGKTTLIGALFRLVEPVGGTIIVDGIDICSIGLHDLRSRVGIIPQDPTLFNGTVRFNLDPLCQHDDEQLWEVLAKCQLKEAVQEKEQGLDSFVMDDGSNWSMGQRQLFCLGRAILRRSRVLVLDEATASIDNATDTILQKTIRTEFASCTVITVAHRIPTVMDCTKVLAISDGKLVEYDEPTTLMKREDSLFGQLVKEYWSH
```

# 5. Modify Blast Output
* Currently blast has 18 `-outfmt` options:
```
 *** Formatting options
 -outfmt <String>
   alignment view options:
     0 = Pairwise, # very human readable. It's like old school blast output... Like really old school.
     1 = Query-anchored showing identities,
     2 = Query-anchored no identities,
     3 = Flat query-anchored showing identities,
     4 = Flat query-anchored no identities,
     5 = BLAST XML,
     6 = Tabular,  # Frequently used since it is very easy to parse
     7 = Tabular with comment lines, # The comment lines here can be really useful.
     8 = Seqalign (Text ASN.1),
     9 = Seqalign (Binary ASN.1),
    10 = Comma-separated values,
    11 = BLAST archive (ASN.1),
    12 = Seqalign (JSON),
    13 = Multiple-file BLAST JSON,
    14 = Multiple-file BLAST XML2,
    15 = Single-file BLAST JSON,
    16 = Single-file BLAST XML2,
    17 = Sequence Alignment/Map (SAM), # One thing to keep in mind here, is that the query names get weird in default.
    18 = Organism Report
```

* The output order and content of -outfmt 6,7,10 and 17 can be configured. See portion of `bastn -help` 

```
 Options 6, 7, 10 and 17 can be additionally configured to produce
   a custom format specified by space delimited format specifiers,
   or in the case of options 6, 7, and 10, by a token specified
   by the delim keyword. E.g.: "17 delim=@ qacc sacc score".
   The delim keyword must appear after the numeric output format
   specification.
```

* Example: what if we want to how much of the sequence is covered by the blast hit. We can't figure this out from the default blast -outfmt 7 or 6 output, but if we modify the fields we can make that calculation on the fly. 

```
default -outfmt `7 qaccver saccver pident length mismatch gapopen qstart qend sstart send evalue bitscore'
new     -outfmt `7 qaccver saccver pident length mismatch gapopen qstart qend sstart send evalue bitscore qlen slen qcovs qcovhsp'

$ $ blastp -query ABCC8.prot.fasta  -db Bs_v2_OGS.protein.faa -outfmt '7 qaccver saccver pident length mismatch gapopen qstart qend sstart send evalue bitscore qlen slen qcovs qcovhsp' | head -n 20 
# BLASTP 2.10.0+
# Query: MT249005.1 Echinochloa colona isolate A ABCC8 (ABCC8) Proteins
# Database: Bs_v2_OGS.protein.faa
# Fields: query acc.ver, subject acc.ver, % identity, alignment length, mismatches, gap opens, q. start, q. end, s. start, s. end, evalue, bit score, query length, subject length, % query coverage per subject, % query coverage per hsp
# 384 hits found
MT249005.1	Bs.00g231860.m01	44.890	1272	615	9	218	1428	239	1485	0.0	1110	1432	1491	85	85
MT249005.1	Bs.00g231830.m01	43.769	1332	654	13	153	1426	179	1473	0.0	1106	1432	1481	89	89
MT249005.1	Bs.00g231820.m01	42.561	1398	694	19	103	1426	121	1483	0.0	1105	1432	1492	92	92
MT249005.1	Bs.00g231840.m01	43.584	1278	616	10	204	1426	226	1453	0.0	1086	1432	1453	86	85
MT249005.1	Bs.00g231840.m01	22.150	307	200	5	1137	1430	595	875	7.88e-13	73.9	1432	1453	86	21
MT249005.1	Bs.00g231760.m01	43.830	1248	623	10	234	1426	1	1225	0.0	1072	1432	1233	83	83
MT249005.1	Bs.00g231850.m01	38.343	1497	790	19	12	1426	10	1455	0.0	1040	1432	1463	99	99
MT249005.1	Bs.00g258360.m01	42.117	1294	671	7	194	1417	178	1463	0.0	1022	1432	1494	85	85
MT249005.1	Bs.00g229250.m01	42.047	1270	654	10	207	1426	2	1239	0.0	1019	1432	1250	85	85
MT249005.1	Bs.00g415810.m01	42.712	1276	654	13	205	1431	184	1431	0.0	1014	1432	1435	86	86
MT249005.1	Bs.00g302210.m01	41.556	1285	680	11	206	1431	23	1295	0.0	1008	1432	1296	86	86
MT249005.1	Bs.00g302200.m01	40.411	1314	708	9	173	1430	1355	2649	0.0	1002	1432	2650	88	88
MT249005.1	Bs.00g302200.m01	41.316	1261	668	11	208	1409	63	1310	0.0	973	1432	2650	88	84
MT249005.1	Bs.00g302200.m01	24.294	177	124	3	631	806	2483	2650	1.28e-09	63.5	1432	2650	88	12
MT249005.1	Bs.00g134800.m01	41.127	1296	692	12	191	1423	207	1494	0.0	994	1432	1509	86	86
(base) [hallna12@weedlab blast]$ 


```

* The output can now be filtered using `awk` or similar BASH utilities. For example if we want the the alignment length to be at least 0.90 the length of the query we could use `awk '$4/$13 >= 0.90'` Where `$4` is the fourth column  that contains the length of the alignment, and `$13` is the 13th column that contains the query length.  Notice that we did switched to `-outfmt 6` and it still worked. We did this to keep the `awk` command simple. 

```
$ blastp -query ABCC8.prot.fasta  -db Bs_v2_OGS.protein.faa -outfmt '6 qaccver saccver pident length mismatch gapopen qstart qend sstart send evalue bitscore qlen slen qcovs qcovhsp' |  awk '$4/$13 >= 0.90'
MT249005.1	Bs.00g231830.m01	43.769	1332	654	13	153	1426	179	1473	0.0	1106	1432	1481	89	89
MT249005.1	Bs.00g231820.m01	42.561	1398	694	19	103	1426	121	1483	0.0	1105	1432	1492	92	92
MT249005.1	Bs.00g231850.m01	38.343	1497	790	19	12	1426	10	1455	0.0	1040	1432	1463	99	99
MT249005.1	Bs.00g258360.m01	42.117	1294	671	7	194	1417	178	1463	0.0	1022	1432	1494	85	85
MT249005.1	Bs.00g302200.m01	40.411	1314	708	9	173	1430	1355	2649	0.0	1002	1432	2650	88	88
MT249005.1	Bs.00g134800.m01	41.127	1296	692	12	191	1423	207	1494	0.0	994	1432	1509	86	86
MT249005.1	Bs.00g438100.m02	39.297	1308	708	13	189	1428	8	1297	0.0	952	1432	1380	87	87
MT249005.1	Bs.00g207220.m01	38.235	1326	739	12	155	1423	981	2283	0.0	938	1432	2290	89	89
MT249005.1	Bs.00g265260.m01	35.989	1506	814	27	10	1423	23	1470	0.0	908	1432	1477	99	99
MT249005.1	Bs.00g438100.m01	37.844	1308	687	14	189	1428	8	1257	0.0	896	1432	1340	87	87
MT249005.1	Bs.00g309210.m01	35.681	1505	799	28	10	1423	24	1450	0.0	889	1432	1457	99	99
MT249005.1	Bs.00g282200.m01	36.631	1324	704	18	191	1432	6	1276	0.0	790	1432	1281	87	87

```




