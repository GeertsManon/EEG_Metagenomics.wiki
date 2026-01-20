# Introduction to Metagenomic Binning with Anvi'o

## Welcome!

This tutorial will teach you how to recover individual microbial genomes from complex environmental samples. We'll be working with real data from unexplored cave systems in Central Africa, where hundreds of different microorganisms live together in the ecosystem (in this case, water).

## The Big Picture: From Soup to Species

### What Problem Are We Solving?

Imagine you're studying a lake. You scoop up a bucket of water that contains hundreds of different types of bacteria and archaea, all mixed together. You want to understand:
- **What species are present?**
- **What can each species do?** (their genes and metabolic capabilities)
- **How are they related to known organisms?**

But here's the challenge: in that bucket of water, you have DNA from ALL of these organisms mixed together like alphabet soup. How do you separate them?

### The Traditional Approach: Growing Microbes in the Lab

Traditionally, microbiologists would:
1. Take the sample
2. Try to grow each microbe in the lab (cultivation)
3. Study each pure culture separately

**The problem?** Most microorganisms (>99% in many environments) cannot be grown in the lab! They have specific requirements we don't know how to recreate, or they depend on interactions with other microbes.

### The Modern Solution: Metagenomics

Instead of growing microbes, we can:
1. **Extract all the DNA** from the sample (the "metagenome" = DNA from all organisms combined)
2. **Sequence everything** using high-throughput sequencing
3. **Computationally separate** the DNA pieces by their organism of origin
4. **Reconstruct genomes** for organisms we've never grown in a lab!

This is called **culture-independent genomics** - studying organisms without culturing them.

## Step-by-Step: How We Get from Raw Data to Genomes

### Step 1: Sequencing (Already Done for You)

Modern sequencing machines generate millions of short DNA "reads" - typically 150-300 letters (base pairs) long. Think of these as torn-up pages from many different books, all mixed together.

**What we have:**
- Millions of short DNA fragments
- From hundreds of different organisms
- All mixed together

### Step 2: Assembly (Already Done for You)

A computer program tries to piece these fragments back together by finding overlaps - like doing a jigsaw puzzle with millions of pieces.

**Input:** Millions of short reads (150 bp each)  
**Output:** Longer sequences called "contigs" (or scaffolds) - typically hundreds to thousands of base pairs long

**Important:** The assembly doesn't separate organisms yet! We still have a mixed pile of DNA pieces, just longer pieces now.

**Example:**
```
Before assembly (reads):
ATGCGATCG...
    GATCGTAGC...
        TAGCGATGC...

After assembly (contig):
ATGCGATCGTAGCGATGC...
```

### Step 3: Binning (What This Tutorial Is About!)

Now comes the key challenge: **How do we figure out which contigs came from which organism?**

**Binning** is the process of grouping contigs that likely came from the same organism into "bins." Each bin represents one microbial genome (or as close as we can get).

**The goal:**
- **Before binning:** 50,000 contigs from unknown organisms (mixed)
- **After binning:** 20 bins, each containing contigs from one organism

Think of it like sorting a mixed pile of LEGO pieces by which set they came from - you're looking for pieces that "go together."

## How Does Binning Work?

Binning algorithms use two main types of clues to group contigs:

### Clue #1: DNA Composition (Tetranucleotide Frequency)

Different organisms have different "writing styles" in their DNA. Just like different authors use different word frequencies, different bacteria use different patterns of DNA letters.

**Technical term:** Tetranucleotide frequency = how often each 4-letter DNA word appears

**Example:**
- Organism A might use "ATGC" frequently
- Organism B might rarely use "ATGC" but use "GCTA" often

Contigs from the same organism should have similar composition patterns.

**Analogy:** If you mixed up pages from a Shakespeare play and a science textbook, you could separate them by vocabulary usage - even if you didn't know which book they came from originally.

### Clue #2: Coverage Depth (Abundance)

When we sequence a mixed sample, we might get:
- 100 reads from Organism A
- 50 reads from Organism B
- 10 reads from Organism C

This means **Organism A is more abundant** (there's more of it) than the others.

**Key insight:** All contigs from the same organism should have similar coverage (sequencing depth).

**Coverage** = how many sequencing reads mapped to each contig  
**High coverage** = many reads = organism is abundant  
**Low coverage** = few reads = organism is rare

**Analogy:** If you randomly picked pages from a mixed pile of books, you'd pick more pages from the thicker books. By counting how many pages you have from each book, you can group pages that came from books of similar thickness.

### Combining Both Clues

The best binning approaches use **both** composition and coverage:

```
Contigs with:
- Similar tetranucleotide frequency AND
- Similar coverage depth
→ Likely from the same organism → Put in the same bin!
```

## Automated vs. Manual Binning

### Automated Binning (Algorithms)

Computer programs like **MetaBAT2**, **MaxBin2**, and **CONCOCT** automatically group contigs based on the clues above.

**Advantages:**
- Fast (processes thousands of contigs in minutes)
- Consistent (uses the same rules every time)
- No human bias

**Limitations:**
- Can't see patterns humans notice visually
- Struggles with closely related organisms
- May split one organism into multiple bins
- May mix contigs from different organisms

### Manual Binning/Refinement (What You'll Learn)

This is where **Anvi'o** comes in! Anvi'o provides an **interactive visual interface** where you can:
- **See** the data as colored plots
- **Identify** patterns the algorithms missed
- **Refine** the automated bins
- **Fix** errors manually

**Think of it like:** Automated binning is like using autocorrect, but manual refinement is like proofreading to catch what the autocorrect missed.

## What is Anvi'o?

**Anvi'o** (Analysis and Visualization platform for 'omics data) is:
- A software platform for analyzing metagenomic data
- Provides both command-line tools and an interactive visual interface
- Designed to make complex data human-interpretable

**Key feature:** The **interactive interface** shows you:
- Each contig as a data point
- Clustered by composition similarity (dendrogram/tree)
- Colored by coverage, GC-content, taxonomy predictions, etc.
- Allows you to draw selections and create/refine bins

## Understanding Bin Quality

Not all bins are created equal! After binning, we need to assess quality:

### Completeness

**Question:** Did we recover the whole genome, or just pieces?

**How it's measured:** We look for "single-copy core genes" - genes that every organism of a type should have exactly one copy of (like essential housekeeping genes).

- **100% completeness** = we found all expected genes (full genome)
- **90% completeness** = we found 90% of expected genes (mostly complete)
- **50% completeness** = we only recovered half the genome

**Standard categories:**
- **High-quality:** ≥90% complete
- **Medium-quality:** 50-90% complete
- **Low-quality:** <50% complete

### Contamination

**Question:** Did we accidentally include DNA from other organisms?

**How it's measured:** If we find **multiple copies** of single-copy genes, this suggests we mixed in contigs from multiple organisms.

- **<5% contamination** = very clean bin (likely one organism)
- **5-10% contamination** = some mixing (acceptable for medium-quality)
- **>10% contamination** = significant mixing (problematic)

### The Quality Trade-off

There's often a tension between completeness and contamination:
- **Too conservative** → high purity but incomplete genomes
- **Too greedy** → complete but contaminated bins

**Your job in manual refinement:** Find the sweet spot!

## What You'll Do in This Tutorial

### Part 1: Understanding the Data
- Load a metagenomic assembly in Anvi'o
- Explore the interactive interface
- Learn to interpret coverage and composition plots

### Part 2: Starting from Automated Results
- Import bins created by MetaBAT2 and MaxBin2
- Visualize what the algorithms did
- Identify potential problems

### Part 3: Manual Refinement
- Split bins that contain multiple organisms
- Merge bins that were incorrectly separated
- Assign unbinned contigs to appropriate bins
- Make judgment calls based on visual patterns

### Part 4: Quality Control
- Assess completeness and contamination
- Identify high-quality MAGs (Metagenome-Assembled Genomes)
- Compare manual vs. automated results

### Part 5: Best Practices
- When is manual refinement worth the effort?
- How to make reproducible decisions
- Tips for challenging datasets

## Key Terms Glossary

| Term | Definition |
|------|------------|
| **Metagenome** | All DNA from all organisms in an environmental sample |
| **Read** | A short DNA sequence from the sequencing machine (150-300 bp) |
| **Contig (Scaffold)** | A longer DNA sequence assembled from overlapping reads |
| **Binning** | Grouping contigs by organism of origin |
| **Bin** | A collection of contigs predicted to come from one organism |
| **MAG** | Metagenome-Assembled Genome - a genome reconstructed from metagenomic data |
| **Coverage (Depth)** | How many reads mapped to a contig (indicates abundance) |
| **Tetranucleotide frequency** | Pattern of 4-letter DNA words used (signature of an organism) |
| **Completeness** | Percentage of expected genes found (how complete is the genome?) |
| **Contamination** | Estimated percentage of contigs from other organisms (how pure is the bin?) |
| **Redundancy** | Duplicate single-copy genes found (another measure of contamination) |
| **SCG** | Single-Copy Core Gene - genes expected once per genome, used for quality assessment |

## Why Cave Microbiomes?

The dataset you'll work with comes from unexplored cave systems in the Democratic Republic of Congo. These environments are:

- **Understudied** - first molecular survey of these caves
- **Diverse** - contain many unknown microbial lineages
- **Challenging** - low biomass, complex communities
- **Scientifically valuable** - real data that will contribute to published research

**Pedagogical value:** Cave samples present realistic challenges you'd encounter in professional metagenomic research - they're not "cleaned up" training data!

## Learning Objectives Revisited

By the end of this tutorial, you'll understand:

✅ **Why we need binning** - to separate mixed DNA by organism  
✅ **How binning works** - using composition and coverage signals  
✅ **What makes a good bin** - completeness vs. contamination trade-offs  
✅ **How to use Anvi'o** - interactive visualization and refinement  
✅ **When manual curation helps** - and when automation is sufficient  
✅ **How to assess quality** - using standard metrics and visualization  

## Ready to Begin?

Now that you understand the fundamental concepts, you're ready to start working with real data!

**Next:** [Part 2 - Data Preparation](02_Data_Preparation.md)

---

## Additional Resources for Beginners

**If you want to learn more about the basics:**

- [What is metagenomics?](https://en.wikipedia.org/wiki/Metagenomics) - Wikipedia overview
- [Anvi'o vocabulary](https://merenlab.org/vocabulary/) - Official glossary
- [Introduction to genome assembly](https://learn.gencore.bio.nyu.edu/ngs-file-formats/assembling-reads-with-spades/) - Understanding contigs
- [Binning review paper](https://www.nature.com/articles/s41579-018-0009-9) - Academic overview (more advanced)

**Video resources:**
- [Anvi'o interactive interface demo](https://www.youtube.com/watch?v=_O3xT9RJvNM) - Visual walkthrough
- [Metagenomics explained in 5 minutes](https://www.youtube.com/watch?v=7XIUcWIvxaI) - Quick overview

**Questions before starting?**
- Check the [FAQ](../resources/faq.md)
- Review [troubleshooting guide](../resources/troubleshooting.md)
- Ask your instructor!
