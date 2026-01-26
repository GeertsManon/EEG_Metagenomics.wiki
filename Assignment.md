Create a summary of your stored bins:  

```
anvi-summarize -p PROFILE/PROFILE.db \
               -c contigs.db \
               -C default \
               -o BIN_SUMMARY
```

You will find some interesting information in `BIN_SUMMARY/bins_summary.txt`

Create a comprehensive table summarizing all your bins. For each bin, record:

| Bin Name | Taxonomy (full lineage) | Completeness (%) | Contamination (%) | Genome Size (Mbp) |
|----------|------------------------|------------------|-------------------|-------------------|
| Bin_1 | Bacteria; Pseudomonadota; Gammaproteobacteria; Methylococcales; Methylomonadaceae; Methyloglobulus; sp016874115 | 98.6 | 0.0 | 3.03 |
| Bin_2 | ... | ... | ... | ... |
| Bin_3 | ... | ... | ... | ... |
| Bin_4 | ... | ... | ... | ... |
| Bin_5 | ... | ... | ... | ... |
| Bin_6 | ... | ... | ... | ... |


Now that you've created your bins, let's get a broader view of the entire microbial community in this cave sample.
Go back to the `Main` tab and adjust the following settings (don't forget to click `Draw`):

<img width="487" height="269" alt="image" src="https://github.com/user-attachments/assets/3c075d79-c6f8-4f94-849a-026aadd7db85" />

This displays a proportional barplot of the **Ribosomal S6 gene** - the most prevalent single-copy core gene detected across your contigs. This shows you the **relative proportions** of each family in your sample.

**Why Ribosomal S6?** During our `anvi-estimate-scg-taxonomy` step, Anvi'o identified this as the most frequently detected SCG across all contigs, making it the best single marker for estimating community composition.

For each family, show the approximate proportion and look up some characteristics. 

| Family | Approximate Proportion (%) | Known Characteristics |
|--------|---------------------------|----------------------|
|...|...|...|
|...|...|...|

**For the "Known Characteristics" column:**

Research each family online to understand:
- What are their typical metabolic capabilities?
- What environments are they usually found in?
- What ecological roles do they play?