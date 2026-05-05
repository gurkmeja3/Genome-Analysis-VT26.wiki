**2026/04/10**
Project plan finished.

**2026/04/13**
Set up structure of directory. Created a soft link from the course directory containing the raw reads to my directory under the subfolders data/raw_data. Started the phase Reads preprocessing by an initial quality control of the Illumina reads (short-reads and transcriptomic reads) using the software FastQC allocating 2 cores and 2 hours. Trimmed the Illumina reads (short-reads and transcriptomic reads) using Trimmomatic/0.39-Java-17 using a sliding window (4:15), a minimum length filter of 36bp, a minimum quality of 3 for the leading and trailing ends and using the standard quality encoding phred33. 2 cores and 6 hours where alocated.

**2026/04/14**
Trimmomatic Slurm job failed because of not enough time alocated. Resent slurm job with 12 hours alocated.  

**2026/04/15**
Trimmomatric Slurm job failed due to insignificant time alocated. Decide to only trim genomic illumina reads with same parameters. Initial quality control of Nanopore long-reads using FastQC allocating 2 cores and 30 minutes. Trimming of Nanopore long-reads using NanoFilt, 2 cores and 30 minutes. Reorganized local directory for good structure. Second quality control of genomic reads using FastQC. 

**2026/04/16**
Redid trimming of genomic illumina short-reads due to previous trimming producing insufficent files (2 cores, 5 hours). Started the phase of Genome Assembly by first genome assembly with Flye (2 cores, 40 hours). Wrote script for short-reads mapping and genome polishing using Pilon. Updated wiki about methods in phase Reads Preprocessing. 

**2026/04/18**
Polished genome assembly with Pilon, took 1 hour with 2 cores. 

**2026/04/20**
Evaluated polished genome assembly using BUSCO and QUAST, took 4 minutes using 2 cores. Updated wiki about methods in phase Genome Assembly.

**2026/04/23**
Masked the genome using first RepeatModeler and a generated de novo database from the polished assembly (took 1h05, 2 cores), and secondly RepeatMasker (took 8 minutes, 2 cores).

**2026/04/27**
Mapping of transcriptome reads to the masked genome using HISAT2 (took 1h10min with 2 cores). 

**2026/05/04**
Structural annotation performed using BRAKER3, took 7h using 2 cores. 

**2026/05/05**
Functional annotation using eggNOG-mapper. Also featureCounts. 