# Introduction 

Up until now, we've been preparing our data - assembling reads into contigs, calculating coverage, predicting genes, and estimating taxonomy. But we still have one big challenge: **our contigs are a jumbled mixture from many different organisms**. It's like having puzzle pieces from a dozen different puzzles all mixed together in one box.

**Binning** is the process of grouping contigs that likely belong to the same organism based on their characteristics. Think of it as sorting those mixed puzzle pieces back into their original boxes. Each "bin" represents our best attempt at reconstructing a single microbial genome from the metagenomic data.

We use two main types of information:

1. **Sequence composition (tetranucleotide frequency & GC content):** Contigs from the same organism tend to have similar DNA patterns. Different organisms have different "genomic signatures" - some prefer certain combinations of four nucleotides (tetranucleotides), and some have higher or lower GC content (percentage of G and C bases).

2. **Coverage patterns:** In a given sample, contigs from the same organism should have similar coverage depth. If organism A is twice as abundant as organism B, all of organism A's contigs should have roughly twice the coverage of organism B's contigs.

When contigs cluster together based on *both* sequence composition *and* coverage, there's a strong likelihood they come from the same genome!

# Launching the interactive interface

To start the manual binning interface, run:
```bash
anvi-interactive -p PROFILE/PROFILE.db -c contigs.db
```

**What this does:**

- `-p PROFILE/PROFILE.db`: Your profile database (coverage information, taxonomy, clustering)
- `-c contigs.db`: Your contigs database (sequences, genes, annotations)

And now, click `Draw`.

<img width="1000" height="400" alt="image" src="https://github.com/user-attachments/assets/8e103f70-f7f0-4b2e-b472-a624d1cfd7c7" />

**What you'll see**: 
- **Central visualization:** A circular dendrogram illustrating how contigs group together based on their sequence composition. Each contig is represented as a branch in this dendrogram. Contigs with similar genomic signatures are thus placed near each other on the dendrogram.
- **Layers (rings):** Different data types displayed as concentric rings around the dendrogram
  - Contig length
  - Coverage depth (how abundant each contig is)
  - GC content (percentage of G and C nucleotides)
  - Taxonomy (ribosomal predictions)
- **Interactive controls:** Left sidebar for adjusting visualization settings, selecting contigs, and creating bins
