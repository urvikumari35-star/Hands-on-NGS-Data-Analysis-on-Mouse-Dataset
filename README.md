## What is Next-Generation Sequencing (NGS)

Next-Generation Sequencing (NGS) is a high-throughput sequencing
technology that allows the simultaneous sequencing of millions of DNA
or RNA fragments. Unlike traditional sequencing methods, NGS enables
large-scale analysis of genetic material in a faster and more efficient
manner.

NGS is widely used to study gene expression, genetic variation, and
genome structure in different organisms.


## What Happens in Next-Generation Sequencing

In an NGS experiment, genetic material is first extracted from biological
samples. The DNA or RNA is then converted into sequencing libraries,
which are sequenced to generate large volumes of raw sequencing data.

These raw sequencing reads require computational processing and
bioinformatics analysis to extract meaningful biological information.

## Central Dogma of Molecular Biology

The central dogma of molecular biology describes the flow of genetic
information within a cell:

DNA → RNA → Protein

In RNA sequencing (RNA-seq), messenger RNA (mRNA) is sequenced to study
gene expression levels. By analyzing RNA-seq data, differences in gene
expression between biological samples can be identified.

## Hands-on Practical Session Overview

After understanding the basic concepts of NGS and the central dogma,
a hands-on practical session was conducted to apply these concepts to
real sequencing data.

During this session, publicly available mouse sequencing data was used
to perform step-by-step NGS data analysis using the Galaxy platform.
The focus was on learning how raw sequencing data is processed,
analyzed, and interpreted.

# Hands-on NGS Data Analysis Using Galaxy Platform

## Dataset Description and Experimental Design

Publicly available mouse sequencing data was obtained from the NCBI
Sequence Read Archive (SRA). A total of four samples were used for the
analysis.

Sample grouping:
- SRR1552444 and SRR1552445: Virgin mouse samples
- SRR1552446 and SRR1552447: Post-pregnancy mouse samples (18 days)

The objective of using these samples was to study differences in gene
expression between virgin and post-pregnant mice using NGS-based
analysis. <img width="340" height="197" alt="image" src="https://github.com/user-attachments/assets/fcab485f-5ca4-4e0c-a2a9-cc204eabe412" />


## Reference Genome

The mouse reference genome mm10 was used for read alignment and
downstream analysis.

## Hands-on NGS Data Analysis Workflow

The following steps were performed sequentially on the Galaxy platform
to process and analyze the sequencing data.

### Step 1: Quality Control of Raw Reads (FastQC)

FastQC was used to perform quality control analysis on the raw FASTQ
files obtained from NCBI. For each input FASTQ file, FastQC generated
two output files:

#### FastQC Output Files

1. Raw data file (.zip):
   This file contains all numerical data and images generated during
   the quality control analysis.

2. Web-based report (.html):
   This is a visual, user-friendly report that summarizes the quality
   metrics using plots and pass/warn/fail indicators. <img width="331" height="602" alt="image" src="https://github.com/user-attachments/assets/4fa5024b-8628-4f2a-9823-2e26e0f23144" />

#### Basic  Statistics

The Basic Statistics section provides general information about the
sequencing data, including file name, total number of sequences,
sequence length, and GC content.

In this dataset:
- Sequence length was uniform (100 bp)
- GC content was approximately 50%
- No sequences were flagged as poor quality

This indicates that the sequencing data is of acceptable overall
quality. <img width="594" height="402" alt="image" src="https://github.com/user-attachments/assets/7969ac28-d419-458b-893a-c013fa9f8cdf" />


#### Per Base Sequence Quality

This plot shows the distribution of quality scores across all bases at
each position in the read. Most bases showed high Phred quality scores,
with median values in the green region, indicating good base quality
across the read length. <img width="825" height="600" alt="image" src="https://github.com/user-attachments/assets/04902c53-89ac-42f4-bf4e-b7556ab80cac" />


#### Per Tile Sequence Quality

This analysis checks whether specific regions (tiles) of the sequencing
flow cell show lower quality. The uniform coloration observed indicates
no significant tile-specific quality issues. <img width="825" height="600" alt="image" src="https://github.com/user-attachments/assets/81ab1752-a737-4b09-a1b4-6f383d85fe98" />

#### Per Sequence Quality Scores

This plot represents the distribution of average quality scores per
sequence. The majority of reads show high mean Phred quality scores,
with a peak observed in the high-quality range. This indicates that most
reads are of good quality and suitable for downstream analysis. <img width="800" height="600" alt="image" src="https://github.com/user-attachments/assets/be019101-b27d-4815-9146-7db60c114a43" />



#### Per Base Sequence Content

This module checks the proportion of each nucleotide (A, T, G, C) at
each base position. Slight deviations at the beginning of reads were
observed, which is common in RNA-seq data due to library preparation
biases. <img width="825" height="600" alt="image" src="https://github.com/user-attachments/assets/30d187e7-fd89-4401-b414-0d779353c98e" />


#### Per Sequence GC Content

The GC content distribution was centered around 50%, which is consistent
with expected GC content for mouse RNA-seq data. Minor warnings in this
module are common and not considered problematic. <img width="800" height="600" alt="image" src="https://github.com/user-attachments/assets/14fcc68b-9b32-4488-99c0-98e8e48ea482" />

#### Per Base N Content

This module checks for the presence of ambiguous base calls (N) across
the read length. A warning was observed, indicating a small proportion
of N bases, which is common in sequencing data and does not significantly
affect downstream analysis. <img width="825" height="600" alt="image" src="https://github.com/user-attachments/assets/875fd8b5-ce9b-4117-b27f-3064bb9bb074" />

#### Sequence Length Distribution

This module examines the distribution of read lengths. All reads showed
a uniform sequence length, indicating consistent sequencing and no
unexpected read truncation. <img width="800" height="600" alt="image" src="https://github.com/user-attachments/assets/2f12245f-c656-4514-9a61-07d46a72d9f3" />



#### Sequence Duplication Levels

This module assesses the level of duplicated reads. The observed
duplication levels are expected for RNA-seq data, where highly
expressed genes can result in duplicated reads. <img width="800" height="600" alt="image" src="https://github.com/user-attachments/assets/6f8dba77-5c89-4192-8ba7-a304db6be978" />


#### Overrepresented Sequences

A small number of overrepresented sequences were detected at very low
percentages. No known adapter contamination was identified, suggesting
that these sequences are unlikely to affect downstream analysis. <img width="935" height="193" alt="image" src="https://github.com/user-attachments/assets/34b73108-4792-4e16-96d3-e8e700265b0a" />


#### Adapter Content

No significant adapter contamination was detected, indicating that the
raw reads are suitable for downstream processing. <img width="800" height="600" alt="image" src="https://github.com/user-attachments/assets/21ae7b0e-de3f-4a02-b616-c1b8a825f8ed" />


#### Overall FastQC Conclusion

The FastQC analysis indicated that the raw sequencing data is of good
overall quality. Minor warnings observed in certain modules are common
in RNA-seq data and do not prevent further analysis. Based on this
assessment, trimming and downstream processing were carried out.

### Step 2: Read Trimming (Trim Galore)

Trim Galore was used to remove adapter sequences and low-quality bases
from the raw reads. Trimming is typically performed after quality
assessment to improve read quality and ensure accurate downstream
analysis.

Based on the FastQC results, the raw sequencing data showed high overall
quality with minimal adapter contamination. Therefore, trimming was not
strictly required for this dataset. However, Trim Galore was still
performed as a standard preprocessing step to maintain consistency
across samples and remove any minor low-quality bases.
<img width="789" height="769" alt="image" src="https://github.com/user-attachments/assets/03330794-2a87-41db-a996-8305a21fd328" />


### Step 3: Post-trimming Quality Control (FastQC)
FastQC was performed again on the trimmed reads to verify the effect of
trimming on read quality. This step ensures that adapter sequences and
low-quality bases were successfully removed and that the overall quality
of the reads was maintained or improved.

The post-trimming FastQC results confirmed that the sequencing data
remained of high quality and was suitable for downstream alignment and
analysis.

### Step 4: Read Alignment (Bowtie)

After quality control and trimming, the cleaned sequencing reads were
aligned to the mouse reference genome (mm10) using the Bowtie aligner.
This step maps each read to its corresponding genomic location.

Read alignment is a critical step in RNA-seq analysis, as it allows the
identification of the genes from which the reads originate. The output
of this step is an alignment file that serves as input for downstream
gene quantification. <img width="1373" height="711" alt="image" src="https://github.com/user-attachments/assets/36104ce1-3c1d-4d0d-a2a4-3c9a5423a8dd" />

### Step 5: Gene-level Quantification (featureCounts)

featureCounts was used to assign aligned reads to annotated genes based
on the reference genome annotation. This step quantifies gene expression
by counting the number of reads mapped to each gene.

The output generated a gene-level count matrix, which serves as the
input for differential expression analysis. 

featureCounts generated two output files for each sample: <img width="276" height="474" alt="image" src="https://github.com/user-attachments/assets/d5c77071-2448-41d1-8813-b3ec4ce7b0fd" />


1. Counts file:
   This file contains gene-level read counts and represents the
   expression level of each gene. These count files were used as input
   for downstream differential expression analysis. <img width="1348" height="771" alt="image" src="https://github.com/user-attachments/assets/16882a05-ae9c-4ec1-b522-b678ced97abc" />


2. Summary file:
   This file provides a summary of read assignment statistics, including
   the number of reads successfully assigned to genes and unassigned
   reads. <img width="1371" height="684" alt="image" src="https://github.com/user-attachments/assets/551cc5d9-747f-4bb2-85b9-a509edcf1335" />



 Result:
featureCounts successfully quantified gene expression for all four
samples. The generated count files were used for comparative analysis
between virgin and post-pregnancy mouse samples.

### Step 6: Differential Expression Analysis (DESeq2)

DESeq2 was used to perform differential gene expression analysis between
virgin and post-pregnancy mouse samples. The gene count data generated by
featureCounts was first normalized to account for differences in
sequencing depth across samples.

DESeq2 then performed statistical testing to identify genes showing
significant differences in expression between the two biological
conditions.

#### Normalized Counts

DESeq2 generated a normalized counts file, where raw read counts were
adjusted to account for differences in sequencing depth across samples.
These normalized values were used for downstream visualization and
comparative analysis. <img width="1355" height="731" alt="image" src="https://github.com/user-attachments/assets/df48affc-fcde-4690-a219-728d53f5f68e" />


#### DESeq2 Plots

DESeq2 generated diagnostic plots to visualize sample relationships and
expression variability. These plots helped assess clustering of samples
based on biological condition and overall data consistency. <img width="848" height="684" alt="image" src="https://github.com/user-attachments/assets/e250b524-700f-44b5-8aef-2196854cc34e" />


#### Differential Expression Results

The DESeq2 results file contained statistical output for each gene,
including log2 fold change and significance values. This file was used
to identify genes showing differential expression between virgin and
post-pregnancy mouse samples. <img width="1119" height="881" alt="image" src="https://github.com/user-attachments/assets/32a040eb-a33e-4248-a7b4-b5e14fc0f230" />



#### DESeq2 Summary

DESeq2 analysis successfully identified differences in gene expression
between virgin and post-pregnancy mouse samples. The normalized counts,
statistical results, and diagnostic plots together provided a reliable
framework for interpreting differential expression patterns.

### Step 7: Visualization (Heatmap)

A heatmap was generated using normalized gene expression values obtained
from DESeq2. The heatmap visualizes expression patterns across all four
mouse samples and allows comparison between virgin and post-pregnancy
conditions.

Hierarchical clustering was applied to both genes and samples, enabling
the identification of similarities and differences in expression
profiles.

## Overall Interpretation

The NGS analysis workflow successfully processed raw sequencing data
through quality control, alignment, quantification, and statistical
analysis. Comparative analysis revealed differences in gene expression
between virgin and post-pregnancy mouse samples, demonstrating the
effectiveness of RNA-seq in studying biological variation.

## Learning Outcomes

Through this hands-on analysis, the following skills were developed:

- Understanding the NGS workflow from raw data to biological insight
- Performing quality control using FastQC
- Preprocessing reads using Trim Galore
- Aligning reads to a reference genome using Bowtie
- Quantifying gene expression with featureCounts
- Conducting differential expression analysis using DESeq2
- Visualizing gene expression patterns using heatmaps

## Final Conclusion

This study demonstrates a complete NGS-based RNA-seq analysis pipeline
using publicly available mouse sequencing data. The workflow highlights
how next-generation sequencing can be used to compare gene expression
between biological conditions and provides practical experience in
bioinformatics data analysis using the Galaxy platform.

## Tools and Platforms Used

- Galaxy Platform
- FastQC
- Trim Galore
- Bowtie
- featureCounts
- DESeq2
- NCBI Sequence Read Archive (SRA)









