# RNA-Seq Analysis of Hepatocellular Carcinoma (GSE183947)
Differential Gene Expression (DGE) analysis and functional enrichment of Hepatocellular Carcinoma (HCC) using PyDESeq2 and GSEApy on the GSE183947 dataset.

## Overview
This project performs a comprehensive bioinformatic analysis of RNA-Seq data from **GSE183947**. The dataset includes 30 pairs of hepatocellular carcinoma (HCC) tissues and their corresponding normal tissues. The goal is to identify Differentially Expressed Genes (DEGs) and understand the biological pathways driving cancer progression.

## Analysis Pipeline
1.  **Data Preprocessing**: Loading FPKM normalized data and preparing metadata for matched-pair analysis.
2.  **Differential Expression**: Utilizing `PyDESeq2` to model count data and identify statistically significant genes (padj < 0.05, |log2FC| > 1).
3.  **Visualization**:
    * **Volcano Plots** to visualize significance vs. magnitude of change.
    * **MA Plots** to check for normalization biases.
4.  **Functional Enrichment**: Using `GSEApy` (Enrichr) to query KEGG and Gene Ontology (GO) databases.

## Key Findings
* Identification of significant up-regulation in genes associated with the **Cell Cycle** and **DNA Replication** (e.g., CDC27, TACC3).
* Pathway analysis confirms a high proliferative signature characteristic of HCC.

## Tech Stack
* **Language**: Python 3.x
* **Environment**: Google Colab
* **Libraries**: `Pandas`, `NumPy`, `Matplotlib`, `Seaborn`, `PyDESeq2`, `GSEApy`


