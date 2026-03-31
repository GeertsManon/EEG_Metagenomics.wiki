# 02 Installing Anvi'o for Metagenomics Analysis

**Question 1:** Conda version: 25.11.1, but this can vary depending on when you installed Miniconda. 

# 03 Explore input data

**Question 1:** 60.11x

**Question 2:** All bases (100%)

**Question 3:** 8,516 contigs

**Question 4:** 29,138,064 bp

# 04 Pre‐binning

**Question 1:** Gene tRNA-synt_1c is most commonly found in archaea and appears 21 times. Genes PGK, Ribosomal_L9_c, and Ribosomal_S6 are most common in bacteria, each appearing 14 times. 

**Question 2:** Gene secY is present 11 times in bacteria, 11 times in archaea, and not at all in protists.

**Question 3:** It is estimated that this sample contains 12 bacterial genomes and no archaeal or protist genomes. 

**Question 4:** None, trick question 🤓
```
- Number of sequences in the contigs DB .............: 8,516                                                                                                                                                                                                             
- Number of contigs to be conisdered (after -M) .....: 8,516
```

**Question 5:** Pseudomonadota appears seven times. 

**Question 6:** Sediminibacterium with a Ribosomal S6 coverage of 94.43

**Question 7:** Yes, two (Sediminibacterium and Methylomonas koyamae_C)

# 05 Binning

**Question 1:** Yes, for example, Sediminibacterium has a Ribosomal S6 gene coverage of 94.42x, as shown in `taxonomy_summary.txt`. In the interactive interface, the coverage pattern of each contig in this particular bin (black) is around 100x. Additionally, the taxonomy is similar. 

**Question 2:** Some bins were not identified to the species level. Instead, only two received a genus-level identification. 

**Question 3:** We are comparing identified SCG against a reference database. Our taxonomic predictions thus depend on the quality and completeness of that database. Additionally, we are analyzing a relatively unexplored cave system in terms of microbial community, so it's possible we have discovered some novel lineages! 

**Question 4:** This can vary from person to person, so it's not rocket science. But here's an example:

| Bin Name | Taxonomy (full lineage) | Identified to | Completeness (%) | Contamination (%) | Genome Size (bp) | Average coverage of Ribosomal S6 gene in cave A | 
|----------|------------------------|---------------|------------------|-------------------|-------------------|-----------------|
| Bin_1 | Bacteria; Pseudomonadota; Gammaproteobacteria; Methylococcales; Methylomonadaceae; Methyloglobulus; sp016874115 | species level | 98.6 | 0.0 | 3,030,873 | 62.76x | 
| Bin_2 | Bacteria; Bacteroidota; Bacteroidia; Chitinophagales; Chitinophagaceae; Sediminibacterium | genus level | 94.4 | 0.0 | 2,060,207 | 94.43x | 
| Bin_3 | Bacteria; Pseudomonadota; Gammaproteobacteria; Burkholderiales; Burkholderiaceae_B; CADEEN01; CADEEN01 sp022841885 | species level | 94.4 | 2.8 | 2,504,219 | 9.55x | 
| Bin_4 | Bacteria; Bacteroidota; Bacteroidia; AKYH767; 2-12-FULL-35-15; 2-12-FULL-35-15; 2-12-FULL-35-15 sp005772895 | species level | 91.5 | 4.2 | 3,313,797 | 5.36x | 
| Bin_5 | Bacteria; Bacteroidota; Bacteroidia; NS11-12g; UBA955; UBA955 | genus level | 98.6 | 0.0 | 2,284,883 | 8.96x | 

# Assignment

**Question 1:**

<img alt="image" src="https://github.com/user-attachments/assets/62c14a3b-4da7-46a5-b378-fe0c52a31c51" />

**Question 2:**

| Bin Name | Taxonomy (full lineage) | Identified to | Completeness (%) | Contamination (%) | Genome Size (bp) | Average coverage of Ribosomal S6 gene in cave A | Average coverage of Ribosomal S6 gene in cave B | Average coverage of Ribosomal S6 gene in cave C |
|----------|------------------------|---------------|------------------|-------------------|-------------------|-----------------|-----------------|-----------------|
| Bin_1 | Bacteria; Pseudomonadota; Gammaproteobacteria; Methylococcales; Methylomonadaceae; Methyloglobulus; sp016874115 | species level | 98.6 | 0.0 | 3,030,873 | 62.76x | 0x | 0x |
| Bin_2 | Bacteria; Bacteroidota; Bacteroidia; Chitinophagales; Chitinophagaceae; Sediminibacterium | genus level | 94.4 | 0.0 | 2,060,207 | 94.43x | 278.89x | 228.17x |
| Bin_3 | Bacteria; Pseudomonadota; Gammaproteobacteria; Burkholderiales; Burkholderiaceae_B; CADEEN01; CADEEN01 sp022841885 | species level | 94.4 | 2.8 | 2,504,219 | 9.55x | 7.60x | 0x |
| Bin_4 | Bacteria; Bacteroidota; Bacteroidia; AKYH767; 2-12-FULL-35-15; 2-12-FULL-35-15; 2-12-FULL-35-15 sp005772895 | species level | 93.0 | 4.2 | 3,187,169 | 5.36x | 0x | 2.18x |
| Bin_5 | Bacteria; Bacteroidota; Bacteroidia; NS11-12g; UBA955; UBA955 | genus level | 98.6 | 0.0 | 2,284,883 | 8.96x | 134.31x | 13.44x |

**Question 3:** Not all five organisms are present in all three caves. Cave A hosts all five organisms, whereas caves B and C each contain only three organisms and have two absent organisms compared to cave A. Bin 1 (Methyloglobulus) is exclusive to cave A. 

**Question 4:** Cave A shows the greatest diversity, hosting nine families according to the Ribosomal S6 family barplot. This is followed by Cave B and Cave C, which both have six families.

**Question 5:** I hypothesize that cave A is closer to the cave exit, with water from caves B and C flowing as separate upstream sources that merge at cave A. This is supported by **_both the high-quality genome data and the Ribosomal S6 family barplot_**. Among the five high-quality bins, Sediminibacterium (Bin 2) and UBA955 (Bin 5) are present in all three caves, while Methyloglobulus (Bin 1) is exclusive to cave A, CADEEN01 (Bin 3) is absent from cave C, and 2-12-FULL-35-15 (Bin 4) is absent from cave B. At the family level, the Ribosomal S6 data confirm this pattern: cave A contains all nine detected families, while caves B and C each contain six families, and the families unique to B (e.g. Burkholderiaceae_B) differ from those unique to C (e.g. 2-12-FULL-35-15), with _**no family exclusive to both B and C but absent from A**_. Cave A therefore holds the highest diversity, representing the **_combined diversity of caves B and C_**, indicating it acts as a confluence point where the two separate water sources meet. The answer is thus: <strong>B → A and C → A</strong>.</p>

| Family | Cave A coverage | Cave B coverage | Cave C coverage
| -- | -- | -- | --
| 2-12-FULL-35-15 | 5.36 | 0 | 2.19
| Burkholderiaceae_B (CADEEN01) | 9.55 | 7.60 | 0
| Chitinophagaceae (Sediminibacterium) | 94.43 | 278.89 | 228.17
| CSP1-5 | 2.61 | 0 | 0
| Methylomonadaceae (Methyloglobulus) | 62.76 | 0 | 0
| Methylomonadaceae (Methylovulum) | 7.11 | 0 | 0.70
| Methylomonadaceae (Methylomonas koyamae_C) | 6.08 | 0 | 0
| Methylomonadaceae (Methylomonas sp009925045) | 7.52 | 0 | 0
| Methylophilaceae (Methylotenera) | 4.59 | 108.63 | 0
| Rhodobacteraceae (Tabrizicola_A) | 6.02 | 227.37 | 319.28
| UA16 (CAMCTV01) | 4.40 | 268.11 | 25.77
| UBA955 | 8.96 | 134.31 | 13.44
| Flavobacteriaceae (Flavobacterium terrigena) | 0 | 0 | 0

The opposite flow (A → B and A → C) does not match the data. If cave A were upstream, its diversity would have to split between B and C as the water diverges. However, diversity does not spontaneously partition in this way — all sites share the same type of environment (flowing water), so there is no mechanism that would cause different organisms to selectively flow into B versus C. What we actually observe is that B and C each carry a different subset of cave A's organisms, which is precisely what you would expect if B and C are independent upstream sources whose communities merge at A. A diverging river splitting diversity is biologically implausible; a converging river accumulating diversity is not.

A chain flow such as A → B → C or C → B → A is also incorrect. As can be seen on the map provided in the assignment (blue lines indicate water streams), caves B and C are not directly connected to each other. Any chain topology would require a direct hydrological link between B and C, which is not supported by the map. Their diversity overlap exists only through cave A, further confirming that B and C are independent upstream tributaries that converge at A.
