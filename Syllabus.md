# January 13: Introduction and overview of course

Read Chapters 1-3 for Monday Jan 22

# January 15: Set up terminals and practice examples in Chapters 1-3
    ## Terminals:

Mac: suggested iterm2
https://iterm2.com/

PC/Linux: Suggested
Cmder: https://cmder.net/
ZOC ($80.00): https://www.emtec.com/zoc/

    ## File transfer program: FILEZILLA
https://filezilla-project.org/

# January 17: ENCODE data reproducibility and Example datasets

    ##Overview of Encode / ChIP and Transposons as missing regulatory regions
https://www.genome.gov/Funded-Programs-Projects/ENCODE-Project-ENCyclopedia-Of-DNA-Elements

    ##Encode Data portal
https://www.encodeproject.org/search/?type=Experiment&status=released
        ### Go through each category and get familiar — we will specifically be looking at:
            #### DNA binding / TF-CHIPseq / Released / GRCh38 / K562
                ##### Note that the data can be put in carts 

    ##Exploring meta data in unix
Print out meta data {;} # Top right corner  

Ls, head, tail, cat, awk / grep intro

 ## Let’s figure out the best way to take notes in “MARK DOWN” !!
Evernote 
TXT
ATOM

# markdown annotations ```

# January 22: Start Organizing Meta Data into “Sample” File 

    ## We will need to make a file with all the sample information we want
        ### First try in excel to understand the column numbers 
        ### Then let’s try putting together a sample file using Awk and Grep

???? Preplan based on encode download files ????




Read chapters 4-5 

# Jan 24: Let’s go get data !

    ## We will each go retrieve a ENCODE data file from our sample sheet.
wget -I file.txt
    ## Lecture on SFTP / Servers / FIJI
        ### Tour with Michael on Fiji 
         ### cloud computing of the future 
Read 

# Jan 27: GITHUB 

    ## Brief Overview of Git 
    ## Everyone set up a Git account  !! 🙂 !!
https://github.com/boulderrinnlab/CLASS_2020

# Jan 29: IT lecture on Fiji 

Please take notes on the key rules and regulations — to do and not to do’s !

# Jan 31: Connect to Fiji 

/Shares/rinn_class/data

# SFTP / SSH connect via terminal and Filezilla
# Set up SSH key
# Git Push/Pull — precooked class — 

# Feb 3:  Regroup and round off basic unix and git exercises

Discuss and catch up on what we have learned about unix and commands etc 

# Feb 5: NextFlow / nf-core chipseq

Michael lecture on Nextflow and NF-Core utilities 

### Nextflow
https://www.nextflow.io/

 ### NF-CORE
https://nf-co.re/

Read basic documentation and install nextflow in your path !

#Feb 7: NextFlow / nf-core chipseq

## Set up design and sample files — folder structures — Run.sh    
Sbatch run.sh
Squeue -u X000
scancel jobid

### Familiarize yourself and take notes on file types
https://www.encodeproject.org/help/file-formats/

Read next flow documentation and example nextflow.out 

#Homework google the programs used in nextflow.out    
Fastqc
TimaGalore
BWAMem
SortBAM
MergeBAM
BigWig
MACSCallPeak
Peak QC



#Feb 10: Regroup on Nextflow, Git, Sample sheet and Design files

Goal to plan and get ready to run NF-Core ChIP-seq pipeline

#Feb 12: Run.sh 

Time to do our first data analysis !


Feb 14: R and Data analysis visualization 

Intro to R 
Intro to Rviz
Chipseeker install 

Read Chipseeker documentation 

Feb 17: Data analysis planning and brainstorming questions to address

Let’s figure out what we want to know about TF regulation on mRNA promoters, lncRNA promoters and LTR promoters 

IGV install and visualization of ChiPseq results !


Feb 19: Design R analyses for all promoters

Using R to make “metaplots” of peaks 
Do all DNA binding proteins have the same pattern?

