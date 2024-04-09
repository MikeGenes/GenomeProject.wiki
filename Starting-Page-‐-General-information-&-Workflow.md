Welcome to the GenomeProject wiki!

This Project page is with regards to [Zhang et al, 2017](https://bmcgenomics.biomedcentral.com/articles/10.1186/s12864-017-4299-9) _RNA-seq and Tn-seq reveal fitness determinants of vancomycin-resistant Enterococcus faecium during growth in human serum_ for the Genome Analysis Course - MSc Bioinformatics Uppsala University
***
# Article/Study Goals
- Identify Genes that are responsible for the proliferation of _Enterococcus faecium_ in patient's blood, as it is a low nutrient environment
- Uncover the metabolic processes and/or mechanisms related to those genes and the fitness of the bacterium
- Provide possible novel targets for therapeutic methods
 
***
# Overview of the project
## Goals
This Project, aims to reproduce the results of the given article, as a way to familiarize ourselves with bioinformatics tools and techniques that are being taught throughout the course.

The objective is to identify the genes responsible for the survival of _Enterococcus faecium_ in the blood serum of immunocompromised patients that have been infected.

- Genome assembly, Evaluation, Differential expression

## Type of sample
The sample of the project we are analyzing, comes from the _Enterococcus faecium_ E745 Strain, a bacterium of interest for the nosocomial infections in immunocompromised (and other) patients.

## Data Information
The analysis will be performed on a set of the original data used by the research team that authored the article

| Data  |      Organism    |Tissue / Origin| Growth Medium |  Tool |Reads|
|----------|:-------------:|:------:|:------:|:-------:|:-----|
| WGS| _Enterococcus faecium_ E745 | Rectal Swab|N/a|Illumina|100 bp P_E |
| WGS| _Enterococcus faecium_ E745 | Rectal Swab|N/a| PacBio | Long Read |
| WGS| _Enterococcus faecium_ E745 | Rectal Swab|N/a| Nanopore| Long Read |
| RNA-Seq |_Enterococcus faecium_ E745| Organic Material|BHI| Illumina|100 bp P_E|
| RNA-Seq |_Enterococcus faecium_ E745| Organic Material|Serum| Illumina| 100 bp P_E|
| Tn-Seq |_Enterococcus faecium_ E745| Organic Material|BHI| Illumina| 50 bp S|
| Tn-Seq |_Enterococcus faecium_ E745| Organic Material|Serum| Illumina|50 bp S|
| Tn-Seq |_Enterococcus faecium_ E745| Organic Material|H_Serum| Illumina|50 bp S |

<sub><sup>BHI - Brain Heart infusion growth medium</sub></sup>,
<sub><sup>Serum - Human Serum</sub></sup>,
<sub><sup>H_Serum - Heat Inactivated Serum</sub></sup>,
<sub><sup>P_E - Paired Ends , S - Single end </sub></sup>
***
# Workflow - Analyses/Data
![Initial Workflow plan, Subject to change](https://github.com/MikeGenes/GenomeProject/blob/main/Genome_Analysis_workflow.drawio.png)


# Time Frame
# Genome Analysis Project Timetable

| Date | Process         | Data Type              | Software     | Estimated Time | Status            | 
|------|-----------------|------------------------|--------------|----------------|-------------------:|
| 28-3 | Project Plan    | Tables/Wiki/Workflow   | github - Draw.io  | N/a            | Constantly updated |
| 1-4 | DNA Reads Qc     | Illumina               | FastQC       | 2 x 20mins     | Complete - All data clean/trimmed already |
| 2-4  | Trimming DNA/RNA| Illumina               | Trimmomatic  | 2 x 2hr        | Complete         |
| 8-4  | G.Assembly      | PacBio – Illumina/Nanopore | Canu(g3) / Spades(g4/5) | 5h  | Complete |     
| 8-4  | G.Assembly Refinement | PacBio – Illumina | Bwa / Pilon | 2h  | Complete |          
| 9-4  | Evaluation      | Assembled Genomes      | Quast - All assemblies w/ Ref     | 60mins         | Complete   |        
| 9-4  | Annotation      | Assembled Genome / PacBio  | Prokka       | 30mins         | Complete          |
| 10-4 | Synteny Check   | Genome Assembly / Reference Genome        | MUMmerplot / Blastn-Artemis      |    | In progress|
| 12-4 | RNA mapping     | Genome Assembly & RNA Paired reads | BWA          | 20mins per file    | Complete          |
| 25-4 | Diff.Expression | Genome - aligned RNA reads     | Htseq              | 7hr              | In progress            |
| 30-4 | Diff.Expression | Count Features         | Deseq2      | 30mins(S) | TBD |
| 30-4 | Tn_Seq mapping  | Genome assembly & Tn_Seq reads Single        | BWA          | 20mins per file      | TBD          |
| 15-5 | Github Wiki     | Wiki pages             | github       | N/a            | In Progress               |

### Extra Analyses

● Plasmid identification

● SNP calling

● Evaluate antibiotic resistance potential

● Identify essential genes for growth in human serum based on the Tn-Seq data analysis

