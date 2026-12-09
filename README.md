# Final-Project

**Summary:**
This repository re-analyzes a published RNA-seq study of Parkinson's disease (PD) prefrontal cortex data (Dumitriu et al., 2016; GEO GSE68719).

**Data source:**

All data come from the NCBI Gene Expression Omnibus, series GSE68719: https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE68719

Samples: RNA-seq of prefrontal cortex (Brodmann area 9) from 73 male donors: 29 PD, 44 controls.
Paper: Dumitriu A, et al. BMC Medical Genomics 9:5 (2016). https://pmc.ncbi.nlm.nih.gov/articles/PMC4722694/

**How to run:**

Install the following packages:

install.packages(c("BiocManager", "tidyverse", "patchwork"))
BiocManager::install(c("limma", "edgeR", "org.Hs.eg.db"))

**list of packages to install:**

library(DESeq2)
library(org.Hs.eg.db)
library(tidyverse)
library (limma)
library(edgeR)

The exact package versions used are printed by sessionInfo() in the last cell of the notebook as well
