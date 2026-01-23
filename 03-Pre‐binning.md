# Introduction

Before we begin grouping contigs into bins, it's helpful to examine what is already in our assembly. Think of this as reconnaissance - we want to understand the types of organisms and genes we are working with before trying to reconstruct their genomes.

At this stage, we have thousands of contigs that could belong to dozens of different organisms. Before using coverage patterns and sequence composition to group them (the actual binning process), we can use gene-based methods to gain initial insights.

# Gene detection

**HMM (Hidden Markov Model)** sources are collections of statistical models that can recognize specific genes or protein families based on their sequence patterns. Gene detection using these models allows us to identify specific genes without knowing which organism they belong to. We'll use two particularly useful sets of genes:

1. **Single-Copy Core Genes (SCGs):** These are housekeeping genes that typically appear exactly once per genome across most bacteria and archaea. By detecting these genes now, we're setting ourselves up for **quality assessment** after binning. Here's why they're so powerful:
   - **Completeness estimation:** A complete bacterial genome should contain ~100-140 specific SCGs (depending on the marker set). If your bin has 120 out of 139 expected SCGs, it's ~86% complete.
   - **Contamination detection:** Because these genes should appear only once per genome, finding multiple copies suggests your bin contains sequences from more than one organism. If you find 2 copies of the same SCG, your bin is likely contaminated.

2. **Ribosomal RNA genes (rRNAs):** HMMs can also detect ribosomal genes (16S, 23S, 5S rRNA), which are excellent taxonomic markers. These genes are highly conserved but have just enough variation to distinguish different organisms.

_Why do this before binning?_ This pre-exploration gives us valuable context. If we know certain contigs contain ribosomal genes or specific SCGs, we can use that information to guide our manual binning decisions. More importantly, by running the HMM searches now, we ensure that when we create bins later, Anvi'o can immediately calculate completeness and contamination statistics based on the SCG profiles.

```
anvi-run-hmms \
    -c contigs.db \
    --num-threads 7
```

Now run: 
```
anvi-display-contigs-stats contigs.db 
```

> **Questions**: 
>
>   A) Which archaeal SCG is most frequently found, and how many times across all contigs? 
>
> **💡 Tip:** Hover over the bar plots.
>
>   B) How many times are bacterial and archaeal SecY proteins found across all contigs? Are any protist SecY proteins identified?
>
>   C) Which ribosomal gene is most frequently found across all contigs? 
>
>   D) What is the estimated number of genomes per domain in this dataset? 


# Gene annotation

While `anvi-run-hmms` simply *identifies* which SCGs are present in your contigs, `anvi-estimate-scg-taxonomy` takes it a step further by using those identified SCGs to *predict taxonomy*. It compares the SCG sequences in your data against a reference database of known organisms to estimate what taxonomic groups (domain, phylum, class, genus, species) your contigs belong to. Think of it this way: `anvi-run-hmms` tells you "here are the marker genes," while `anvi-estimate-scg-taxonomy` tells you "based on those marker genes, this looks like it belongs to *Pseudomonas*." The `--update-profile-db-with-taxonomy` flag stores these taxonomic predictions in your profile database so you can visualize them in the interactive interface.