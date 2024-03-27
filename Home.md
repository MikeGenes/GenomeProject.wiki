Welcome to the GenomeProject wiki!
This Project page is with regards to Paper1 - (add link to paper) for the Genome Analysis Course - MSc Bioinformatics Uppsala Univerisity

# Overview of the project
## - Goals
This Project, aims to reproduce the results of the given article, as a way to familiarize ourselves with bioinformatics tools and techniques that are being taught throughout the course.

## - Type of sample
The sample of the project we are analyzing, comes from the _Enterococcus faecium_ E745 Strain, a bacterium of interest
for the nosocomial infections in immunocompromised patients

## - Type of data
The analysis will be performed on a set of the original data used by the research team that authored the article

| Data  |      Organism    |Tissue| Growth Medium |  Tool |
|----------|:-------------:|:------:|:------:|:-------:|
| WGS| _Enterococcus faecium_ E745 | Rectal Swab| |Illumina PacBio Nanopore|
| RNA-Seq |_Enterococcus faecium_ E745| |BHI| Illumina|
| RNA-Seq |_Enterococcus faecium_ E745| |Serum| Illumina| 
| Tn-Seq |_Enterococcus faecium_ E745| |BHI| Illumina|
| Tn-Seq |_Enterococcus faecium_ E745| |Serum| Illumina|
| Tn-Seq |_Enterococcus faecium_ E745| |H_Serum| Illumina|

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

| Day       | Hours | Process/Task          | Status    | Data Type  | Software    | Estimated Time |
|-----------|-------|-----------------------|-----------|------------|-------------|----------------|
| 28/3      |  -    | Project plan/Github   | In Progress| Git/Wiki |  Github     |Constantly updated|
|  2/4      |  3    | Reads QC              | Incomplete | Illumina/Pac?/Nano?| FastQC | 30m|
|  8/4      |  -    | Preprocessing DNA/RNA | Incomplete | Illumina | Trimmomatic | 1h x 10(possibly more?) |
