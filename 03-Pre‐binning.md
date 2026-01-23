**HMM (Hidden Markov Model)** sources are collections of statistical models that can recognize specific genes or protein families based on their sequence patterns. In Anvi'o, HMMs are particularly useful for identifying **single-copy core genes (SCGs)** - genes that typically appear exactly once in a complete genome and are found across many organisms. By searching your contigs for these SCGs using `anvi-run-hmms`, Anvi'o can estimate genome completeness (how many expected SCGs are present) and contamination (whether SCGs appear multiple times, suggesting mixed genomes). This is essential for assessing the quality of your bins - a high-quality bin should have most SCGs present exactly once.

```
anvi-run-hmms \
    -c contigs.db \
    --num-threads 7
```

While `anvi-run-hmms` simply *identifies* which SCGs are present in your contigs, `anvi-estimate-scg-taxonomy` takes it a step further by using those identified SCGs to *predict taxonomy*. It compares the SCG sequences in your data against a reference database of known organisms to estimate what taxonomic groups (domain, phylum, class, genus, species) your contigs belong to. Think of it this way: `anvi-run-hmms` tells you "here are the marker genes," while `anvi-estimate-scg-taxonomy` tells you "based on those marker genes, this looks like it belongs to *Pseudomonas*." The `--update-profile-db-with-taxonomy` flag stores these taxonomic predictions in your profile database so you can visualize them in the interactive interface.