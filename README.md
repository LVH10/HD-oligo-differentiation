# HD-oligo-differentiation
Code for the analyses of the bulk and single-cell RNA-seq data included in manuscript: Ferrari Bardile*, Van Horebeek* and colleagues. Precocious differentiation and morphological changes in Huntington disease human PSC-derived oligodendrocytes. Manuscript in preparation.

## File overview

### DESeq2_unsorted_pairwise.Rmd (in progress: final checks)
R code for the pairwise analysis of the bulk RNAseq data obtained from the unsorted cells.
Includes code for:
- Creation of DESeq objects
- Expression-based GO BP GSEA
- Global transcriptional changes and sample similarity
- DE results
- GSEA analysis using GO BP gene sets
- Manuscript figures and tables

### Seurat_single-cell.Rmd (in progress: final checks)
R code for the single-cell RNAseq analysis of unsorted cells.
Includes code for:
- Creation of Seurat object and QC
- Compositional analysis
- Cell-cycle scoring
- Marker genes
- Manuscript figures and tables

### DESeq2_O4sorted_pairwise.Rmd (in progress: final checks)
R code for the pairwise analysis of the bulk RNAseq data obtained from O4 sorted cells.
Includes code for:
- Creation of DESeq objects
- Global transcriptional changes and sample similarity
- DE results
- GSEA analysis using GO BP gene sets
- Protein-protein interaction analysis: file prep and processing of Python output (see notebook)
- Motif enrichment
- Manuscript figures and tables

### env_ppi.yml (final)
Conda environment used for protein-protein interaction analysis (see script in PPI_enrichment_all_contrasts.ipynb).

The environment can be recreated with:

  conda env create -f environment.yml

### PPI_enrichment_all_contrasts.ipynb (final)
Jupyter notebook with Python code for the protein-protein interaction analyses.
