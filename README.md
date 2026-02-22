# Differential Gene Expression Analysis – GSE62232

This repository contains a transcriptomics analysis of hepatocellular carcinoma (HCC) using the public dataset GSE62232 from NCBI GEO.

## Methods
- Platform: Affymetrix Human Genome U133 Plus 2.0
- Tool: GEO2R (limma)
- Multiple testing correction: Benjamini–Hochberg
- Significance threshold: adj.p < 0.05, |log2FC| ≥ 1
- Replication with stricter threshold (|log2FC| ≥ 1.5)

## Results
- Significant downregulation dominates tumor samples
- Evidence of hepatocyte dedifferentiation
- Activation of proliferation-related genes

## Files
- DEG results (Excel)
- Report (PDF)
