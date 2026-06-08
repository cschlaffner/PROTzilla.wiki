# Step Categories

Each step is assigned to one of the following four categories:
1. [Importing](https://github.com/cschlaffner/PROTzilla/wiki/Step-Documentation#importing): Loads external data into PROTzilla and converts it into the internal data structures.
2. Data Preprocessing: Cleans, filters, transforms, normalizes, or imputes data to prepare it for analysis.
3. Data Analysis: Applies statistical, machine learning, or visualization methods to extract insights from the prepared data.
4. Data Integration: Combines, maps, annotates, or links data from multiple sources to enrich or contextualize the analysis.

--- 

# Importing

Importing steps are the first stage in the workflow of every run in PROTZilla. In these steps, the program is provided with all the necessary data sets required in the following steps.

## Example Import

### Example Dataset Import

## Fasta Import

### Fasta Protein Sequence Import

## Metadata Import

### Metadata Import

### Metadata column assignment

## Peptide Import

### MaxQuant Peptide Import

## Protein Import

### DIA-NN Import

### MaxQuant Protein Groups Import

### MS Fragger Combined Protein Import

## PSM Import

### MaxQuant Evidence Import

---

# Data Preprocessing

Data preprocessing steps prepare imported data for downstream analysis by filtering, transforming, normalizing, imputing, simplifying, or removing problematic samples and features.

## Filter Peptides

### Filter Peptides: Existing Proteins
Removes all peptides whose protein ID is not found in the given protein dataframe.

### Filter Peptides: Existing Samples
Removes all peptides whose sample is not found in the given protein dataframe.

### Filter Peptides: PEP Threshold
Removes all peptides whose PEP value is greater than the selected threshold.

The PEP threshold indicates the probability that an identified peptide was assigned incorrectly. 
It is defined as:
$$\text{PEP} = P(\text{false positive identification} \mid \text{given hit})$$

The smaller the PEP value, the more reliable the peptide identification.

## Filter Proteins

### Filter Proteins: Missing Samples

### Filter Proteins: #Values / Group

### Filter Proteins: Specific IDs

### Filter Proteins: Keep n Most Significant

## Filter PSMs

### Filter PSMs: PEP Threshold

### Filter PSMs: Existing Proteins

### Filter PSMs: Existing Samples

## Filter Samples

### Filter Samples: Proteins / Sample

### Filter Samples: Missing Proteins

### Filter Samples: Sum of Intensities

## Filter Metadata

### Filter Metadata: Existing Samples

## Outlier Detection

### Outlier Detection: PCA

### Outlier Detection: Local Outlier Factor

### Outlier Detection: Isolation Forest

## Transformation

### Transformation: Log

### Transformation: Inversion

## Normalisation

### Normalisation: Z-Score

### Normalisation: Total Sum

### Normalisation: Median

### Normalisation: Width Adjustment

### Normalisation: Reference Protein

## Imputation

### Imputation: Min per Dataset

### Imputation: Min per Protein

### Imputation: Min per Sample

### Imputation: per Protein

### Imputation: kNN

### Imputation: Normal Dist. Sampling

## Simplification

### Group Replicates

---

# Data Analysis

Data analysis steps use the prepared data to perform statistical testing, machine learning, dimensionality reduction, clustering, classification, model evaluation, and visual exploration.

## Differential Expression

### Diff. Expression: ANOVA

### Diff. Expression: t-Test

### Diff. Expression: Linear Model

### Diff. Expression: Mann-Whitney Test

### Diff. Expression: Kruskal-Wallis Test

## PTM Differential Expression

### PTM Diff. Exp.: Mann-Whitney Test

### PTM Diff. Exp.: Kruskal-Wallis Test

## Plotting

### Volcano Plot

### Protein Coverage Plot

### Scatter Plot

### Clustergram

### Protein Quantification Plot

### ROC Curve Plot

### Precision Recall Curve Plot

## Clustering

### Clustering: KMeans

### Clustering: EM

### Clustering: HAC

## Classification

### Classification: Random Forest

### Classification: SVM

## Model Evaluation

### Classification Model Evaluation

## Dimension Reduction

### Dimension Reduction: t-SNE

### Dimension Reduction: UMAP

## Modification Quantification

### FLEXIQuant-LF

### MultiFLEX-LF

## Peptide Analysis

### PTMs per Sample

## PTM Visualisation

### PTM Visualisation: Overview Plot

### PTM Visualisation: Bar Plot

### PTM Visualisation: Details Plot

---

# Data Integration

Data integration steps enrich the analysis by connecting PROTzilla results with external biological knowledge, databases, gene mappings, and enrichment analysis resources.

## Enrichment Analysis

### GO Analysis (STRING API)

### GO Analysis (Enrichr API)

### GO Analysis (Offline)

### GSEA

### GSEA (Preranked)

## Database Integration

### Gene Mapping

## Gene Ontology Plots

### GO Results: Bar Plot

### GO Results: Dot Plot

## GSEA Plots

### GSEA Results: Dot Plot






