# Context

In the previous practical session, you worked with a single cave metagenomic sample (DRC_cave_A) and manually assembled 5 high-quality bacterial genomes. Now it's time to expand your analysis!

Instead of analyzing just one cave location, you'll now compare three different sampling sites from the same cave system in the Democratic Republic of Congo:

- **DRC_cave_A** (your original sample)
- **DRC_cave_B** 
- **DRC_cave_C** 

<img alt="image" src="https://github.com/user-attachments/assets/b0782a0e-9f40-45b7-a8b3-e9196ac56980" />

# Interactive interface

To save time, everything has been done for you in terms of coding. All you need to do is go to the correct directory and launch the interactive interface:

```bash
cd $VSC_DATA/EEG_metagenomics/assignment

anvi-interactive -p MERGED_PROFILE/PROFILE.db -c contigs.db --port XXXXX
```

Make sure to fill in the X's with your personal VSC username.

Then, open your web browser and navigate to the URL (`http://localhost:XXXXX`) shown on your screen.

<img alt="image" src="https://github.com/user-attachments/assets/ea922a34-9789-46fd-a0c3-567033388ee0" />
 
If you need to create a new nested SSH tunnel, please follow the exact steps as described [here](https://github.com/GeertsManon/EEG_Metagenomics/wiki/04-Pre%E2%80%90binning#create-a-nested-ssh-tunnel)

# Settings

Instead of one coverage layer, you'll see three coverage layers - one for each cave location (A, B, C). This allows you to directly compare the abundance of each organism across the three sites.

Go to the `Main` tab and adjust the following settings (don't forget to click `Draw`):

<img alt="image" src="https://github.com/user-attachments/assets/d5c9cd02-5522-4ec3-bf38-fbbe3ca292a2" />

This displays a proportional barplot of the Ribosomal S6 gene. __Why Ribosomal S6?__ During our `anvi-estimate-scg-taxonomy` step, Anvi'o identified this as the most frequently detected SCG across all contigs, making it the best single marker for estimating community composition. This thus shows you the **relative proportions** of each family across your samples.

This visualization helps you understand:
- Which taxonomic families dominate the cave microbiome
- Whether the same families are abundant across all three caves
- How community composition varies spatially within the cave system

# Assignment

### Question 1
Identify your five previously designated bins in this multi-sample view. Add a screenshot of your bin tab. 

### Question 2
Expand your previous table:

| Bin Name | Taxonomy (full lineage) | Identified to | Completeness (%) | Contamination (%) | Genome Size (bp) | Average coverage of Ribosomal S6 gene in cave A | Average coverage of Ribosomal S6 gene in cave B | Average coverage of Ribosomal S6 gene in cave C |
|----------|------------------------|---------------|------------------|-------------------|-------------------|-----------------|-----------------|-----------------|
| Bin_1 | Bacteria; Pseudomonadota; Gammaproteobacteria; Methylococcales; Methylomonadaceae; Methyloglobulus; sp016874115 | species level | 98.6 | 0.0 | 3,030,873 | 62.76x | ... | ... |
| Bin_2 | ... | ... | ... | ... | ... | ... | ... | ... |
| Bin_3 | ... | ... | ... | ... | ... | ... | ... | ... |
| Bin_4 | ... | ... | ... | ... | ... | ... | ... | ... |
| Bin_5 | ... | ... | ... | ... | ... | ... | ... | ... |

**💡 Tip:** Check your previously created table `BIN_SUMMARY/bins_summary.txt`.

**💡 Tip:** Explore the `MERGED_taxonomy_summary.txt`, which has been generated for you. 

### Question 3

Which organisms, represented by high-quality genomes, are found in all three caves? Are there any organisms missing from specific locations? Are there organisms exclusive to certain caves? Answer in no more than three sentences. 

### Question 4

Considering the Ribosomal S6 family barplot, which includes medium- and low-quality genomes and therefore shows greater diversity compared to only high-quality genomes, which cave exhibits the highest diversity? And which one has the lowest? Answer in no more than three sentences. 

### Question 5

Based on previous findings, hypothesize how the underground river flows through these caves. Sketch a simple flow diagram (A → B and A → C or C → B and C → A) and explain. Answer in no more than five sentences. 

# Assignment

**Question 2:**

| Bin Name | Taxonomy (full lineage) | Identified to | Completeness (%) | Contamination (%) | Genome Size (bp) | Average coverage of Ribosomal S6 gene in cave A | Average coverage of Ribosomal S6 gene in cave B | Average coverage of Ribosomal S6 gene in cave C |
|----------|------------------------|---------------|------------------|-------------------|-------------------|-----------------|-----------------|-----------------|
| Bin_1 | Bacteria; Pseudomonadota; Gammaproteobacteria; Methylococcales; Methylomonadaceae; Methyloglobulus; sp016874115 | species level | 98.6 | 0.0 | 3,030,873 | 62.76x | 0x | 0x |
| Bin_2 | Bacteria; Bacteroidota; Bacteroidia; Chitinophagales; Chitinophagaceae; Sediminibacterium | genus level | 94.4 | 0.0 | 2,060,207 | 94.43x | 278.89x | 228.17x |
| Bin_3 | Bacteria; Pseudomonadota; Gammaproteobacteria; Burkholderiales; Burkholderiaceae_B; CADEEN01; CADEEN01 sp022841885 | species level | 94.4 | 2.8 | 2,504,219 | 9.55x | 7.60x | 0x |
| Bin_4 | Bacteria; Bacteroidota; Bacteroidia; AKYH767; 2-12-FULL-35-15; 2-12-FULL-35-15; 2-12-FULL-35-15 sp005772895 | species level | 91.5 | 4.2 | 3,313,797 | 5.36x | 0x | 2.18x |
| Bin_5 | Bacteria; Bacteroidota; Bacteroidia; NS11-12g; UBA955; UBA955 | genus level | 98.6 | 0.0 | 2,284,883 | 8.96x | 134.31x | 13.44x |

**Question 3:** Not all five organisms are present in all three caves. Cave A hosts all five organisms, whereas caves B and C each contain only three organisms and have two absent organisms compared to cave A. Bin 1 (Methyloglobulus) is exclusive to cave A. 

**Question 4:** Cave A shows the greatest diversity, hosting nine families according to the Ribosomal S6 family barplot. This is followed by Cave B, which has six families. Cave C shows the lowest diversity, with only 5 families. 

**Question 5:** I hypothesize that cave A is closer to the cave exit, with water from caves B and C flowing as separate upstream sources that merge at cave A. Caves B and C do not share overlapping diversity. Cave A holds the highest diversity, representing the combined diversity of both caves B and C, indicating it acts as a confluence point where the two separate water sources meet. The answer is thus: B → A and C → A.
