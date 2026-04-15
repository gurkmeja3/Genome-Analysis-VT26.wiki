**2026/04/10**
Project plan finished.

**2026/04/13**
Set up structure of directory. Created a soft link from the course directory containing the raw reads to my directory under the subfolders data/raw_data. Started the phase Reads preprocessing by an initial quality control of the Illumina reads (short-reads and transcriptomic reads) using the software FastQC allocating 2 cores and 2 hours. Trimmed the Illumina reads (short-reads and transcriptomic reads) using Trimmomatic/0.39-Java-17 using a sliding window (4:15), a minimum length filter of 36bp, a minimum quality of 3 for the leading and trailing ends and using the standard quality encoding phred33. 2 cores and 6 hours where alocated.

**2026/04/14**
Trimmomatic Slurm job failed because of not enough time alocated. Resent slurm job with 12 hours alocated.  