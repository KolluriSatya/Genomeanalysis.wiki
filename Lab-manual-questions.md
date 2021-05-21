Read Processing 
For the flexible read processing the trimmomatic tool is used for the Illumina analysis.
What do the LEADING, TRAILING AND SLIDING WINDOW options do?
Leading: From the beginning of the read it cuts the base with low quality score.
Trailing : From the end of read it cut the base with low quality score.
Sliding window: At every 13th position it cuts the fragment when the threshold is approacghed with quality score.

CANU - GENOME ANALYSIS
What intermediate steps generate informative output about the assembly?
Canu as hierarchical assembly generate, trim, assemble the corrected sequences while running the softwrae. 
When we run canu we can observe its assembly count like the length and the number of processing reads.

How many contigs did you expect? How many do you obtain?
As contigs are the part of scaffolds I expected 11 but in the analysis I obtained 745. 

What is the difference between a 'contig' and a 'unitig'?
A contig is a piece of continuous sequence with set of reads but no gaps.
A unitig is a special kind and high-confidence contig with a set of reads, overlaps and data.

What is the difference between a 'contig' and a 'scaffold'?
A scaffold is the small portion of genome sequence with corrected order without overlapping but contigs are contiguous length of genomic sequence. 

Some assemblers can include a read-correction step before doing the assembly. What is the step doing?
The read correction step includes the trimming and correction. These two steps of correcting reads increases the base accuracy and trimming removes the unwanted reads and thus increase the read quality.
 
Can you see any other letter apart from ATGC in your assembly? If so, what are those?
No I didn't see any other letters expect from ATGC.
But the different letters describe the stranger nucleotides, ambiguous peaks of their positions. Each nucleotide represents the different components of signals.

ASSEMBLY EVALUATION 
- What do measures like N50, N90, etc. mean? How can they help you evaluate the
quality of your assembly? Which measure is the best to summarize the quality of
the assembly (N50, number of ORFs, completeness, total size, longest contig ...)
N50: Is the shortest contig with together with all the longer contigs contain 50% of the assembly. The large the N50 value the higher the assembly quality. NGA50 is as same as N50 but normalized for expected genome size making it comparable between the assemblies. N90 has the same principles as N50 but instead of 90% they contain the assembly. The value has never been so large than the N50. Assembly quality assement: N50, total size and the longest contig could all work as estimates of assembly quality. Longest contig:shows the number of bases in the longest contig. completeness: completeness, refers more to how much of genome that has been sequences than what is assembled and thus does not evaluate the assembly per site.

ANNOTATION - (EggNOGmapper & Maker2)
Why is more difficult to do the functional annotation in eukaryotic genomes?
Eukaryotic genomes are generally larger and contain the non-coding DNA. Genes are spliced and there are often numerous introns, much more than prokaryotes. There are gene duplications and pseudogenes usually in a larger scale for prokaryotes.

MAPPING - (BWA  Tophat)
What potential issues can cause mRNA reads not to map properly to genes in the
chromosome? Do you expect this to differ between prokaryotic and eukaryotic
projects?
mRNA is unspliced.

POST-MAPPING ANALYSIS - (SAM-tools & BOWtie2)
What is the structure of a SAM file, and how does it relate to a BAM file?
SAM file: Sequence alignment map.
This file is for storing sequences aligned to a reference sequence. The BAM file is the binary version of SAM file.

READ COUNTING (HTSeq)
What is the distribution of the counts per gene? Are most genes expressed? How many counts would indicate that a gene is expressed?
To be carried out by the Deseq in the end is not so great as there were more than 1000 genes annotated by Maker2 on which the differentiation is based on. The performance of Deseq provided the graphs useful in expressing data, PCA-plot and Heatmap. 


