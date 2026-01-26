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

<img alt="image" src="https://github.com/user-attachments/assets/8e103f70-f7f0-4b2e-b472-a624d1cfd7c7" />

**What you'll see**: 
- **Central visualization:** A circular dendrogram (A) illustrating how contigs group together based on their sequence composition. Each contig is represented as a branch in this dendrogram. Contigs with similar genomic signatures are thus placed near each other on the dendrogram.
- **Layers (rings):** Different data types displayed as concentric rings around the dendrogram
  - Contig length (B)
  - Coverage depth (how abundant each contig is) (C)
  - GC content (percentage of G and C nucleotides) (D)
  - Taxonomy (ribosomal predictions) (E)
- **Interactive controls:** Left sidebar for adjusting visualization settings, selecting contigs, and creating bins

<img alt="image" src="https://github.com/user-attachments/assets/c540855e-f221-4076-81d9-7e847603b419" />

# The binning tab

If you have some free time, you can experiment with the settings in `Main` and `Options` to adjust visual parameters. For now, let's go to the tab `Bin`.

<img alt="image" src="https://github.com/user-attachments/assets/298d814d-61b8-476a-b7de-976cafdf1d8e" />

Check the checkbox `Realtime taxonomy estimation`.

A few words: 
- **Realtime taxonomy estimation** (A) - This shows the predicted taxonomic classification for each bin based on the single-copy core genes (SCGs) it contains. Remember when we ran `anvi-estimate-scg-taxonomy`? That command identified SCGs across all your contigs and assigned them taxonomic labels. As you group contigs into bins, Anvi'o examines which SCGs (and their associated taxonomies) are present in each bin and provides a consensus taxonomic prediction. This helps you immediately see what organism you're likely reconstructing - for example, you might see "Bacteria > Pseudomonadota > Gammaproteobacteria > Methylococcales" for a bin containing methylotrophic bacteria.

- **Comp. (Completeness)** (B)
This estimates what percentage of a complete genome your bin represents. Remember when we ran `anvi-run-hmms` to identify single-copy core genes? A complete bacterial genome should contain a full set of these SCGs (typically 100-140 markers depending on the collection). If your bin has 120 out of 139 expected SCGs, the completeness would be ~86%. Higher completeness means you've captured more of the organism's genome. **Aim for ≥90% for high-quality bins, or ≥50% for medium-quality bins.**

- **Red. (Redundancy/Contamination)** (C)
This estimates how much contamination (sequences from other organisms) is in your bin. Because single-copy core genes should appear exactly once per genome, finding multiple copies suggests your bin contains sequences from more than one organism. If several SCGs appear 2-3 times, your redundancy/contamination might be 5-10%. Lower is better - you want each SCG to appear just once! **Aim for <5% for high-quality bins, or <10% for medium-quality bins.**

<img alt="image" src="https://github.com/user-attachments/assets/a4cee019-4c2e-466e-a54b-1c55f3aeded6" />

### How It All Connects

The workflow we followed enables these real-time statistics:

1. **`anvi-run-hmms`** → Identified SCGs across all contigs (the foundation for completeness/contamination)
2. **`anvi-estimate-scg-taxonomy`** → Assigned taxonomy to those SCGs (enables taxonomic predictions)
3. **`anvi-profile`** → Calculated coverage and created the profile database (stores all this information)
4. **Manual binning (now!)** → As you group contigs, Anvi'o instantly checks which SCGs are in your selection and calculates these metrics

This is why preparation matters - all those earlier steps now give you instant feedback on bin quality as you work! ✨

# Creating our first bin

Now comes the exciting part - let's create our first bin! 🎯

🔍 What to Look For

Scan the circular visualization and look for regions where:
- The dendrogram branches are clearly separated from the rest AND/OR
- Coverage patterns look different (different colors/heights in the coverage layer) AND/OR
- GC content stands out (the dark green ring shows distinct patterns)

For example: In the image below, notice the region at the bottom - it has noticeably high coverage (black) and the branches cluster tightly together, separated from neighboring regions. This kind of obvious visual pattern is exactly what you want for your first bin!

<img alt="image" src="https://github.com/user-attachments/assets/3de75eb1-3644-4213-9605-586624542c56" />

### 📋 Step-by-Step: Making Your Selection

1. **Hover over the branches**
   - Move your mouse over the dendrogram tree
   - You'll see branches highlight as you hover

2. **Click to select**
   - Click on the branch that contains your target cluster
   - All contigs in that branch will be selected (highlighted)
   - The selected region will be marked with a colored arc

3. **Check the instant feedback** ✨
   
   As soon as you make a selection, the **Bins panel** (left sidebar) immediately shows:
   
   - **Name:** Assign a name for this bin (e.g., "Bin_1")
   - **Splits:** Number of contigs in your selection (e.g., 144)
   - **Len:** Total length of selected contigs in Mbp (e.g., 3.03M)
   - **Comp.** (Completeness): Percentage of expected SCGs present (e.g., **98.6%** ✅)
   - **Red.** (Redundancy/Contamination): Percentage of duplicated SCGs (e.g., **0.0%** ✅)
   - **Predicted taxonomy:** Real-time taxonomic classification based on SCGs present (e.g., *(s) Methyloglobulus sp016874115*)

<img alt="image" src="https://github.com/user-attachments/assets/349942af-4eab-47a3-8428-f5f89343feb2" />


### 🎯 Quality Assessment

Now compare your bin's metrics to the quality standards:

| Quality Tier | Completeness | Contamination |
|--------------|--------------|---------------|
| **High Quality (HQ)** | ≥90% | <5% |
| **Medium Quality (MQ)** | ≥50% | <10% |
| **Low Quality (LQ)** | <50% OR | >10% |

**In our example:**
- Completeness: **98.6%** ✅ (≥90%)
- Contamination: **0.0%** ✅ (<5%)

**🎉 Jackpot! Your first bin is high-quality!** 

This means you've successfully reconstructed a near-complete, uncontaminated genome from metagenomic contigs! You've just isolated *Methyloglobulus sp016874115* - a methylotrophic bacterium from the DRC cave. This is exactly what metagenomics is all about! 🦠

### 💾 Store Your Bin

Don't forget to save your work:

1. Click **"Store bin"** in the Bins panel
2. Give it a meaningful name (e.g., "Methyloglobulus_HQ")
3. The bin is now saved and will appear in your bins collection

---

## Creating Additional Bins

### 🎯 How Many Bins Should We Aim For?

Remember when we ran `anvi-estimate-scg-taxonomy` and examined the `taxonomy_summary.txt` file? That output showed us **12 distinct ribosomal genes** from different organisms. This gives us a rough estimate: **we should expect to recover around 10-15 bins** from this sample.

This is a helpful starting point - if you've only created 5 bins and still have large unbinned regions, keep going! If you've created 20 bins, you might be over-splitting and should reconsider some groupings.

### ⚠️ CRITICAL: Starting a New Bin

**Before selecting contigs for a new bin, you MUST click the "+" (plus) button** in the Bins panel!

Here's why:
- If you don't click "+", Anvi'o thinks you're modifying your existing bin
- Your new selection will be added to (or replace) the previous bin
- This can accidentally contaminate your carefully curated bins!

**The workflow for each new bin:**
1. ✅ Click the **"+"** button in the Bins panel
2. ✅ Select your contigs
3. ✅ Check quality metrics
4. ✅ Store the bin

Get into this habit: **"+" → Select → Check → Store → "+"** 🔄

### 📊 Not Every Bin Will Be High-Quality

**Important reality check:** It's impossible to retrieve only high-quality bins from a metagenomic sample. Here's why:

- **Low abundance organisms:** Some organisms are rare in the sample, resulting in low coverage and fragmented assemblies (low completeness)
- **Closely related strains:** Multiple strains of the same species can be hard to separate, leading to contamination
- **Incomplete genomes:** Some organisms naturally have smaller genomes or we only captured part of their genome
- **Assembly challenges:** Short reads struggle with repetitive regions, resulting in fragmented assemblies

**This is completely normal and expected!** A realistic binning result might be:
- 3-5 high-quality bins (≥90% complete, <5% contamination)
- 5-8 medium-quality bins (≥50% complete, <10% contamination)  
- Several low-quality bins that you might choose to discard

### 🔍 Strategy: Evaluate Different Groupings

For each new region you want to bin, try different approaches:

**Option 1: Start broad, then refine**
- Select a large branch
- Check completeness and contamination
- If contamination is high (>10%), try selecting a smaller sub-branch
- Keep narrowing until you find the sweet spot

**Option 2: Start narrow, then expand**
- Select a small, tight cluster
- If completeness is low (<50%), try expanding to nearby contigs with similar coverage
- Add contigs incrementally until contamination starts rising

**Option 3: Compare alternatives**
- Select a cluster → note the metrics
- Click "+" to start fresh (don't store yet)
- Try a slightly different grouping → compare the metrics
- Choose whichever gives better quality scores

### 💡 Decision-Making Framework

When evaluating a potential bin, ask yourself:

**If completeness is ≥90% and contamination is <5%:**
→ ✅ **Store it!** This is high-quality.

**If completeness is 50-90% and contamination is <10%:**
→ ✅ **Store it!** This is medium-quality and still valuable.

**If completeness is <50% OR contamination is >10%:**
→ 🤔 **Try to improve it:**
   - Too low completeness? Try adding nearby contigs with similar coverage
   - Too high contamination? Try splitting into smaller groups
   - Still can't improve it? It might be better to leave it unbinned

**If completeness is <30% after multiple attempts:**
→ ⚠️ **Consider skipping it** - very fragmented bins aren't useful for downstream analysis

### 🎯 Practical Tips

- **Use coverage as your guide:** Contigs from the same organism should have similar coverage (similar colors in the coverage layer)
- **Look for branches that "make sense" together:** Tight clustering + consistent coverage + similar GC content
- **Don't force it:** If a region has messy coverage patterns or very loose clustering, it might contain multiple low-abundance organisms that are hard to separate
- **Save medium-quality bins:** A 70% complete, 5% contaminated bin is still scientifically valuable!
- **Document your decisions:** If you're unsure about a bin, store it with a note in the name (e.g., "Bin_7_uncertain")

### 📋 Your Binning Checklist

For each potential bin:
- [ ] Clicked "+" to start a new bin
- [ ] Selected contigs that cluster together
- [ ] Checked completeness (aim for ≥50%)
- [ ] Checked contamination (aim for <10%)
- [ ] Considered coverage patterns (similar across selection?)
- [ ] Evaluated taxonomy (does it make sense?)
- [ ] Stored the bin with a descriptive name
- [ ] Ready for the next bin (click "+" again!)

### 🎨 Example Scenario

Let's say you're looking at a new cluster:

**First attempt:**
- Select large branch → Comp: 85%, Cont: 15% ❌ (contamination too high)

**Second attempt:**  
- Click "+" (start fresh)
- Select smaller sub-branch → Comp: 65%, Cont: 4% ✅ (medium-quality, acceptable!)
- Store as "Bin_2"

**Result:** You accepted a medium-quality bin rather than forcing a contaminated high-completeness bin. Good decision! 🎯

---

**Remember:** Binning is an iterative, exploratory process. There's no single "correct" answer - you're making informed decisions based on multiple lines of evidence. Trust the data, trust your eyes, and don't be afraid to experiment! 🚀