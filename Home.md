Welcome to the EEG_Metagenomics wiki!

**Command to run:**
```bash
ls -lh
```

**Expected output:**
```
-rw-r--r-- 1 user group 29M Jan 23 contigs.fasta
```

<details>
<summary>Click to expand full explanation</summary>

Hidden content here that students can reveal if they need more detail.

</details>

| Feature | FASTA | FASTQ | BAM |
|---------|-------|-------|-----|
| Format | Text | Text | Binary |
| Contains | Sequences | Sequences + Quality | Alignments |
| Size | Small | Large | Medium |

```bash
# This will be nicely highlighted
conda activate anvio-9
anvi-interactive -c contigs.db -p profile.db
```


**Important concept** for emphasis
*Subtle emphasis* for details
***Really important*** for critical warnings

1. First main step
   - Sub-step a
   - Sub-step b
     - Even more detail
2. Second main step

## 📋 **Prerequisites**
## 🎯 **Learning Objectives**
## 🔧 **Troubleshooting**

```diff
+ This line is green (additions)
- This line is red (deletions)
! This line is orange (warnings)
# This line is gray (comments)
```

## 📝 CHECKPOINT QUESTION

> **Question:** How many contigs are in the `contigs.fasta` file?
> 
> **💡 Tip:** Use `grep` to search for lines starting with `>`.
>
> ✅ Write down your answer - you'll need it later!

<details>
<summary>🔍 Click here for the solution</summary>
```bash
grep -c "^>" contigs.fasta
```

The `-c` flag counts matching lines.

</details>
