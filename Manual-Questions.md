To think about:
- What is the structure of a FASTQ file?
- How is the quality of the data stored in the FASTQ files? How are paired reads identified?
- How is the quality of your data?
- What can generate the issues you observe in your data? Can these cause any problems during subsequent analyses?


FASTQ example:
@SEQ_ID
GATTTGGGGTTCAAAGCAGTATCGATCAAATAGTAAATCCATTTGTTCAACTCACAGTTT
+
!''*((((***+))%%%++)(%%%%).1***-+*''))**55CCF>>>>>>CCCCCCC65

FASTQ is a standard format for preserving biological sequences (usually nucleic acid sequences) and their sequencing quality information. The sequence and quality information are identified using an ASCII character. Pair-ended sequencing typically has two files. The first file has exactly the same number of lines as the second file, and the sequencing sequence is arranged in exactly the same order. In the first file, the description information ends with a "/1", indicating that it is one end of the pair-ended sequencing. The description information of the corresponding sequence at the same position/line number in the second file ends with "/2", indicating that it is the other end of the pair-ended sequence. The quality of Illumina DNA data is really good, but the Illumina RNA data is not that good. The results of fastqc of them were uploaded in html files. I think the index of Illumina methods could become a problem, it might effect the assembly. So I cut them off by Trimmomatic.

To think about:
- How many reads have been discarded after trimming?
- How can this affect your future analyses and results?
- How is the quality of your data after trimming?
- What do the LEADING, TRAILING and SLIDINGWINDOW options do?


LEADING Remove leading low quality or N bases 
TRAILING Remove trailing low quality or N bases 
SLIDINGWINDOW:x:y Scan the read with a x-base wide sliding window, cutting when the average quality per base drops below y

To think about:
- What information can you get from the plots and reports given by the assembler (if you get any)?
- What intermediate steps generate informative output about the assembly?
- How many contigs do you expect? How many do you obtain?
- What is the difference between a ‘contig’ and a ‘unitig’?
- What is the difference between a ‘contig’ and a ‘scaffold’?
- What are the k-mers? What k-mer(s) should you use? What are the problems and benefits of choosing a small kmer? And a big k-mer?
- Some assemblers can include a read-correction step before doing the assembly. What is this step doing?
- How different do different assemblers perform for the same data?
- Can you see any other letter appart from AGTC in your assembly? If so, what are
those?

To think about:
- What do measures like N50, N90, etc. mean? How can they help you evaluate the quality of your assembly? Which measure is the best to summarize the quality of the assembly (N50, number of ORFs, completeness, total size, longest contig ...)
- How does your assembly compare with the reference assembly? What can have caused the differences?
- Why do you think your assembly is better/worse than the public one?
- When running metaQuast for a metagenome, it may happen that very few contigs
map back to the reference genomes.
- Is this expected?
- Does that mean your assembly is bad? Why?
