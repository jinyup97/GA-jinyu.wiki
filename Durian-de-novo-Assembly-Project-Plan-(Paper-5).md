**Project Plan**

The aim of my project is to do a draft whole-genome assembly of the Durian Musang King cultivar. We want to know what genes associate with ripening and oder of Musang King durian. The data we will use are PacBio single-molecule long reads and Illumina short reads. 

We will use CANU to assembly PacBio reads first. CANU can assemble PacBio and Oxford Nanopore sequences. And it will trim the input data automatically, so we do not need to trim the data before running CANU. Since PacBio data we used is quite big, we estimate CANU might will run at least 8 hours. 

We also have Illumina sequences of this durian. So after we run CANU, we should correct assembly with Illumina reads. First, we should map the Illumina reads to the pacbio assembly using bwa. Then we use Pilon to correct assembly. 

When we get the sequences which are polished by Pilon, we need to use QUAST to assess the quality of the assembly. In order to run QUAST, we downloaded reference FastA and GFF files from NCBI. 

After checking the quality, we will do annotation. We choose BRAKER to do structural annotation and eggnog mapper to do the functional annotation. In oder to run BREKER we need to RNA bam files. But we only have fastq files, then we should use STAR to map RNA to the assembly which can output RNA bam files. Next, we use RNA bam files to run BREKER and run eggnog mapper.

Finally, we will do differential expression analyses. Since we have done STAR, we could just use the output bam files to run HTseq to count reads. And we will use DEseq2 to do differential expression analyses. 

Ideally, we will use fastqc and Trimmomatic do quality check and trimming Illumina data before and after every processing, but since we have trimmed data, we will only do Trimmomatic once for trimming RNA Illumina reads.

Time Frame
├── CANU 15/4
├── bwa 20/4
├── Pilon 28/4
├── QUAST 28/4
├── STAR 4/5
├── BREKER 11/5
├── HTseq DEseq2 17/5
└── eggnog 19/5

I will put all raw data in a file called "rawdata" and create different directories to store output files.(See below)

├── braker
├── bwa
├── canu
├── eggnog
├── fastqc
├── htseq
├── mummer
├── pilon
├── quast
├── rawdata
├── star
└── trinity




