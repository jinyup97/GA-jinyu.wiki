All the methods I have used for this project were basically in my project plan. Here I will write down biological interpretations and conclusions of my results.

We have PicBio DNA reads of durian Musang King. We use CANU to assemble the PacBio reads. I chose scaffold 6 to do the assembly. And I will keep using this scaffold for subsequent analysis. After running CANU, I got a report file which contains the histogram of read lengths, the histogram or k-mers in the raw and corrected reads, the summary of corrected data, summary of overlaps, and the summary of contig lengths.
[CANU report](https://github.com/jinyup97/GA-jinyu/blob/32fee5c96ebfe7377ff1baca42d2cc8e9e718f26/pacbio.report)

I also got an output fasta file called "pacbio.contigs.fasta", which I would use it to do assembly correction. First I did quality check of Illumina reads by fastqc.[fastqc report of illumina reads](https://github.com/jinyup97/GA-jinyu/blob/ac5cff592178dab88a6852c88e315e79c2ee88d2/SRR6058604_scaffold_06.1P_fastqc.html) From the report, we know the quality of reads is very good. So we don't need to do Trimmomatic now. Then I use bwa to map Illumina short reads to the file "pacbio.contigs.fasta". I got a sam file. In oder to run Pilon, I made an index bam file by using samtools. Then I run Pilon to polish assembly with CANU output fasta file and bam file which was the result of short Illumina reads mapping. I named the output file of Pilon "pilon_polished.fasta". This file would be the final output of the assembly. 

Before we did any further, we need to assess the quality of assembly. I downloaded fasta and gff3 files of my scaffold from NCBI and ran QUAST with them. N50 of my assembly is 447291, which looks pretty good.
[QUAST report](https://github.com/jinyup97/GA-jinyu/blob/ac5cff592178dab88a6852c88e315e79c2ee88d2/report.html)

From raw data, we have trimmed and untrimmed RNA sequences. I used trimmed sequences to run subsequent analysis. And I tried to use Trimmomatic to trim untrimmed data. There is a [fastqc report of untrimmed RNA data](https://github.com/jinyup97/GA-jinyu/blob/ac5cff592178dab88a6852c88e315e79c2ee88d2/untrimmed_SRR6040095_scaffold_06.1_fastqc.html). There is a [fastqc report of RNA data](https://github.com/jinyup97/GA-jinyu/blob/ac5cff592178dab88a6852c88e315e79c2ee88d2/output_forward_paired_R1_fastqc.html) after Trimmomatic. I used Trimmomatic to get rid of Illumina adapters. The per base sequence quality improved.

Then we need to do structural and functional annotation. I chose BREKER for structural annotation. But BREKER requires RNA bam files, we only have RNA fastq files. Therefore, I should map RNA sequences to the assembly with STAR first and set output format as bam. When we got RNA bam files, I input them and Pilon-polished fasta file to BREKER to do the structural annotation. I got GTF file which contains all the annotations of genes. For doing structural annotation, I used eggnog mapper which could only input protein fasta file. So I use a perl script called gtf2aa.pl in AUGUSTUS scripts to covert gtf file to protein fasta file. 

Finally, I was going to do differential analysis. I have RNA bam files that got from STAR before. I would use them and gtf file from BREKER to run HTseq in order to get reads count from each transcriptome. From raw data, we have transcriptome from two cultivar Musang King and Monthong. For transcriptome of Musang King, they are from leaf, root, stem and aril. And all transcrpitome of Monthong is from aril. So for differential analysis with DEseq2, I did different comparison within cultivars and within organs. 

* Differential analysis in aril between Musang King and Monthong. Genes that express different most significantly.
> * g1217+ F-box kelch-repeat protein
> * g3158- Clp protease-related protein At4g12060
> * g1218+ F-box kelch-repeat protein
> * g1216+ N/A
> * g378+  translation initiation factor activity

* Differential analysis in Musang King between stem and aril . Genes that express different most significantly.
> * g2364 Oleosin 18.5
> * g1342 thaumatin-like protein
> * g4798 invertase inhibitor
> * g4537 Domain of unknown function (DUF4228)
> * g1217 F-box kelch-repeat protein

* Differential analysis in Musang King between leaf and aril . Genes that express different most significantly.
> * g2364 Oleosin 18.5
> * g1342 thaumatin-like protein
> * g1217 F-box kelch-repeat protein
> * g4580 21 kDa protein-like
> * g1218 F-box kelch-repeat protein

* Differential analysis in Musang King between root and aril . Genes that express different most significantly.
> * g2364 Oleosin 18.5
> * g1342 thaumatin-like protein
> * g1217 F-box kelch-repeat protein
> * g5009 Late embryogenesis abundant protein
> * g4537 Domain of unknown function (DUF4228)

We know the special oder of durian is from the aril. So I guess the proteins which express more in aril than other parts are somehow related with the oder. I think F-box kelch-repeat protein and thaumatin-like protein are most possible protein that affect the smell of durian.
