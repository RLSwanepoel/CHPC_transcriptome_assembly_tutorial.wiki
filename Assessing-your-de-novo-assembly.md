# Assessing your de novo assembly
In today's training session, we will continue with the Trinity assembly constructed in the previous tutorial. The session today is based on the Trinity assessment guide written by Brian Haas (https://github.com/trinityrnaseq/trinityrnaseq/wiki/Transcriptome-Assembly-Quality-Assessment). 

Once our assembly is complete, we want to know how 'good' it is. Assessment metrics generally fall into three categories, assessment of the contiguity, accuracy and completeness. We can assess the quality of our assemblies by:

* Computing the transcript contig length metrics
* Examining the RNA-Seq read representation of the assembly. Ideally, at least ~80% of your input RNA-Seq reads are represented by your transcriptome assembly. The remaining unassembled reads likely corresponds to lowly expressed transcripts with insufficient coverage to enable assembly, or are low quality or aberrant reads.
* Using BUSCO to explore completeness according to conserved ortholog content.
* Examining the representation of full-length reconstructed protein-coding genes, by searching the assembled transcripts against a database of known protein sequences.

## Assessing the contiguity of the assembly

The contiguity of the assembly is defined as the percentage of reference transcripts that is covered by a single transcript. The level of contiguity is affected by high rates of fragmentation and can be measured by contig length metrics and the distribution of contig sizes. Ideally, a “perfect” assembly would have single, full length transcripts representing all unique loci; however, fragmentation will inflate the number of short transcripts. While not a perfect assessment metric, the N50 length, which is defined as the shortest sequence length for which 50% of all assembled bases is contained in contigs equal to or larger than this sequence length (Lander et al., 2001), gives an indication of the levels of duplication and fragmentation and can be used to assess the level of contiguity of an assembly. 

We can assess some basic assembly stats using the TrinityStats script:
    $TRINITY_HOME/util/TrinityStats.pl trinity_out_dir/Trinity.fasta

To identify the location of the Trinity scripts, you use the which command `which Trinity`, and it should give you the Trinity installation location

    /apps/chpc/bio/trinity/2.4.0/Trinity

Remember, we need to use an interactive node to run this job if you do not want to write a job submission script:
    
    qsub -I -q test -P <your own project code> -l select=1:ncpus=24 -l walltime=3:00:00

## Assessing the accuracy of the assembly

The accuracy of an assembly is defined as the percentage of correctly assembled bases. Ideally, the perfect assembly should use all reads during its construction. We can assess the accuracy of the assembly by the number of reads that mapped back to the assembly. To do this, we will align the reads to the assembled transcripts using Bowtie2.

First, we have to build a bowtie index:

    bowtie2-build Trinity.fasta Trinity

Then we perform the alignment (example for paired-end reads) to just capture the read alignment statistics.

    bowtie2 -q -p 24 -x norm -1 ${left} -2 ${right} | samtools view -bS - > Trinity.bam

A good assembly should have a majority of the reads (~70-80%) mapping back to the assembly.

The submission script we used to run bowtie:
    #!/bin/bash

    #PBS -l walltime=10:30:02
    #PBS -q smp
    #PBS -l select=1:ncpus=24
    #PBS -N bowtie
    #PBS -o bowtie_out
    #PBS -e bowtie_err
    #PBS -M your.own@email.com
    #PBS -P <your project code>

    module add chpc/BIOMODULES
    module add  bowtie2/2.3.2
    module add samtools/1.3.1

    cd $PBS_O_WORKDIR

    left="/home/rswanepoel/lustre/training/riaan/CHPC_transcriptome_assembly_tutorial/RNASEQ_data/left.fq"
    right="/home/rswanepoel/lustre/training/riaan/CHPC_transcriptome_assembly_tutorial/RNASEQ_data/right.fq"

    bowtie2-build Trinity.fasta Trinity
    bowtie2 -q -p 24 -x Trinity -1 ${left} -2 ${right} | samtools view -bS - > Trinity.bam

## Assessing the completeness of the assembly

The completeness of an assembly is defined as the percentage of reference transcripts that is covered by all assembled transcripts. This can be measured by the number of reconstructed full length transcripts as well as the number of Ultra Conserved Orthologs (UCOs) recovered within the assembly, i.e. the number of well-conserved genes shared by a lineage (Parra et al., 2007; Simão et al., 2015).

We can assess the recovery of UCOs using the BUSCO package (Simão et al., 2015):

    python3 BUSCO.py -i Trinity.fasta -o Trinity -l /mnt/lustre/bsp/busco/saccharomyceta_odb9/ -m tran -c 24

Additionally, we can also count the number of reconstructed full-length or near full-length transcripts with BLAST hits to a reference transcript set. 

Luckily the CHPC already has some reference databases we can use. These are located in the /mnt/lustre/bsp/NCBI/BLAST directory.
We then perform the BLAST against the swissprot database:

    blastx -query Trinity.fasta -db /mnt/lustre/bsp/NCBI/BLAST/swissprot -out blastx.outfmt6 -evalue 1e-20 -num_threads 24 -max_target_seqs 1 -outfmt 6

Lastly, we assess the number of near full-length transctipt hits.

    $TRINITY_HOME/util/analyze_blastPlus_topHit_coverage.pl blastx.outfmt6 Trinity.fasta /mnt/lustre/bsp/NCBI/BLAST/swissprot.fasta