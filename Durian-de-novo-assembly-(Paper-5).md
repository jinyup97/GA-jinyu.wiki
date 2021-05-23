**Project Plan**
● What is the aim of your project? What question(s) do you want to answer with your research?
● What type of analyses will you perform in order to answer these questions? And in which order? Which softwares will you use? 
Are there any time bottlenecks? If so, can you identify any analyses that will require longer times?
● What is the time frame for your project? Can you define some time checkpoints for when you should have finished certain analyses? When do you need to have finished running all the softwares so you can start to analyze the data?
● What types of data will you be handling? How much space do you need in order to store the data? (You might not know that in advance, but pay attention to this as you work and manage your available space!)
● How will you organize your data? (see “Project Organization”)

The aim of my project is to do a draft whole-genome assembly of the Durian Musang King cultivar. We want to know what genes associate with ripening and oder of Musang King durian. The data we will use are PacBio single-molecule long reads and Illumina short reads. So I will choose CANU to do genome assembly. 


Basic analyses:
Reads preprocessing: trimming + quality check (before and after) software:fastq and Trimmomatic (illumina reads, dna and rna)
Genome assembly of PacBio reads.（CANU）
Correct the assembly with Illumina reads. (1. mapping the short illumina reads to the pacbio assembly using bwa, 2. Use Pilon to correct the assembly.)
Assembly quality assessment. QUAST 
Structural and functional annotation. BREAKER (structural annotation) and eggnog mapper (functional annotation
Differential expression analyses. (1. Check quality of RNA seq. 2. Trim RNA seq. 3. Mapping RNA to assembly with star. 4. HTseq 5. Deseq2 )

