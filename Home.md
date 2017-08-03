# Welcome to the CHPC _de novo_ transcriptome assembly wiki!
Welcome to the _de novo_ assembly CHPC training session. Today we will learn how to perform _de novo_ transcriptome assembly on the CHPC. I will show you how to perform _de novo_ transcriptome assemblies using Trinity, SOAPdenovo-Trans and Velvet/Oases.

Today's training session is inspired by and uses data from the RNASeq Trinity and Tuxedo Workshop (https://github.com/trinityrnaseq/RNASeq_Trinity_Tuxedo_Workshop/wiki) presented by Brian Haas. The data were generated as part of previous publications by the Broad Institute ( Rhind et al. and Grabherr et al. ).


# Data
The RNA-Seq data we are going to use today consists of paired-end 76 base strand-specific Illumina RNA-Seq reads corresponding to Schizosaccharoymyces pombe (fission yeast) being grown under 4 different conditions: logarithmic growth (Sp_log), plateau phase (Sp_plat), heat shock (Sp_hs), and diauxic shift (Sp_ds). 

There are 'left' and 'right' FASTQ formatted Illlumina read files for each of the four samples. All RNA-Seq data sets can be found in the RNASEQ_data/ subdirectory.


# Software
We will construct a transcriptome for Schizosaccharoymyces pombe (fission yeast) using 3 de novo transcriptome assemblers:
* Trinity
* SOAPdenovo-Trans
* Velvet/Oases

Trinity and Velvet/Oases is already available on the CHPC and can be used by adding the modules to your job submission script.

Remember, modules can by added by the `module add` command.

Trinity can be added by the following code:

    module add chpc/BIOMODULES
    module add trinity/2.4.0`

Velvet/Oases can be added by the following code:

    module add chpc/BIOMODULES
    module add velvet/1.2.10
    module add oases/0.2.8

SOAPdenovo-Trans is currently not available as a module, so you have to download the program and add it to your path. SOAPdenovo-Trans can be downloaded at: https://downloads.sourceforge.net/project/soapdenovotrans/SOAPdenovo-Trans/bin/v1.03/SOAPdenovo-Trans-bin-v1.03.tar.gz. Extract SOAPdenovo-Trans-bin-v1.03.tar.gz in your ~/local/ directory. SOAPdenovo-Trans can then be added to your path for easier execution of the program: 

    export PATH=$PATH:~/local/SOAPdenovo-Trans-bin-v1.03/

# De novo assembly of reads
To generate a reference assembly that we can later use for various downstream analyses, we'll combine the read data sets for the different conditions together into a single target for assembly. We do this by concatenating the reads into 'left.fq' and 'right.fq' files which we will then give to the three assembler for _de novo_ assembly. Note that this is a small dataset. According to the RNASeq workshop, this run with Trinity should take 10 to 15 minutes.

## Assembly using Trinity
Trinity is a single k-mer assembler and is therefore limited to using k-mer values of 25. However, recent updates to the program allows the user to define a k-mer size of up to 31. For the purposes of this tutorial, we will only construct a Trinity assembly with a k-mer size of 25.
In order to run **any** program, it is best to first read the manual or help document. This will tell you exactly which parameter is available and what each parameter does. For Trinity, the command to view the help document is `Trinity --help`

A typical Trinity command is as follows:

    Trinity --seqType fq --max_memory 120G --left left.fq --right right.fq --SS_lib_type FR --CPU 24 --no_normalize_reads --min_contig_length 200 --output trinity/ --bypass_java_version_check

The script we used to run Trinity

    #!/bin/bash

    #PBS -l walltime=10:30:02
    #PBS -q smp
    #PBS -l select=1:ncpus=24
    #PBS -N trinity
    #PBS -o trinity_out
    #PBS -e trinity_err
    #PBS -M your.own@email.com
    #PBS -P <your project code>

    module add chpc/BIOMODULES
    module add trinity/2.4.0

    cd $PBS_O_WORKDIR

    left="/home/rswanepoel/lustre/training/riaan/CHPC_transcriptome_assembly_tutorial/RNASEQ_data/left.fq"
    right="/home/rswanepoel/lustre/training/riaan/CHPC_transcriptome_assembly_tutorial/RNASEQ_data/right.fq"

    Trinity --seqType fq --max_memory 120G --left ${left} --right ${right} --SS_lib_type FR --CPU 24 --no_normalize_reads --min_contig_length 200 --output trinity/ --bypass_java_version_check

## Assembly using SOAPdenovo-Trans
SOAPdenovo-Trans is a multiple k-mer assembler. We will use a k-mer range of 21 to 75 with steps of 6. This can be done using a for loop to iterate through a range of k-mers and perform an assembly using each k-mer size. 

    for k in {21..75..6}; do mkdir soap_${k}; done
    for i in {21..75..6}; do SOAPdenovo-Trans-127mer all -s config.txt -o soap_${i}/transcripts -R -S -K $i -p 24; done

SOAPdenovo-Trans requires a config file containing the library information. So we create this file and call it config.txt which we give to the command.

    max_rd_len=76
    [LIB]
    avg_ins=150
    reverse_seq=0
    #in which part(s) the reads are used
    asm_flags=3
    #minimum aligned length to contigs for a reliable read location (at least 32 for short insert size)
    map_len=32
    #fastq file for read 1
    q1=~/lustre/RNASeq_Trinity_Tuxedo_Workshop/RNASEQ_data/left.fq
    #fastq file for read 2 always follows fastq file for read 1
    q2=~/lustre/RNASeq_Trinity_Tuxedo_Workshop/RNASEQ_data/right.fq

As each k-mer assembles a different set of contigs, you might want to capture the best contigs from each assembly. Therefore, we can concatenate the individual k-mer assemblies into a multiple k-mer assembly. To remove the duplicates, we can cluster similar contigs into loci with clustering applications such as cd-hit-est.

## Assembly using Oases
Similar to SOAPdenovo-Trans, Oases is also able to construct assemblies with a wide range of k-mer sizes. Again, we will use a k-mer range of 21 to 75 with steps of 6.

    velveth oases 21,75,6 -fastq -shortPaired -strand_specific -separate left.fq right.fq
    for i in oases_*; do velvetg $i -read_trkg yes; done
    for i in oases_*; do oases $i -min_trans_lgth 200; done

Again, as with SOAPdenovo-Trans, we can concatenate the Oases assemblies into a multiple k-mer assembly and use clustering software to capture the best transcripts per locus.

## Combining all assemblies
Since each assembler constructs contigs differently, you might want to capture the best contigs from each of the three assemblers. Therefore, we will use the same method as with the multiple k-mer assemblers to concatenate the individual single k-mer assemblies from each of the three assemblers and retain the best transcripts per locus.

In the folder, I included some scripts written by Don Gilbert at Indiana University (http://arthropods.eugenes.org/EvidentialGene/about/EvidentialGene_trassembly_pipe.html). Remember to use an interactive session on the CHPC to run these scripts.
We will use the trformat.pl script to concatenate our assemblies. This script takes all of the assemblies, concatenates them and gives each contig a unique identifier. The script is located in the evigene/scripts/rnaseq/ subdirectory and can be run as follows:

    perl evigene/scripts/rnaseq/trformat.pl -MINTR=180 -input <trinity_assembly.fasta> <soap_assemblies.fasta> <oases_assemblies.fasta> > all.fasta

Next we are going to use the tr2aacds script to cluster the contigs based on their similarities. This script is located in the evigene/scripts/prot/ subdirectory and can be run as follows: 

    perl evigene/scripts/prot/tr2aacds.pl -MINCDS=90 -NCPU=24 -MAXMEM=10000 -tidyup -mrnaseq all.fasta

The script will create multiple files in the okayset directory, the file we are interested in is the all.okay.fasta. This contains the best contig per locus from all assemblies and in considered the primary transcript set.

# What next
The last step of transcriptome assembly is to assess your assembly in order to determine if you constructed a high quality assembly which can be used in downstream analyses. You can assess your assembly based on a variety of assessment metrics that involves assessing the contiguity, accuracy and completeness of the assembly. However, due to time constraints we will end our tutorial session here for today.

