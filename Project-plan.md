This is the project plan!  
  
The goal of this project is to reanalyze a subset of the data used for the study in the article Metabolic Roles of Uncultivated Bacterioplankton Lineages in the Northern Gulf of Mexico "Dead Zone" by Thrash et al, published in 2017, in a similar way as the data originally was analyzed. Due to this, the project has the same questions to answer as the original study did: 

There will be a number of steps to be performed, and each step will be linked to a specific date that serves as a checkpoint, a time when the specific step should have been performed. Information about each step, along with the timeplan for them, is below.
  
April 6th: Make this project plan. It's important to plan out each step so the project is finished in time.  
  
April 14th: Reads quality control. This will be done with FastQC and take less than half an hour.  

April 14th: Trimming. This should be done with Trimmomatic and take less than an hour, as most reads should already have been trimmed. After this step, quality control will once again be performed.
  
April 15th: Assembly. This step will perform a metagenome assembly through the program Megahit. This step should take roughly 6 hours.

April 16th: Assembly assessment. This step should take less than an hour and will be done through Quast.
  
April 20th: Binning. The assembled metagenomes will be binned through the program Metabat. This step should take less than an hour.

April 28th: Binning assessment. This step should take roughly 2 hours and will be done with CheckM.

April 28th: Annotation. The metagenomes will be annotated. This will be done through Prokka and should take roughly an hour.

April 29th: Mapping. This step will map the data using BWA. This step should take 4-6 hours.

May 4th: Phylogenetic placement of bins. This will be done with the software Phylophlan and should take around 6 hours.

May 17th: Expression analysis. This step will perform a analysis of expression between the bins. This will be done in R through the package DESeq2.  
  
The data that will be used for this project will be metagenomic data of bacterioplankton; specifically DNA and the 16S rRNA sequences. The data was gathered from samples near the bottom of the ocean, at sites ranging from 8 to 30 meters deep, at the oxygen minimum.  
  
The data will be organised in different folders - the raw data will be in one folder, untouched, and data currently being worked with will be in another folder. Results from analyses will be in one folder and metadata, stored as spreadsheets, will be in one folder. Big data files will be compressed, as the storage space is limited, and data will be deleted when it no longer serves a purpose. Code will be stored in this GitHub repository.