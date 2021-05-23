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

What do measures like N50, N90, etc. mean? How can they help you evaluate the quality of your assembly? Which measure is the best to summarize the quality of the assembly (N50, number of ORFs, completeness, total size, longest contig ...)
N50: The shorter the contig together there will be the 50% of longer contigs in the assembly. The N50 value is higher then the assembly quality is very accurate and the genome size in making of the quality is compatible. The same principles are applied for N50, but for the 90% the shortest of those have the 90% of the assembly. The value cannot be gretaer than the N50. The total size, longest contig could always work as the estimates of the assembly quality. The longest vontig have shown the number of bases in the longest contig. If the genome is assembled with the presented sequences then it refers to completeness.

ANNOTATION - (EggNOGmapper & Maker2)

Why is it more difficult to do the functional annotation in eukaryotic genomes?
Eukaryotic genomes contain many non-coding DNA and also they are very large. The genes are spliced in numerous times of introns, much than the prokaryotes. There are also the gene duplications and pseudogenes usually lie in a same scale than those for prokaryotes.
I used Trinity in the beginning for my transcriptome assembly and also Trinity is used to perform de novo transcriptome assembly from the RNA-sequence data. 
To annotate the multiple gene callers and to create a consensus predictions I used Maker which involves both Maker1 and Maker2. Maker ran for quite a long time assembling more genes to predict. The steps are as follows:
Step 1 in maker with my genome assembly and reference transcritpome assembly.
Step 2 is to train the results based on step1.
Step 3 is to run MAKER with the trained results.
Step 4 is to train the AUGUSTUS a second time and to obtain fantom.
Step 5 is to run MAKER from the obtained step 4 results.

Mapping - (BWA & Tophat)

What potential issue can cause mRNA reads not to map properly to gene in the chromosome? Do you expect this to differ between prokaryotic and eukaryotic projects?
The difference between the prokaryotic and eukaryotic is that the mRNA is unspliced.

Post_mapping analysis -(SAM & Bowtie2)
What is the structure of a SAM file, and how does it relate to a BAM file?
SAM file: Sequence alignment mapping and is in the text-format for storing the sequences that are aligned to a reference sequences.
BAM file: The binary version of a SAM file is the BAM file.

Alignment using Star (Replacing Star in the place of maker)
I knew that because of not good results from the maker, I plan to annotate the reference genes from my obtained RNA sequences. For this, I use STAR which is very quick and that requires to trim the adapter and map the genome. The counting reads from the associated genes is further used in determining the differentially expressed genes which made my work little easy as the maker step provided the genes but not very well aligned. STAR created the genome index of reference genome and the RNA sequences,  and then aligned the genes. 

High-Throughput and Differential Expression- (Htseq and DeSeq)
Htseq provided the RNA read counts of the aril, stem, root and leaf regions. DESeq is obtained by visualizing the three major plots of MA-plot, PCA-plot and Heatmapp. The MA plot provided the differences between the Aril, leaf and stem. The PCA plot shows that the aril is most differentially expressed genes from the other grouped regions. This could be because of that aril is the part that obtained in later stages for the plant. Heatmap generated for the 20 most expressed genes that shows the likelihood of related genes within or among the different genes. 