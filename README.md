# RNA-Seq Differential Expression Analysis: Zebrafish Embryogenesis

## 📌 Project Overview
This project presents an RNA-Seq data analysis pipeline to investigate differential gene expression in the early embryo of the zebrafish (*Danio rerio*). The main objective is to identify and characterize genes that are significantly upregulated or downregulated between two critical stages of development:
*   **Condition 1:** 2-cell stage (maternal control, before zygotic genome activation).
*   **Condition 2:** 6 hours post-fertilization (6 hpf, during zygotic genome activation and early gastrulation).

**Data Source:** Input data was provided as raw reads (fastq) for two biological replicates per condition, along with the reference genome (`Danio_rerio.Zv9.66.dna.fa`) and annotation file (`genes.gtf`).

---

## 🛠️ Methodology & Pipeline
The analysis was divided into two main stages: pre-processing/alignment in a Linux (WSL) environment, and statistical analysis in R (Windows environment).

### 1. Quality Control
Raw reads were assessed for quality. Based on the FastQC metrics, no trimming was required. The slight variance in the first 10-15 nucleotides is a known characteristic of RNA-Seq data (due to random hexamer priming) and did not affect alignment efficiency.

### 2. Alignment & Quantification
*   **Indexing & Alignment:** The reference genome was indexed, and reads were aligned using **STAR** (Spliced Transcripts Alignment to a Reference). To optimize memory usage for the specific genome size, the `--genomeSAindexNbases` parameter was adjusted to 11.
*   **Read Counting:** Aligned reads (BAM files) were quantified using **`featureCounts`** (from the Subread package) along with the `genes.gtf` annotation to count how many reads mapped to each gene. 
*   **Data Transfer:** Due to environment limitations, the resulting count matrix was transferred to a Windows environment for downstream R analysis.

### 3. Differential Expression Analysis
The statistical analysis was performed using the **`DESeq2`** package in R. 
*   A count matrix and metadata (describing the 2-cell and 6 hpf conditions) were imported.
*   The 2-cell stage was set as the reference level to observe gene activation/degradation by 6 hpf.
*   Results were sorted by adjusted p-value (`padj`) to identify the most significant differentially expressed genes (DEGs).

### 4. Visualization & Functional Annotation
The top 50 most significantly expressed genes were extracted. A heatmap was generated using the `gplots` package to visualize the expression patterns (z-scores) and hierarchical clustering of the samples. 
To identify the biological functions of the selected DEGs, their annotations were cross-referenced and verified using the following public databases:
*   [ZFIN (The Zebrafish Information Network)](https://zfin.org/)
*   [Alliance of Genome Resources](https://www.alliancegenome.org/)
*   [UniProt](https://www.uniprot.org/)

---

## 📊 Results & Biological Interpretation

The heatmap (`output_top50.pdf`) shows perfect clustering of biological replicates and a clear separation between the two developmental stages. Two distinct gene clusters are visible: maternal transcripts (silent by 6 hpf) and zygotic transcripts (activated by 6 hpf). 

Two genes from the top of the `result.txt` table were selected for detailed analysis:

### 1. Upregulated Gene: *bms1* (ENSDARG00000054154)
*   **Log2FoldChange:** +3.74 (Significantly upregulated at 6 hpf).
*   **Function:** BMS1 ribosome biogenesis factor. It encodes a GTPase involved in rRNA processing and ribosome assembly.
*   **Biological Context:** Following zygotic genome activation (ZGA), the embryo undergoes rapid cell division. The upregulation of *bms1* is biologically logical, as massive protein synthesis requires the rapid assembly of new ribosomes.

### 2. Downregulated Gene: *fmn2b* (ENSDARG00000061778)
*   **Log2FoldChange:** -4.35 (Most significantly downregulated by 6 hpf).
*   **Function:** Formin 2b. An actin-binding protein involved in cytoskeleton nucleation, normally expressed in the central nervous system.
*   **Biological Context:** This is likely a maternal transcript. It is required for cytoskeletal restructuring during the early cleavage divisions of the zygote. By 6 hpf, these divisions are complete, and the maternal mRNA undergoes degradation as part of the maternal-to-zygotic transition (MZT).

---

## 📁 Repository Structure
*Note: Due to GitHub file size limits, raw data (`.fq`), alignments (`.bam`), and genome indexes are not included.*

*   `result.txt` — DESeq2 differential expression results (sorted by `padj`).
*   `norm-matrix-deseq2.txt` — DESeq2 normalized count matrix.
*   `simple_counts.txt` — Raw read counts extracted from featureCounts.
*   `output_top50.pdf` — Heatmap of the top 50 differentially expressed genes.
*   `*_Log.final.out` — STAR alignment summary metrics.
*   `README.md` — Project documentation.
