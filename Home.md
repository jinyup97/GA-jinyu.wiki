● What is the aim of your project? What question(s) do you want to answer with your research?
● What type of analyses will you perform in order to answer these questions? And in which order? Which softwares will you use? Are there any time bottlenecks? If so, can you identify any analyses that will require longer times?
● What is the time frame for your project? Can you define some time checkpoints for when you should have finished certain analyses? When do you need to have finished running all the softwares so you can start to analyze the data?
● What types of data will you be handling? How much space do you need in order to store the data? (You might not know that in advance, but pay attention to this as you work and manage your available space!)
● How will you organize your data? (see “Project Organization”)

The aim of my project is to do a draft whole-genome assembly of the Durian Musang King cultivar. I want to know what genes associate with ripening and oder of Musang King durian. The data I will use is PacBio single-molecule long reads. So I will choose CANU to do genome assembly. 


Basic analyses:
● Reads preprocessing: trimming + quality check (before and after)
● Genome assembly of PacBio reads.（CANU）
● Correct the assembly with Illumina reads. (Pilon)
● Assembly quality assessment.
● Structural and functional annotation.（RepeatMasker）
● Differential expression analyses. (Deseq2)
Extra analyses:
● Assembly with different parameters.
● Assembly evaluation with more than one method.
● Deeper analyses of differential expression analyses: e.g. different comparisons.
● Transcriptome assembly.

