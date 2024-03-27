Welcome to the GenomeProject wiki!

This Project page is with regards to Paper1 - [Zhang et al, 2017](https://bmcgenomics.biomedcentral.com/articles/10.1186/s12864-017-4299-9) for the Genome Analysis Course - MSc Bioinformatics Uppsala Univerisity

# Overview of the project
## - Goals
This Project, aims to reproduce the results of the given article, as a way to familiarize ourselves with bioinformatics tools and techniques that are being taught throughout the course.

Aim is to identify the genes responsible for the survival of _Enterococcus faecium_ in the blood serum of immunocompromised patients that have been infected.

## - Type of sample
The sample of the project we are analyzing, comes from the _Enterococcus faecium_ E745 Strain, a bacterium of interest
for the nosocomial infections in immunocompromised patients

## - Type of data
The analysis will be performed on a set of the original data used by the research team that authored the article

| Data  |      Organism    |Tissue| Growth Medium |  Tool |
|----------|:-------------:|:------:|:------:|:-------:|
| WGS| _Enterococcus faecium_ E745 | Rectal Swab|N/a|Illumina PacBio Nanopore|
| RNA-Seq |_Enterococcus faecium_ E745| N/a|BHI| Illumina|
| RNA-Seq |_Enterococcus faecium_ E745| N/a|Serum| Illumina| 
| Tn-Seq |_Enterococcus faecium_ E745| N/a|BHI| Illumina|
| Tn-Seq |_Enterococcus faecium_ E745| N/a|Serum| Illumina|
| Tn-Seq |_Enterococcus faecium_ E745| N/a|H_Serum| Illumina|

<sub><sup>BHI - Brain Heart infusion growth medium</sub></sup>

<sub><sup>Serum - Human Serum</sub></sup>

<sub><sup>H_Serum - Heat Inactivated Serum</sub></sup>
***
# Workflow - Analyses/Data
There is a draw.io file in the code section, (might make it work)
```mermaid
flowchart TD
A[Raw DNA Data] --> B{Trimming}
J[Raw RNA data] --> B
B --> |One| D[Trimmed DNA]
B --> |Two| E[Trimmed RNA]
```
***
# Time Frame
# Genome Analysis Project Timetable

| Date | Process         | Data Type              | Software     | Estimated Time | Status            |
|------|-----------------|------------------------|--------------|----------------|-------------------|
| 28-3 | Project Plan    | Tables/Wiki/Workflow  | github       | N/a            | Constantly updated |
| 30-3 | Reads Qc        | Illumina (DNA/RNA)     | FastQC       | 2 x 20mins     | TBD               |
| 2-4  | Trimming        | Illumina (DNA/RNA)     | Trimmomatic  | 2 x 2hr        | TBD               |
| 4-4  | Align           | Illumina (DNA/RNA)     | BWA          | 5hr (P.E.R.) - 20mins(S.R.) | TBD |
| 8-4  | G.Assembly      | PacBio – Illumina/Nanopore | Canu & Spades | 7hr (more)     | TBD               |
| 9-4  | Evaluation      | Fasta                  | Quast        | 30mins         | TBD               |
| 11-4 | Synteny Check   | Genome Assembly        | Blastn       |                | TBD               |
| 14-4 | Annotation      |                        | Prokka       | 30mins         | TBD               |
| 24-4 | RNA Trimming    |                        | FastQC       | 2 x 20mins     | TBD               |
| 2-5  | RNA mapping     |                        | BWA          | 1hr            | TBD               |
| 6-5  | RNA Read Counting|                       |              |                | TBD               |
| 8-5  | Diff.Expression | Count Features         | Hitseq       | 5hr (P.E.R.) - 20mins(S.R.) | TBD |
| 15-5 | Github Wiki     | Wiki pages             | github       | N/a            | TBD               |


