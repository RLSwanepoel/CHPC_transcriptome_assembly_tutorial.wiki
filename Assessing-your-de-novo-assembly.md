# Assessing your de novo assembly
In today's training session, we will continue with the Trinity assembly constructed in the previous tutorial. The session today is based on the Trinity assessment guide written by Brian Haas (https://github.com/trinityrnaseq/trinityrnaseq/wiki/Transcriptome-Assembly-Quality-Assessment). 

Once our assembly is complete, we want to know how 'good' it is. Assessment metrics generally fall into three categories, assessment of the contiguity, accuracy and completeness. We can assess the quality of our assemblies by:

* Computing the E90N50 transcript contig length - the contig N50 value based on the set of transcripts representing 90% of the expression data.
* Examining the RNA-Seq read representation of the assembly. Ideally, at least ~80% of your input RNA-Seq reads are represented by your transcriptome assembly. The remaining unassembled reads likely corresponds to lowly expressed transcripts with insufficient coverage to enable assembly, or are low quality or aberrant reads.
* Using BUSCO to explore completeness according to conserved ortholog content.
* Examining the representation of full-length reconstructed protein-coding genes, by searching the assembled transcripts against a database of known protein sequences.

## Assessing the contiguity of the assembly

## Assessing the accuracy of the assembly

## Assessing the completeness of the assembly
