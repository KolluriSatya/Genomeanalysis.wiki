My results and discussion part are based on each analysis that performed.

BASIC ANALYSIS

READ QUALITY ASSESSMENT - FASTQC

Read quality assessment was performed on the data provided in the project. As a guide in understanding read quality I used [1].
PacBio


The figure[1], sequence quality is not that good. The long read PacBio raw reads typically has the low initial quality and they need the correction with shorter sequences[2]. The assembly is corrected with the illumina data.

ILLUMINA
 
Very good read quality in [2]. The correct PacBio assembly is used for correction.
RNASeq - Untrimmed

With the difference in read quality for the longer sequences[3]. The untrimmed reads in opted for the trimmed ones. Even if the trimming with trimmomatic analysis the quality of reads are probably would be that good as the authors of original paper did more extensive experimental of data to generate the trimmed sequences.

RNASeq - Trimmed



The read quality is good for transcriptomics analysis.

GENOME ASSEMBLY EVALUATION - QUAST



