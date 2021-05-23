**Project Plan**

● What type of analyses will you perform in order to answer these questions? And in which order? Which softwares will you use? 
Are there any time bottlenecks? If so, can you identify any analyses that will require longer times?
● What is the time frame for your project? Can you define some time checkpoints for when you should have finished certain analyses? When do you need to have finished running all the softwares so you can start to analyze the data?
● What types of data will you be handling? How much space do you need in order to store the data? (You might not know that in advance, but pay attention to this as you work and manage your available space!)
● How will you organize your data? (see “Project Organization”)

The aim of my project is to do a draft whole-genome assembly of the Durian Musang King cultivar. We want to know what genes associate with ripening and oder of Musang King durian. The data we will use are PacBio single-molecule long reads and Illumina short reads. 
We will use CANU to assembly PacBio reads first. CANU can assemble PacBio and Oxford Nanopore sequences. And it will trim the input data automatically, so we do not need to trim the data before running CANU. Since PacBio data we used is quite big, we estimate CANU might will run at least 8 hours. We also have Illumina sequences of this durian. So after we run CANU, we should correct assembly with Illumina reads. First, we should map the Illumina reads to the pacbio assembly using bwa. Then we use Pilon to correct assembly. 
Reads preprocessing: trimming + quality check (before and after) software:fastq and Trimmomatic (illumina reads, dna and rna)


Assembly quality assessment. QUAST 
Structural and functional annotation. BREAKER (structural annotation) and eggnog mapper (functional annotation
Differential expression analyses. (1. Check quality of RNA seq. 2. Trim RNA seq. 3. Mapping RNA to assembly with star. 4. HTseq 5. Deseq2 )

