**To think about:**
**- What is the structure of a FASTQ file?**
**- How is the quality of the data stored in the FASTQ files? How are paired reads identified?**
**- How is the quality of your data?**
**- What can generate the issues you observe in your data? Can these cause any problems during subsequent analyses?**


FASTQ example:
@SEQ_ID
GATTTGGGGTTCAAAGCAGTATCGATCAAATAGTAAATCCATTTGTTCAACTCACAGTTT
+
!''*((((***+))%%%++)(%%%%).1***-+*''))**55CCF>>>>>>CCCCCCC65

FASTQ is a standard format for preserving biological sequences (usually nucleic acid sequences) and their sequencing quality information. The sequence and quality information are identified using an ASCII character. Pair-ended sequencing typically has two files. The first file has exactly the same number of lines as the second file, and the sequencing sequence is arranged in exactly the same order. In the first file, the description information ends with a "/1", indicating that it is one end of the pair-ended sequencing. The description information of the corresponding sequence at the same position/line number in the second file ends with "/2", indicating that it is the other end of the pair-ended sequence. The quality of Illumina DNA data is really good, but the Illumina RNA data is not that good. The results of fastqc of them were uploaded in html files. I think the adapters of Illumina methods could become a problem, it might effect the assembly. So I cut them off by Trimmomatic.

**To think about:**
**- How many reads have been discarded after trimming?**
**- How can this affect your future analyses and results?**
**- How is the quality of your data after trimming?**
**- What do the LEADING, TRAILING and SLIDINGWINDOW options do?**

1268 reads of SRR6040095_scaffold_06.1.fastq.gz have been discarded after trimming
If we do not trim our data, it might have some repeat sequences and low-quality fragments which will influence the accuracy of analysis.
After trimming, per base sequence quality of my data improved.
* LEADING Remove leading low quality or N bases 
* TRAILING Remove trailing low quality or N bases 
* SLIDINGWINDOW: x : y Scan the read with a x-base wide sliding window, cutting when the average quality per base drops below y

To think about:

**What information can you get from the plots and reports given by the assembler (if you get any)?**
* For example, in the report of canu, it has the histogram of read lengths, the histogram or k-mers in the raw and corrected reads, the summary of corrected data, summary of overlaps, and the summary of contig lengths.

**What intermediate steps generate informative output about the assembly?**
* Error correction, trimming and assembly.
> * Load read into read database  gkpStore
> * Count K-mer to calculate overlap between sequences
> * Calculate the overlap
> * Load overlap to overlap Database OVLStore
> * Complete specific analysis target according to READ and OVERLAPS


**How many contigs do you expect? How many do you obtain?**
* I got 735 contigs. I thought it should be more since the sequences are pretty long.

**What is the difference between a ‘contig’ and a ‘unitig’?**
* A unitig is a special kind of contig. Unitig is more accurate than contig.

**What is the difference between a ‘contig’ and a ‘scaffold’?**
* Contigs can be assembled to scaffolds.

**What are the k-mers? What k-mer(s) should you use? What are the problems and benefits of choosing a small kmer? And a big k-mer?**
* K-MERS refers to dividing reads into strings containing K bases. Generally, reads of M length can be divided into M-K +1 K-MERS.
If your reads are long enough and your coverage is high enough, the higher k-mer is preferred. For short reads like Illumina reads, short k-mer is preferred.

**Some assemblers can include a read-correction step before doing the assembly. What is this step doing?**
* During reads error correcting, the consistent sequence is selected from overlap to replace the original noise reads.

**How different do different assemblers perform for the same data?**
* Algorithms are different. Because the length of reads obtained by second-generation sequencing is short and contains less information, the completion of genome assembly requires a higher coverage. OLC algorithm is suitable for assembly of long reads and long sequences. The process of finding consensus sequence through the constructed OLC graph is actually a problem of finding Hamiltonian path, and the algorithm is very complex. If the OLC algorithm is adopted, the complexity and computation of assembly will be greatly increased. By using DBG algorithm, DBG graph is constructed through K-1 overlap relation, and contig sequence is obtained by looking for Euler path, which greatly simplifies the difficulty of assembly from the perspective of algorithm.

**Can you see any other letter apart from AGTC in your assembly? If so, what are those?**
* I don't see any, just ATCG and sequence name.

To think about:

**What do measures like N50, N90, etc. mean? How can they help you evaluate the quality of your assembly? Which measure is the best to summarize the quality of the assembly (N50, number of ORFs, completeness, total size, longest contig ...)**
* After reads assembly, different length of contigs can be obtained. A total contig length can be obtained by adding up all contig lengths. Then sort all the contigs from long to short, such as get Contig 1,Contig 2, Contig 3... ...... Contig 25. Add contigs with this order,When the length of the contigs is half the total length of the contig, the length of the last contig added is Contig N50. For example, when Contig 1+Contig 2+ Contig 3 +Contig 4= total length of Contig *1/2, the length of Contig 4 is ContigN50. Contig 50 can be used as a criterion for determining the quality of genome splicing results. N90 is the same but 90% of total contig length.

**How does your assembly compare with the reference assembly? What can have caused the differences?**
* The report is here[QUAST report](https://github.com/jinyup97/GA-jinyu/blob/ac5cff592178dab88a6852c88e315e79c2ee88d2/report.html). 
But NCBI does not have proper gff3 file of my scaffold, so the report might not be accurate. The report said genome fraction of my assembly is 97.8%, I guess it was good since most bases are aligned in the reference.

**Why do you think your assembly is better/worse than the public one?**
* I might not do more preprocessing work than the public one, like I didn't masking some repeat fragments.


To think about:
- What is the structure of a SAM file, and how does it relate to a BAM file?
> Sequence Alignment Map (SAM) is a text-based format for storing biological sequences aligned to a reference sequence. BAM is the binary format of SAM, so both formats are the same, except that BAM files take up less storage space and are faster to compute.


* > Col	Field	Description
* > 1	QNAME	Query (pair) NAME
* > 2	FLAG	bitwise FLAG
* > 3	RNAME	Reference sequence NAME
* > 4	POS	1-based leftmost POSition/coordinate of clipped sequence
* > 5	MAPQ	MAPping Quality (Phred-scaled)
* > 6	CIAGR	extended CIGAR string
* > 7	MRNM	Mate Reference sequence NaMe (‘=’ if same as RNAME)
* > 8	MPOS	1-based Mate POSistion
* > 9	ISIZE	Inferred insert SIZE
* > 10	SEQ	query SEQuence on the same strand as the reference
* > 11	QUAL	query QUALity (ASCII-33 gives the Phred base quality)
* > 12	OPT	variable OPTional fields in the format TAG:VTYPE:VALUE





