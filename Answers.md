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