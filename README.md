# Differential Gene Expression Analysis – GSE62232

This repository contains a transcriptomics analysis of hepatocellular carcinoma (HCC) using the public dataset GSE62232 from NCBI GEO.

## Dataset
- Organism: Homo sapiens
- Platform: Affymetrix Human Genome U133 Plus 2.0
- Total probes: ~54,675
- Comparison: Tumor vs Normal

## Methods
- Tool: GEO2R (limma)
- Multiple testing correction: Benjamini–Hochberg
- Significance threshold: adj.p < 0.05
- DEG cutoff: |log2FC| ≥ 1
- Replication with stricter threshold (|log2FC| ≥ 1.5)

## Results Summary
- Upregulated genes (|log2FC| ≥ 1): 1133
- Downregulated genes (|log2FC| ≥ 1): 21221
- Robust dominance of downregulation across thresholds

## Biological Insight
Findings indicate large-scale loss of hepatocyte metabolic function and activation of proliferation-related pathways, consistent with molecular characteristics of hepatocellular carcinoma.
