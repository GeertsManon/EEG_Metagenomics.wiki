# Introduction

You'll be working with real cave microbiome data from the Democratic Republic of Congo, specifically from the metagenomic sequencing of the sample **DRC_cave**. When you begin the practical, you'll have access to several key files, prepared for you to complete today's session. Understanding your input data is essential for interpreting the results in Anvi'o, so let's explore these files first before diving into Anvi'o. 

---

### 1. Assembly

**File name**: `contigs.fasta`

A **FASTA file** is a text format for storing DNA or protein sequences. In the context of assembly, it contains the reconstructed sequences (**contigs**) that the assembler created by piecing together overlapping reads. Each contig represents a continuous stretch of DNA sequence from the organisms in your sample. The file has a simple structure: header lines start with `>` and contain the sequence name, followed by lines of nucleotide sequence (A, T, G, C).

You can explore the first lines by typing `head contigs.fasta`:
```
>NODE_491_length_25924_cov_5.761993
GCGAAGGCAAGCCAGAGATCAGCGGCAGGACGACGGCGCAAACTTGATCGGCGCTGCG...
```

> **Question:** How many contigs are in the `contigs.fasta` file?
> 
> **💡 Tip:** Use `grep` to search for lines that start with `>` (the character that marks sequence headers in FASTA files). The pattern `^>` means "lines starting with >".
> 
> To find the right argument for counting lines, search the `grep` help page:
> ```bash
> grep --help | grep count
> ```
> Look for the option that prints only a count of matching lines.

### 2. Mapping Results: 

**File name**: `mappedReadsToContigs.bam`

A **BAM (Binary Alignment Map)** file is a compressed binary format that stores alignment information - essentially a record of where each sequencing read maps to the assembled contigs. After assembly, we map the original reads back to the contigs to determine coverage depth at each position. The BAM file records the position, orientation, and quality of each read alignment, enabling us to count how many reads support each base in the assembly.

Don't try to open the BAM file, as you need specific tools to read it. If you're curious, this is what it looks like: 

```
LH00478:262:22JHYLLT4:6:1202:33304:9012   1:N:0:TACACCAT+CAACGACT  145  bin.108_NODE_491_length_25924_cov_5.761993  1   44  12=1X138=  bin.108_NODE_4273_length_5132_cov_5.743352  4817  0     GCGAAGGCAAGCTAGAGATCAGCGGCAGGACGACGGCGCAAACTTGATCGGCGCTGCGACGCAACTCCAATCCGCGGTGCCCGTGGCCGCGCTCCACGTCGGGTTGAGGTGGATCGAGATCGAGCCCGTGGTGCCGATGGCGTCTTTGGAC  IIIIIIIIIIII-IIIIIIIIIIIIIIIIIIIIII9IIIIIII9IIIII9IIIIIIIII9IIIII9IIIIIIIII9II9IIIIIIIII-IIIIII9I9IIIIIIIIIIIIIIIIIIII9IIIIIIII9IIII9I99I9III-99IIIIIII  NM:i:1  AM:i:44
LH00478:262:22JHYLLT4:6:2293:31038:24141  1:N:0:TACACCAT+CAACGACT  163  bin.108_NODE_491_length_25924_cov_5.761993  11  45  151=       =                                           63    203   GCCAGAGATCAGCGGCAGGACGACGGCGCAAACTTGATCGGCGCTGCGACGCAACTCCAATCCGCGGTGCCCGTGGCCGCGCTCCACGTCGGGTTGAGGTGGATCGAGATCGAGCCCGTGGTGCCGATGGCGTCTTTGGACGACACGTGAA  IIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIII  NM:i:0  AM:i:45
LH00478:262:22JHYLLT4:6:1325:49181:7023   1:N:0:TACACCAT+CAACGACT  99   bin.108_NODE_491_length_25924_cov_5.761993  38  45  151=       =                                           142   255   GCAAACTTGATCGGCGCTGCGACGCAACTCCAATCCGCGGTGCCCGTGGCCGCGCTCCACGTCGGGTTGAGGTGGATCGAGATCGAGCCCGTGGTGCCGATGGCGTCTTTGGACGACACGTGAATGCTGCCTGTCGTCTCCACAGAGCCCG  IIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIII9IIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIII--IIIIII9IIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIII  NM:i:0  AM:i:45
LH00478:262:22JHYLLT4:6:1335:45985:8690   1:N:0:TACACCAT+CAACGACT  89   bin.108_NODE_491_length_25924_cov_5.761993  55  45  151=       =                                           55    0     TGCGACGCAACTCCAATCCGCGGTGCCCGTGGCCGCGCTCCACGTCGGGTTGAGGTGGATCGAGATCGAGCCCGTGGTGCCGATGGCGTCTTTGGACGACACGTGAATGCTGCCTGTCGTCTCCACAGAGCCCGTCGAAATGTACTTGGTC  IIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIII9II9I9IIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIII9IIII99I9-IIIIIIIIIIIIIIIIIIIIIIIII9IIIIII  NM:i:0  AM:i:0
LH00478:262:22JHYLLT4:6:2293:31038:24141  1:N:0:TACACCAT+CAACGACT  83   bin.108_NODE_491_length_25924_cov_5.761993  63  45  151=       =                                           11    -203  AACTCCAATCCGCGGTGCCCGTGGCCGCGCTCCACGTCGGGTTGAGGTGGATCGAGATCGAGCCCGTGGTGCCGATGGCGTCTTTGGACGACACGTGAATGCTGCCTGTCGTCTCCACAGAGCCCGTCGAAATGTACTTGGTCGATGCAAT  IIIIIIIIIIIIIIII9IIIIIIIIIIIIIIIIII-IIIIIIIIIIIIIII-IIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIII  NM:i:0  AM:i:45
LH00478:262:22JHYLLT4:6:2193:33029:21423  1:N:0:TACACCAT+CAACGACT  99   bin.108_NODE_491_length_25924_cov_5.761993  67  44  116=       =                                           67    116   CCAATCCGCGGTGCCCGTGGCCGCGCTCCACGTCGGGTTGAGGTGGATCGAGATCGAGCCCGTGGTGCCGATGGCGTCTTTGGACGACACGTGAATGCTGCCTGTCGTCTCCACAG                                     IIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIII9IIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIII                                     NM:i:0  AM:i:44
LH00478:262:22JHYLLT4:6:2193:33029:21423  1:N:0:TACACCAT+CAACGACT  147  bin.108_NODE_491_length_25924_cov_5.761993  67  44  116=       =                                           67    -116  CCAATCCGCGGTGCCCGTGGCCGCGCTCCACGTCGGGTTGAGGTGGATCGAGATCGAGCCCGTGGTGCCGATGGCGTCTTTGGACGACACGTGAATGCTGCCTGTCGTCTCCACAG                                     IIIIIIIIIIII9IIIIIIIIIIIIIIIIII9IIIII9IIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIII                                     NM:i:0  AM:i:44
LH00478:262:22JHYLLT4:6:1465:2942:7612    1:N:0:TACACCAT+CAACGACT  153  bin.108_NODE_491_length_25924_cov_5.761993  71  45  151=       =                                           71    0     TCCGCGGTGCCCGTGGCCGCGCTCCACGTCGGGTTGAGGTGGATCGAGATCGAGCCCGTGGTGCCGATGGCGTCTTTGGACGACACGTGAATGCTGCCTGTCGTCTCCACAGAGCCCGTCGAAATGTACTTGGTCGATGCAATGACGATGC  IIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIII9IIIIIIIIIIIIIIIIII  NM:i:0  AM:i:0
LH00478:262:22JHYLLT4:6:2418:9084:9923    1:N:0:TACACCAT+CAACGACT  163  bin.108_NODE_491_length_25924_cov_5.761993  73  45  151=       =                                           102   180   CGCGGTGCCCGTGGCCGCGCTCCACGTCGGGTTGAGGTGGATCGAGATCGAGCCCGTGGTGCCGATGGCGTCTTTGGACGACACGTGAATGCTGCCTGTCGTCTCCACAGAGCCCGTCGAAATGTACTTGGTCGATGCAATGACGATGCCC  IIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIII  NM:i:0  AM:i:45
LH00478:262:22JHYLLT4:6:1209:9084:2583    1:N:0:TACACCAT+CAACGACT  153  bin.108_NODE_491_length_25924_cov_5.761993  86  45  151=       =                                           86    0     GCCGCGCTCCACGTCGGGTTGAGGTGGATCGAGATCGAGCCCGTGGTGCCGATGGCGTCTTTGGACGACACGTGAATGCTGCCTGTCGTCTCCACAGAGCCCGTCGAAATGTACTTGGTCGATGCAATGACGATGCCCGAGATGCTCGTGC  IIIII9IIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIII9IIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIII-IIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIII  NM:i:0  AM:i:0
```

### 3. Coverage Information

**File name**: `readDepthPerContig.txt`

While the BAM file contains detailed position-by-position alignment information, a coverage statistics file provides summary metrics for each contig. Instead of storing millions of individual read alignments, it calculates useful statistics such as average coverage depth, the percentage of the contig covered by reads, and coverage variability. This makes it much easier to quickly assess the quality and reliability of each assembled contig.

You can explore the first lines by typing `head readDepthPerContig.txt`:
```
#ID                                         Avg_fold  Length  Ref_GC  Covered_percent  Covered_bases  Plus_reads  Minus_reads  Read_GC  Median_fold  Std_Dev
bin.108_NODE_491_length_25924_cov_5.761993  10.6976   25924   0.0000  100.0000         25924          938         946          0.6895   11           4.48
bin.108_NODE_668_length_20637_cov_5.036731  9.2982    20637   0.0000  100.0000         20637          651         651          0.6892   9            4.13
bin.108_NODE_772_length_18718_cov_4.492257  8.5586    18718   0.0000  100.0000         18718          548         545          0.7063   8            4.27
bin.108_NODE_825_length_17934_cov_5.022988  9.2294    17934   0.0000  99.8773          17912          561         559          0.6982   9            3.79
bin.108_NODE_859_length_17558_cov_4.708793  8.7689    17558   0.0000  99.7095          17507          512         527          0.6759   9            3.77
bin.108_NODE_875_length_17296_cov_4.594919  9.1415    17296   0.0000  100.0000         17296          544         542          0.6934   9            4.03
bin.108_NODE_914_length_16779_cov_5.444391  10.0901   16779   0.0000  99.5471          16703          570         578          0.6810   9            4.60
bin.108_NODE_925_length_16643_cov_6.533458  11.9507   16643   0.0000  100.0000         16643          674         680          0.6692   12           4.38
bin.108_NODE_971_length_16186_cov_5.473064  10.3193   16186   0.0000  99.4131          16091          562         569          0.6972   10           4.37

```

Key columns:
- **Avg_fold**: Average coverage depth (how many reads cover each base)
- **Length**: Contig length in base pairs
- **Covered_percent**: What percentage of the contig is covered by reads

> **Question:** Look at the coverage information for contig `NODE_36948_length_1277_cov_4.228314`:
> 
> a) What is the average fold coverage (Avg_fold) for this contig?  
> b) How many bases of this contig are covered by reads (Covered_bases)?
> 
> **💡 Tip:** Use `grep` to search for this specific contig in the `readDepthPerContig.txt` file. 
>

### 4. Anvi'o Database:

**File name**: `contigs.db`

The `contigs.db` is a SQLite database created by Anvi'o to organize all analysis results in a structured, queryable format. Currently, it includes the contigs from `contigs.fasta` and coverage data from `readDepthPerContig.txt`. During this session, we'll incorporate more information such as gene predictions, taxonomic annotations, and manual binning choices.



---

## What Makes This Data Special?

### 🌍 Geographic Novelty
First molecular investigation of cave microbiomes in the Democratic Republic of Congo

### 🔬 Taxonomic Novelty  
These caves harbor novel microbial lineages that haven't been described before in scientific literature, including rare phyla like Margulisbacteria and Patescibacteria

### 🧬 Methodological Rigor
Created using state-of-the-art bioinformatics pipeline:
- Quality filtering with fastp
- Assembly with metaSPAdes
- Read mapping with minimap2
- Coverage calculation with samtools

---

## Data Processing Pipeline

Here's how your data was created (don't worry, this was done for you!):
```
Raw Reads (DRC_cave sample)
    ↓
Quality Filtering & Trimming
    ↓
Metagenomic Assembly
    ↓
Mapping reads back to contigs
    ↓
Coverage calculation
    ↓
YOUR STARTING POINT: Unbinned contigs ready for manual binning in Anvi'o!
```

---

## Quick Data Exploration

Once you're logged into the VSC and have your environment set up, you can explore the data:
```bash
# Navigate to the data directory
cd /scratch/leuven/347/vsc34774/caves/2026_EEG/

# List all files
ls -lh

# Count how many contigs you have
grep -c "^>" contigs.fasta

# Look at the first few contigs
head -n 20 contigs.fasta

# Look at coverage statistics
head readDepthPerContig.txt | column -t

# Peek at the BAM file (requires SAMtools)
module load SAMtools libdeflate
samtools view mappedReadsToContigs.bam | head
```

---

## Your Mission: Manual Binning

**Remember:** The contigs in this dataset have **NOT been binned yet**!

Your task during the practical will be to:

1. **Visualize** all the unbinned contigs in Anvi'o's interactive interface
2. **Explore** coverage patterns and sequence composition (GC content, tetranucleotide frequency)
3. **Manually group** contigs that likely belong to the same genome into bins
4. **Assess** the quality and completeness of your bins
5. **Discover** which organisms are present in this cave ecosystem

Think of it like solving a jigsaw puzzle—except the pieces are DNA sequences, and you're reconstructing microbial genomes from scratch! 🧩

The contigs could belong to bacteria, archaea, or even multiple strains of the same species. Part of the challenge (and fun!) is figuring out which contigs belong together.

---

## Questions to Think About

As you work with this data, consider:

- Why might some contigs have higher coverage than others?
- What patterns in the data might indicate contigs belong to the same organism?
- How many different organisms do you think are present in this sample?
- How can you tell if a genome is nearly complete vs. very fragmented?
- What makes a "high-quality" genome bin?

We'll explore all of these during the practical session!

---

## Need Help?

If you have questions about the data or want to explore it before the practical:

📧 **Manon Geerts:** [manon.geerts@kuleuven.be](mailto:manon.geerts@kuleuven.be)

---

**Next:** Ready to visualize this data and start binning? Move on to the practical session guide! 🚀