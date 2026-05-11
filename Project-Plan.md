
This project is based on the article "Chromosome-level genome assembly of _Niphotrichum japonicum_ provides new insight into heat stress responses in mosses" by Zhou et.al. published in Frontier in Plant Science, October 2023. The aim of the article is to analysis the heat tolerance mechanism of the moss _Niphotrichum japonicum_ from a bioinformatic perspective. The article performs a _de novo_ genome assembly, comparative genomic analysis with different mosses and a transcriptomic analysis.

## Objective
The project aim is to reanalyse the sequence data and recreate the general approach in the article by Zhou et.al. 2023 through analysis with selected methods, with the goal to get an practical introduction to bioinformatic tools for genome analysis. The genome analysis will be performed on chromosome 3. 

## Scope
The workflow of the project will consist of 4 main phases that include the basic analysis that should be performed:
1. **Reads preprocessing**. As raw-reads may contain low-quality bases, adapter contamination  and other technical difficulties, the reads will be trimmed and the quality will be evaluated. 
2. **Genome assembly**. Using long-reads, the genome will be assembled and polished with short-reads. Scaffolding will be done using Hi-C data and the assembly quality valuated.  
3. **Structural & functional annotations**. Different parts of the assembled genome such as repetative sequneces and gene-coding sequence will be identified using transcriptomic data.
4. **Differential expression analysis**. By mapping the transcriptomic reads agains each gene, the amount can be determined and the gene expression can consequently be compared between different samples. 

Additionally, the workflow diagram explains the methodology in more detail, where each step of the analysis is represented as well as the software utilized. The in- and output data is displayed by the arrows.


<img width="790" height="791" alt="Namnlöst diagram drawio (2)" src="https://github.com/user-attachments/assets/344cdb7b-bb77-46c0-99af-04627b7b4702" />



The most time consuming bottlenecks in the analysis are identified:
* Genome Assembly with _Flye_ - 24h
* Genome Polishing with _Pilon_ - 24h
* Structural Annotation with _BRAKER3_ - 24h

## Meta Data
This project utilizes the data from the article by Zhou et.al. 2023. The data was avalible at the National Genomics Data Center (BioProject accession number PRJCA017860). All data was derived from whole moss tissue (gametophyte) samples of the _N. japonicum_. The heat conditions for the trancriptomic analysis included four time gradients, in addition to a control sample. 

| Data Type | Technology|
| --- | --- |
| DNA Short sequence | Illumina |
| DNA Long sequence | Nanopore |
| RNA sequence | Illumina |

## Time Plan
The wiki will be continously updated with the methology as the analysis have been performed. 

| Date | Process | Status | Software | Estimated Time|
| --- | --- | --- | --- | --- | 
| 8/4 | Workshop - Github | Done | Github | 4h | 
| 10/4 | Deadline: Project plan | Done | Github | - | 
| 13/4 | Initial reads quality control | Done | FastQC | 1h | 
| 13/4 | Short-reads trimming | Done | Trimmomatic | 3h | 
| 14/4 | Final short-reads quality control | Done | FastQC | 1h | 
| 15/4 | Genome assembly | Done | Flye | 24h (2 core) |  
| 16/4 | Lab: Genome assembly | Done |  | 4h | 
| 16/4 | Mapping of short-reads| Done | BWA, Samtools | 4h (2 cores) |
| 16/4 | Genome Polishing | Done | Pilon | 24h (2 cores) |
| 20/4 | Genome assembly quality | Done | BUSCO| <15 min | 
| 20/4 | Genome assembly quality | Done | Quast| <15 min | 
| 20/4 | Genome assembly quality | Postponed | Mercury| <15 min | 
| 21/4 | Assembly Masking | Done | RepeatMasker | 8h (2 cores) | 
| 1/5 | RNA mapping | Done | HISAT2 | 20 min (16 cores) |
| 23/4 | Structural Annotation | Done | BRAKER3 | 24h (1 core) | 
| 24/4 | Functional Annotation | Done | eggNOG-mapper | 18h (1 core) | 
| 28/4 | Lab: Annotation | Done |  | 4h | 
| 1/5 | Read counting | Done | FeatureCounts| 12h (1 core) |
| 2/5 | Differential Expression | Done | DESeq2 in R | few minutes |
| 4/5 | Cloroplast Assembly and Annotation | Postponed | GetOrganelle | 2h (2 cores) |
| 4-11/5 | Wiki writing: Methods and Result | In progress... | Github |  |
| 11/5 | Lab: RNA mapping | Done |  | 4h | 
| 11-19/5 | Wiki writing: Discussion |  | Github |  |
| 19/5 | Lab: DE analysis |  |  | 4h | 
| 19-22/5 | Wiki writing: Finalize |  | Github |  |
| 22/5 | Deadline: Wiki |  | - | - | 
| 25/5 | Deadline: Presentation slides |  | - | - | 
| 26/5 | Project presentations |  | - | whole day | 

## Data Management
The project will be located on UPPMAX and organized into the directories _data_, _analyses_ and _code_. _data_ will contain soft links to the raw reads, the trimmed sequence data and the metadata. The _analyses_ will contain files related to the analyses, divided into sub-directories for each phase (e.g. `01_preprocessing`), and step of the analysis pipline (e.g. `fastqc_initial`). The subdirectories will be named according to which data has been analysed and with what software, the date when the analysis started will also be included. E.g. `analyses/01_preprocessing/fastqc_initial` will contain 3 directories `chr3_illumina_[date]`, `chr3_nanopore_[date]` and `transcriptomic_[date]`. _code_ will contain the code used to run the analyses. All files will have informative names where the version or date is included in the name. 

As the home directory on UPPMAX can only store up to 32 Gb, the big data will be compressed, accessible through another remote directory. 

