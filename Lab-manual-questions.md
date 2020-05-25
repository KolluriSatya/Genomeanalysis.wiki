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


