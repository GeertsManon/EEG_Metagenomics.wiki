<html><head></head><body><h1>Part 2: Mapping Reads and Calculating Coverage</h1>
<h2>What You've Done So Far (Recap)</h2>
<p>Before this tutorial begins, your instructors have already prepared the data for you:</p>
<ol>
<li>✅ <strong>Collected cave water samples</strong> from the Democratic Republic of Congo</li>
<li>✅ <strong>Extracted DNA</strong> from all microorganisms in the sample</li>
<li>✅ <strong>Sequenced the DNA</strong> using Illumina technology (150 bp paired-end reads)</li>
<li>✅ <strong>Assembled the reads</strong> into longer contigs using metaSPAdes</li>
<li>✅ <strong>Subsampled the data</strong> to a manageable size for this tutorial</li>
</ol>
<p><strong>What you have now:</strong></p>
<ul>
<li>A FASTA file with assembled contigs (longer DNA sequences)</li>
<li>Quality-filtered sequencing reads (paired-end FASTQ files)</li>
</ul>
<p><strong>What you DON'T have yet:</strong></p>
<ul>
<li>Coverage information (how abundant is each contig?)</li>
<li>Bins (which contigs belong to which organism?)</li>
</ul>
<h2>What Is Coverage and Why Do We Need It?</h2>
<h3>Back to the Beach Analogy</h3>
<p>Remember our "Where's Wally?" beach scene? Imagine you're analyzing a photograph:</p>
<ul>
<li><strong>Some people appear large and clear</strong> (they're close to the camera) = High abundance organisms</li>
<li><strong>Some people are tiny dots in the background</strong> (they're far away) = Low abundance organisms</li>
</ul>
<p><strong>Coverage</strong> tells us how many sequencing reads "observed" each contig. This is directly related to <strong>how abundant</strong> that organism was in the original sample.</p>
<h3>Coverage in Sequencing Terms</h3>
<p>When we sequence a mixed sample:</p>
<ul>
<li><strong>High abundance organism</strong> → More DNA → More reads generated → High coverage</li>
<li><strong>Low abundance organism</strong> → Less DNA → Fewer reads generated → Low coverage</li>
</ul>
<p><strong>Coverage depth</strong> = Number of reads that aligned to a particular position in a contig</p>
<p><strong>Example:</strong></p>
<pre><code>Contig from abundant organism:
Position: 1 2 3 4 5 6 7 8 9 10
Reads:    █ █ █ █ █ █ █ █ █ █  (10× coverage)
          █ █ █ █ █ █ █ █ █ █
          █ █ █ █ █ █ █ █ █ █
          ... (many more)

Contig from rare organism:
Position: 1 2 3 4 5 6 7 8 9 10
Reads:    █ - █ - - █ - - █ -  (sparse, ~3× coverage)
</code></pre>
<h3>Why Coverage Matters for Binning</h3>
<p>Remember: <strong>Contigs from the same organism should have similar coverage!</strong></p>
<p>If Organism A is 10× more abundant than Organism B, then:</p>
<ul>
<li>All contigs from Organism A should have ~10× higher coverage</li>
<li>All contigs from Organism B should have ~10× lower coverage</li>
</ul>
<p>This is one of our key clues for binning (along with DNA composition).</p>
<h2>What We'll Do Today</h2>
<p>To calculate coverage, we need to:</p>
<ol>
<li><strong>Map the original sequencing reads back to the assembled contigs</strong>
<ul>
<li>Like finding where each photo fragment came from in the full beach photo</li>
</ul>
</li>
<li><strong>Count how many reads mapped to each contig</strong>
<ul>
<li>This gives us the coverage depth</li>
</ul>
</li>
<li><strong>Prepare the data for Anvi'o</strong>
<ul>
<li>Anvi'o will visualize coverage alongside composition</li>
</ul>
</li>
</ol>
<h2>The Workflow: Step-by-Step</h2>
<p>Here's the script we'll walk through together. Don't worry if it looks complicated - we'll explain each step!</p>
<pre><code class="language-bash">#!/bin/bash
#
# Map reads back to assembly to calculate coverage
#

cd /scratch/leuven/347/vsc34774/EEG_2026

# Load required modules
module purge
module load cluster/wice/batch
module load BWA
module load libdeflate
module load SAMtools

# Set variables
INPUT_DIR="01_subsampled_reads"
ANVIO_DIR="04_anvio_prep"
OUTPUT_DIR="03_mapping"
ASSEMBLY_DIR="02_assembly"
THREADS=4

mkdir -p ${OUTPUT_DIR}

# ... (steps continue below)
</code></pre>
<p>Let's break down what each step does:</p>
<hr>
<h2>Step 1: Reformat the Assembly for Anvi'o</h2>
<pre><code class="language-bash">echo "[$(date)] Starting scaffold reformatting..."
anvi-script-reformat-fasta \
    ${ASSEMBLY_DIR}/scaffolds.fasta \
    -o ${OUTPUT_DIR}/scaffolds_reform.fasta \
    --min-len 500 \
    --simplify-names \
    --report-file ${OUTPUT_DIR}/reformat_report.txt
</code></pre>
<h3>What's happening here?</h3>
<p><strong>Why reformat?</strong> Anvi'o is very particular about contig names. SPAdes (the assembler) creates complex names like:</p>
<pre><code>&gt;NODE_1_length_5234_cov_12.4523_ID_1001
</code></pre>
<p>Anvi'o prefers simple, clean names like:</p>
<pre><code>&gt;c_000000000001
</code></pre>
<p><strong>What the command does:</strong></p>
<ul>
<li><code>--min-len 500</code>: Remove very short contigs (&lt;500 bp)
<ul>
<li>Why? Short contigs have unreliable composition signals and add noise</li>
</ul>
</li>
<li><code>--simplify-names</code>: Rename contigs to simple sequential IDs
<ul>
<li>Easier to work with in the interface</li>
</ul>
</li>
<li><code>--report-file</code>: Creates a lookup table connecting old names → new names
<ul>
<li>Important if you need to trace back to original assemblies later</li>
</ul>
</li>
</ul>
<p><strong>Output:</strong></p>
<ul>
<li><code>scaffolds_reform.fasta</code> - cleaned assembly with simple names</li>
<li><code>reformat_report.txt</code> - mapping of old → new names</li>
</ul>
<p><strong>Expected result:</strong></p>
<pre><code>Total num contigs ............: 8,234
Total num nucleotides ........: 42,156,892
Contigs removed (too short) ..: 1,456 (&lt; 500 bp)
Contigs kept .................: 6,778
</code></pre>
<h3>🤔 Student checkpoint:</h3>
<ul>
<li><strong>Q:</strong> Why remove short contigs?</li>
<li><strong>A:</strong> They're assembly artifacts or contain too little information for reliable binning</li>
</ul>
<hr>
<h2>Step 2: Index the Assembly</h2>
<pre><code class="language-bash">echo "[$(date)] Indexing reformatted assembly..."
bwa index ${OUTPUT_DIR}/scaffolds_reform.fasta
</code></pre>
<h3>What's happening here?</h3>
<p><strong>The problem:</strong> We have millions of short reads and thousands of contigs. How do we quickly find where each read came from?</p>
<p><strong>The solution:</strong> Create an index (like a book index) that lets us search efficiently.</p>
<p><strong>BWA index</strong> creates several index files:</p>
<ul>
<li><code>.amb</code>, <code>.ann</code>, <code>.bwt</code>, <code>.pac</code>, <code>.sa</code></li>
<li>These allow ultra-fast searching using the Burrows-Wheeler Transform algorithm</li>
</ul>
<p><strong>Analogy:</strong></p>
<ul>
<li>Without index: Reading every page to find a word (slow!)</li>
<li>With index: Jump directly to the page number (fast!)</li>
</ul>
<p><strong>Expected runtime:</strong> ~2-5 minutes for a typical tutorial dataset</p>
<hr>
<h2>Step 3: Map Reads to Assembly</h2>
<pre><code class="language-bash">echo "[$(date)] Mapping reads to reformatted assembly..."
bwa mem \
    -t ${THREADS} \
    ${OUTPUT_DIR}/scaffolds_reform.fasta \
    ${INPUT_DIR}/cave_R1.fastq.gz \
    ${INPUT_DIR}/cave_R2.fastq.gz \
    &gt; ${OUTPUT_DIR}/cave.sam
</code></pre>
<h3>What's happening here?</h3>
<p>This is the <strong>key step</strong> where we figure out which reads came from which contigs!</p>
<p><strong>BWA MEM algorithm:</strong></p>
<ol>
<li>Takes each read pair (R1 and R2)</li>
<li>Searches the assembly for the best matching location</li>
<li>Records the match in SAM format (Sequence Alignment/Map)</li>
</ol>
<p><strong>Parameters explained:</strong></p>
<ul>
<li><code>-t ${THREADS}</code>: Use 4 CPU cores for speed</li>
<li>First file: Reference (the assembly we're mapping TO)</li>
<li>Second/third files: Reads (what we're mapping)</li>
</ul>
<p><strong>What happens to reads:</strong></p>
<ul>
<li><strong>Properly paired:</strong> Both R1 and R2 map to the same contig → Good!</li>
<li><strong>Unpaired:</strong> Only one read maps → Less confident</li>
<li><strong>Unmapped:</strong> Neither read maps → Could be from unbinned organism or sequencing error</li>
</ul>
<p><strong>Expected runtime:</strong> ~10-30 minutes depending on dataset size</p>
<p><strong>Output:</strong> <code>cave.sam</code> - a text file describing where each read mapped</p>
<p><strong>SAM format preview:</strong></p>
<pre><code>READ_ID    FLAG  CONTIG    POS   MAPQ  CIGAR    ...
ERR123_1   99    c_0001    1234  60    150M     ...
ERR123_2   147   c_0001    1384  60    150M     ...
</code></pre>
<h3>🤔 Student checkpoint:</h3>
<ul>
<li><strong>Q:</strong> Why do we map reads back if we already assembled them?</li>
<li><strong>A:</strong> Assembly creates contigs but loses abundance information. Mapping recovers this!</li>
</ul>
<hr>
<h2>Step 4: Convert SAM to BAM and Sort</h2>
<pre><code class="language-bash">echo "[$(date)] Converting SAM to BAM..."
samtools view -@ ${THREADS} -bS ${OUTPUT_DIR}/cave.sam \
    -o ${OUTPUT_DIR}/cave.unsorted.bam

echo "[$(date)] Sorting BAM..."
samtools sort -@ ${THREADS} ${OUTPUT_DIR}/cave.unsorted.bam \
    -o ${OUTPUT_DIR}/cave.bam
</code></pre>
<h3>What's happening here?</h3>
<p><strong>SAM → BAM conversion:</strong></p>
<ul>
<li>SAM = text format (human-readable, HUGE file size)</li>
<li>BAM = binary format (compressed, ~5-10× smaller)</li>
</ul>
<p><strong>Why sort?</strong>
Sorting orders alignments by:</p>
<ol>
<li>Contig name (alphabetically)</li>
<li>Position along contig (numerically)</li>
</ol>
<p>This makes downstream analysis MUCH faster - like organizing a library by call number!</p>
<p><strong>Sorted order example:</strong></p>
<pre><code>c_0001  position 100
c_0001  position 105
c_0001  position 120
c_0002  position 50
c_0002  position 78
</code></pre>
<p><strong>Expected file sizes:</strong></p>
<ul>
<li><code>cave.sam</code>: ~5-15 GB (deleted after conversion)</li>
<li><code>cave.bam</code>: ~500 MB - 2 GB (much smaller!)</li>
</ul>
<hr>
<h2>Step 5: Clean Up Intermediate Files</h2>
<pre><code class="language-bash">echo "[$(date)] Cleaning up intermediate files..."
rm ${OUTPUT_DIR}/cave.sam
rm ${OUTPUT_DIR}/cave.unsorted.bam
</code></pre>
<h3>What's happening here?</h3>
<p><strong>Why delete?</strong></p>
<ul>
<li>SAM files are huge and we have the compressed BAM version</li>
<li>Unsorted BAM is redundant - we only need the sorted version</li>
<li>Saves disk space (important on shared HPC systems!)</li>
</ul>
<p><strong>Files kept:</strong></p>
<ul>
<li>✅ <code>cave.bam</code> - sorted, compressed alignments</li>
<li>✅ All FASTA files</li>
<li>✅ Index files</li>
</ul>
<hr>
<h2>Step 6: Index the BAM File</h2>
<pre><code class="language-bash">echo "[$(date)] Indexing BAM file..."
samtools index ${OUTPUT_DIR}/cave.bam
</code></pre>
<h3>What's happening here?</h3>
<p>Creates <code>cave.bam.bai</code> - an index for rapid random access to the BAM file.</p>
<p><strong>Why needed?</strong></p>
<ul>
<li>Anvi'o needs to quickly access coverage for specific contigs</li>
<li>Without index: Must read entire BAM sequentially (slow!)</li>
<li>With index: Jump directly to specific contig (fast!)</li>
</ul>
<p><strong>Analogy:</strong> Like chapter markers in a video - lets you skip to specific sections instantly</p>
<hr>
<h2>Step 7: Generate Mapping Statistics</h2>
<pre><code class="language-bash">echo "[$(date)] Generating mapping statistics..."
samtools flagstat ${OUTPUT_DIR}/cave.bam &gt; ${OUTPUT_DIR}/cave_mapping_stats.txt

cat ${OUTPUT_DIR}/cave_mapping_stats.txt
</code></pre>
<h3>What's happening here?</h3>
<p><code>samtools flagstat</code> counts different types of alignments:</p>
<p><strong>Example output:</strong></p>
<pre><code>12,456,789 + 0 in total (QC-passed reads + QC-failed reads)
0 + 0 secondary
0 + 0 supplementary
0 + 0 duplicates
11,234,567 + 0 mapped (90.18% : N/A)
12,456,789 + 0 paired in sequencing
6,228,394 + 0 read1
6,228,395 + 0 read2
10,123,456 + 0 properly paired (81.27% : N/A)
10,890,123 + 0 with itself and mate mapped
344,444 + 0 singletons (2.76% : N/A)
</code></pre>
<h3>📊 How to interpret these numbers:</h3>

Metric | What it means | Good value
-- | -- | --
Total reads | All reads processed | (depends on dataset)
Mapped | Reads that aligned to assembly | >80% is good
Properly paired | Both R1 and R2 aligned as expected | >70% is good
Singletons | Only one read of pair mapped | Lower is better


<hr>
<h2>What Happens Next?</h2>
<p>Now that we have:</p>
<ul>
<li>✅ Reformatted contigs (clean names)</li>
<li>✅ BAM file (read alignments)</li>
<li>✅ Coverage information (abundance data)</li>
</ul>
<p><strong>Next steps:</strong></p>
<ol>
<li>Import this data into Anvi'o</li>
<li>Calculate tetranucleotide frequencies (composition)</li>
<li>Combine coverage + composition for binning</li>
<li>Visualize in the interactive interface!</li>
</ol>
<hr>
<h2>Your Turn: Running the Script</h2>
<h3>On the VSC System</h3>
<ol>
<li>
<p><strong>Navigate to the course directory:</strong></p>
<pre><code class="language-bash">cd /scratch/leuven/347/vsc34774/EEG_2026
</code></pre>
</li>
<li>
<p><strong>Check that input files exist:</strong></p>
<pre><code class="language-bash">ls 01_subsampled_reads/
ls 02_assembly/scaffolds.fasta
</code></pre>
</li>
<li>
<p><strong>Run the mapping script:</strong></p>
<pre><code class="language-bash">bash scripts/02_mapping.sh
</code></pre>
</li>
<li>
<p><strong>Monitor progress:</strong></p>
<ul>
<li>Watch the terminal for progress messages</li>
<li>Each step prints a timestamp and status</li>
<li>Expected total runtime: ~30-60 minutes</li>
</ul>
</li>
<li>
<p><strong>Check the output:</strong></p>
<pre><code class="language-bash">ls -lh 03_mapping/
</code></pre>
<p><strong>You should see:</strong></p>
<ul>
<li><code>scaffolds_reform.fasta</code> - reformatted assembly</li>
<li><code>cave.bam</code> - sorted alignments</li>
<li><code>cave.bam.bai</code> - index</li>
<li><code>cave_coverage.txt</code> - coverage values</li>
<li><code>cave_mapping_stats.txt</code> - statistics</li>
</ul>
</li>
</ol>
<h3>Viewing Your Results</h3>
<p><strong>Check mapping statistics:</strong></p>
<pre><code class="language-bash">cat 03_mapping/cave_mapping_stats.txt
</code></pre>
<p><strong>Preview coverage values:</strong></p>
<pre><code class="language-bash">head -20 03_mapping/cave_coverage.txt
</code></pre>
<p><strong>Count how many contigs you have:</strong></p>
<pre><code class="language-bash">wc -l 03_mapping/cave_coverage.txt
</code></pre>
<p><strong>Find the highest coverage contigs:</strong></p>
<pre><code class="language-bash">sort -k2 -n -r 03_mapping/cave_coverage.txt | head -10
</code></pre>
<p><strong>Find the lowest coverage contigs:</strong></p>
<pre><code class="language-bash">sort -k2 -n 03_mapping/cave_coverage.txt | head -10
</code></pre>
<hr>
<h2>Understanding Your Coverage Distribution</h2>
<h3>Quick Statistics with AWK</h3>
<p><strong>Calculate coverage statistics:</strong></p>
<pre><code class="language-bash">awk '{sum+=$2; sumsq+=$2*$2; if(NR==1){min=$2; max=$2}} 
     $2&gt;max{max=$2} $2&lt;min{min=$2} 
     END{print "Mean:", sum/NR; 
         print "Min:", min; 
         print "Max:", max; 
         print "StdDev:", sqrt(sumsq/NR - (sum/NR)^2)}' \
     03_mapping/cave_coverage.txt
</code></pre>
<p><strong>Example output:</strong></p>
<pre><code>Mean: 42.6
Min: 2.1
Max: 387.4
StdDev: 38.2
</code></pre>
<h3>What This Tells You</h3>
<p><strong>Wide range (min=2, max=387):</strong></p>
<ul>
<li>Good! Indicates diverse organisms with different abundances</li>
<li>You'll see clear separation in Anvi'o</li>
</ul>
<p><strong>Narrow range (min=20, max=25):</strong></p>
<ul>
<li>All organisms similarly abundant</li>
<li>Harder to separate by coverage alone</li>
<li>Will rely more on composition signals</li>
</ul>
<hr>
<h2>Common Issues and Solutions</h2>
<h3>❌ Problem: "command not found: bwa"</h3>
<p><strong>Solution:</strong></p>
<pre><code class="language-bash">module load BWA
module load SAMtools
</code></pre>
<h3>❌ Problem: Very low mapping percentage (&lt;40%)</h3>
<p><strong>Possible causes:</strong></p>
<ol>
<li>Assembly quality issues</li>
<li>Adapter contamination in reads</li>
<li>Host DNA contamination</li>
</ol>
<p><strong>Check:</strong></p>
<pre><code class="language-bash"># Look at unmapped reads
samtools view -f 4 03_mapping/cave.bam | head
</code></pre>
<h3>❌ Problem: Out of memory error</h3>
<p><strong>Solution:</strong> Use fewer threads or request more memory:</p>
<pre><code class="language-bash"># Edit the script to reduce threads
THREADS=2  # instead of 4
</code></pre>
<h3>❌ Problem: BAM file is empty or tiny</h3>
<p><strong>Check assembly and reads:</strong></p>
<pre><code class="language-bash"># Count contigs
grep -c "&gt;" 02_assembly/scaffolds.fasta

# Count reads
zcat 01_subsampled_reads/cave_R1.fastq.gz | wc -l
# Should be divisible by 4
</code></pre>
<hr>
<h2>Key Concepts Review</h2>
<p>Before moving to the next section, make sure you understand:</p>
<p>✅ <strong>Coverage = Abundance indicator</strong></p>
<ul>
<li>High coverage → abundant organism</li>
<li>Low coverage → rare organism</li>
</ul>
<p>✅ <strong>Mapping connects reads to assembly</strong></p>
<ul>
<li>Recovers abundance information lost during assembly</li>
<li>Allows us to quantify organism prevalence</li>
</ul>
<p>✅ <strong>Why we need sorted, indexed BAM files</strong></p>
<ul>
<li>Efficient access for downstream tools</li>
<li>Standard format for genomics</li>
</ul>
<p>✅ <strong>Quality metrics matter</strong></p>
<ul>
<li>Mapping percentage indicates assembly completeness</li>
<li>Proper pairing indicates assembly quality</li>
</ul>
<hr>
<h2>Next Steps</h2>
<p><strong>You're now ready for:</strong> <a href="https://claude.ai/chat/03_Anvio_Databases.md">Part 3 - Preparing Anvi'o Databases</a></p>
<p>In the next section, you'll:</p>
<ul>
<li>Create an Anvi'o contigs database</li>
<li>Import coverage information</li>
<li>Calculate tetranucleotide frequencies</li>
<li>Set up everything needed for interactive binning!</li>
</ul>
<hr>
<h2>Additional Resources</h2>
<p><strong>Understanding SAM/BAM format:</strong></p>
<ul>
<li><a href="https://samtools.github.io/hts-specs/SAMv1.pdf">SAM format specification</a></li>
<li><a href="https://davetang.org/wiki/tiki-index.php?page=SAMTools">Visual SAM/BAM explanation</a></li>
</ul>
<p><strong>BWA algorithm details:</strong></p>
<ul>
<li><a href="https://arxiv.org/abs/1303.3997">BWA MEM paper</a></li>
<li><a href="https://www.ecseq.com/support/ngs/read-mapping-what-is-it-used-for">How does read mapping work?</a></li>
</ul>
<p><strong>Coverage concepts:</strong></p>
<ul>
<li><a href="https://www.illumina.com/science/technology/next-generation-sequencing/plan-experiments/coverage.html">What is coverage depth?</a></li>
<li><a href="https://merenlab.org/2017/05/08/anvio-views/">Interpreting coverage in metagenomics</a></li>
</ul></body></html># Part 2: Mapping Reads and Calculating Coverage

## What You've Done So Far (Recap)

Before this tutorial begins, your instructors have already prepared the data for you:

1. ✅ **Collected cave water samples** from the Democratic Republic of Congo
2. ✅ **Extracted DNA** from all microorganisms in the sample
3. ✅ **Sequenced the DNA** using Illumina technology (150 bp paired-end reads)
4. ✅ **Assembled the reads** into longer contigs using metaSPAdes
5. ✅ **Subsampled the data** to a manageable size for this tutorial

**What you have now:**
- A FASTA file with assembled contigs (longer DNA sequences)
- Quality-filtered sequencing reads (paired-end FASTQ files)

**What you DON'T have yet:**
- Coverage information (how abundant is each contig?)
- Bins (which contigs belong to which organism?)

## What Is Coverage and Why Do We Need It?

### Back to the Beach Analogy

Remember our "Where's Wally?" beach scene? Imagine you're analyzing a photograph:

- **Some people appear large and clear** (they're close to the camera) = High abundance organisms
- **Some people are tiny dots in the background** (they're far away) = Low abundance organisms

**Coverage** tells us how many sequencing reads "observed" each contig. This is directly related to **how abundant** that organism was in the original sample.

### Coverage in Sequencing Terms

When we sequence a mixed sample:
- **High abundance organism** → More DNA → More reads generated → High coverage
- **Low abundance organism** → Less DNA → Fewer reads generated → Low coverage

**Coverage depth** = Number of reads that aligned to a particular position in a contig

**Example:**
```
Contig from abundant organism:
Position: 1 2 3 4 5 6 7 8 9 10
Reads:    █ █ █ █ █ █ █ █ █ █  (10× coverage)
          █ █ █ █ █ █ █ █ █ █
          █ █ █ █ █ █ █ █ █ █
          ... (many more)

Contig from rare organism:
Position: 1 2 3 4 5 6 7 8 9 10
Reads:    █ - █ - - █ - - █ -  (sparse, ~3× coverage)
```

### Why Coverage Matters for Binning

Remember: **Contigs from the same organism should have similar coverage!**

If Organism A is 10× more abundant than Organism B, then:
- All contigs from Organism A should have ~10× higher coverage
- All contigs from Organism B should have ~10× lower coverage

This is one of our key clues for binning (along with DNA composition).

## What We'll Do Today

To calculate coverage, we need to:

1. **Map the original sequencing reads back to the assembled contigs**
   - Like finding where each photo fragment came from in the full beach photo
2. **Count how many reads mapped to each contig**
   - This gives us the coverage depth
3. **Prepare the data for Anvi'o**
   - Anvi'o will visualize coverage alongside composition

## The Workflow: Step-by-Step

Here's the script we'll walk through together. Don't worry if it looks complicated - we'll explain each step!

```bash
#!/bin/bash
#
# Map reads back to assembly to calculate coverage
#

cd /scratch/leuven/347/vsc34774/EEG_2026

# Load required modules
module purge
module load cluster/wice/batch
module load BWA
module load libdeflate
module load SAMtools

# Set variables
INPUT_DIR="01_subsampled_reads"
ANVIO_DIR="04_anvio_prep"
OUTPUT_DIR="03_mapping"
ASSEMBLY_DIR="02_assembly"
THREADS=4

mkdir -p ${OUTPUT_DIR}

# ... (steps continue below)
```

Let's break down what each step does:

---

## Step 1: Reformat the Assembly for Anvi'o

```bash
echo "[$(date)] Starting scaffold reformatting..."
anvi-script-reformat-fasta \
    ${ASSEMBLY_DIR}/scaffolds.fasta \
    -o ${OUTPUT_DIR}/scaffolds_reform.fasta \
    --min-len 500 \
    --simplify-names \
    --report-file ${OUTPUT_DIR}/reformat_report.txt
```

### What's happening here?

**Why reformat?** Anvi'o is very particular about contig names. SPAdes (the assembler) creates complex names like:
```
>NODE_1_length_5234_cov_12.4523_ID_1001
```

Anvi'o prefers simple, clean names like:
```
>c_000000000001
```

**What the command does:**
- `--min-len 500`: Remove very short contigs (<500 bp)
  - Why? Short contigs have unreliable composition signals and add noise
- `--simplify-names`: Rename contigs to simple sequential IDs
  - Easier to work with in the interface
- `--report-file`: Creates a lookup table connecting old names → new names
  - Important if you need to trace back to original assemblies later

**Output:**
- `scaffolds_reform.fasta` - cleaned assembly with simple names
- `reformat_report.txt` - mapping of old → new names

**Expected result:**
```
Total num contigs ............: 8,234
Total num nucleotides ........: 42,156,892
Contigs removed (too short) ..: 1,456 (< 500 bp)
Contigs kept .................: 6,778
```

### 🤔 Student checkpoint:
- **Q:** Why remove short contigs?
- **A:** They're assembly artifacts or contain too little information for reliable binning

---

## Step 2: Index the Assembly

```bash
echo "[$(date)] Indexing reformatted assembly..."
bwa index ${OUTPUT_DIR}/scaffolds_reform.fasta
```

### What's happening here?

**The problem:** We have millions of short reads and thousands of contigs. How do we quickly find where each read came from?

**The solution:** Create an index (like a book index) that lets us search efficiently.

**BWA index** creates several index files:
- `.amb`, `.ann`, `.bwt`, `.pac`, `.sa`
- These allow ultra-fast searching using the Burrows-Wheeler Transform algorithm

**Analogy:** 
- Without index: Reading every page to find a word (slow!)
- With index: Jump directly to the page number (fast!)

**Expected runtime:** ~2-5 minutes for a typical tutorial dataset

---

## Step 3: Map Reads to Assembly

```bash
echo "[$(date)] Mapping reads to reformatted assembly..."
bwa mem \
    -t ${THREADS} \
    ${OUTPUT_DIR}/scaffolds_reform.fasta \
    ${INPUT_DIR}/cave_R1.fastq.gz \
    ${INPUT_DIR}/cave_R2.fastq.gz \
    > ${OUTPUT_DIR}/cave.sam
```

### What's happening here?

This is the **key step** where we figure out which reads came from which contigs!

**BWA MEM algorithm:**
1. Takes each read pair (R1 and R2)
2. Searches the assembly for the best matching location
3. Records the match in SAM format (Sequence Alignment/Map)

**Parameters explained:**
- `-t ${THREADS}`: Use 4 CPU cores for speed
- First file: Reference (the assembly we're mapping TO)
- Second/third files: Reads (what we're mapping)

**What happens to reads:**
- **Properly paired:** Both R1 and R2 map to the same contig → Good!
- **Unpaired:** Only one read maps → Less confident
- **Unmapped:** Neither read maps → Could be from unbinned organism or sequencing error

**Expected runtime:** ~10-30 minutes depending on dataset size

**Output:** `cave.sam` - a text file describing where each read mapped

**SAM format preview:**
```
READ_ID    FLAG  CONTIG    POS   MAPQ  CIGAR    ...
ERR123_1   99    c_0001    1234  60    150M     ...
ERR123_2   147   c_0001    1384  60    150M     ...
```

### 🤔 Student checkpoint:
- **Q:** Why do we map reads back if we already assembled them?
- **A:** Assembly creates contigs but loses abundance information. Mapping recovers this!

---

## Step 4: Convert SAM to BAM and Sort

```bash
echo "[$(date)] Converting SAM to BAM..."
samtools view -@ ${THREADS} -bS ${OUTPUT_DIR}/cave.sam \
    -o ${OUTPUT_DIR}/cave.unsorted.bam

echo "[$(date)] Sorting BAM..."
samtools sort -@ ${THREADS} ${OUTPUT_DIR}/cave.unsorted.bam \
    -o ${OUTPUT_DIR}/cave.bam
```

### What's happening here?

**SAM → BAM conversion:**
- SAM = text format (human-readable, HUGE file size)
- BAM = binary format (compressed, ~5-10× smaller)

**Why sort?**
Sorting orders alignments by:
1. Contig name (alphabetically)
2. Position along contig (numerically)

This makes downstream analysis MUCH faster - like organizing a library by call number!

**Sorted order example:**
```
c_0001  position 100
c_0001  position 105
c_0001  position 120
c_0002  position 50
c_0002  position 78
```

**Expected file sizes:**
- `cave.sam`: ~5-15 GB (deleted after conversion)
- `cave.bam`: ~500 MB - 2 GB (much smaller!)

---

## Step 5: Clean Up Intermediate Files

```bash
echo "[$(date)] Cleaning up intermediate files..."
rm ${OUTPUT_DIR}/cave.sam
rm ${OUTPUT_DIR}/cave.unsorted.bam
```

### What's happening here?

**Why delete?**
- SAM files are huge and we have the compressed BAM version
- Unsorted BAM is redundant - we only need the sorted version
- Saves disk space (important on shared HPC systems!)

**Files kept:**
- ✅ `cave.bam` - sorted, compressed alignments
- ✅ All FASTA files
- ✅ Index files

---

## Step 6: Index the BAM File

```bash
echo "[$(date)] Indexing BAM file..."
samtools index ${OUTPUT_DIR}/cave.bam
```

### What's happening here?

Creates `cave.bam.bai` - an index for rapid random access to the BAM file.

**Why needed?**
- Anvi'o needs to quickly access coverage for specific contigs
- Without index: Must read entire BAM sequentially (slow!)
- With index: Jump directly to specific contig (fast!)

**Analogy:** Like chapter markers in a video - lets you skip to specific sections instantly

---

## Step 7: Generate Mapping Statistics

```bash
echo "[$(date)] Generating mapping statistics..."
samtools flagstat ${OUTPUT_DIR}/cave.bam > ${OUTPUT_DIR}/cave_mapping_stats.txt

cat ${OUTPUT_DIR}/cave_mapping_stats.txt
```

### What's happening here?

`samtools flagstat` counts different types of alignments:

**Example output:**
```
12,456,789 + 0 in total (QC-passed reads + QC-failed reads)
0 + 0 secondary
0 + 0 supplementary
0 + 0 duplicates
11,234,567 + 0 mapped (90.18% : N/A)
12,456,789 + 0 paired in sequencing
6,228,394 + 0 read1
6,228,395 + 0 read2
10,123,456 + 0 properly paired (81.27% : N/A)
10,890,123 + 0 with itself and mate mapped
344,444 + 0 singletons (2.76% : N/A)
```

### 📊 How to interpret these numbers:

| Metric | What it means | Good value |
|--------|---------------|------------|
| **Total reads** | All reads processed | (depends on dataset) |
| **Mapped** | Reads that aligned to assembly | **>80% is good** |
| **Properly paired** | Both R1 and R2 aligned as expected | **>70% is good** |
| **Singletons** | Only one read of pair mapped | Lower is better |

**Red flags:**
- ⚠️ <60% mapped → Poor assembly quality or contamination
- ⚠️ <50% properly paired → Assembly fragmentation issues
- ⚠️ >20% singletons → Possible misassembly or strain variation

### 🤔 Student checkpoint:
- **Q:** What if only 40% of reads mapped?
- **A:** Could mean: (1) Assembly is incomplete, (2) Reads contain contamination, (3) High microbial diversity

---

## Step 8: Calculate Per-Contig Coverage

```bash
echo "[$(date)] Calculating per-contig coverage..."
samtools depth ${OUTPUT_DIR}/cave.bam | \
    awk '{sum[$1]+=$3; count[$1]++} END {for(contig in sum) print contig"\t"sum[contig]/count[contig]}' | \
    sort -k1,1 > ${OUTPUT_DIR}/cave_coverage.txt
```

### What's happening here?

This is where we calculate the **average coverage depth** for each contig!

**Breaking down the pipeline:**

1. **`samtools depth`**: 
   - Outputs coverage at EVERY position
   - Format: `contig_name  position  depth`
   ```
   c_0001  1  12
   c_0001  2  14
   c_0001  3  15
   ...
   ```

2. **`awk` magic**:
   - `sum[$1]+=$3`: For each contig, add up all depths
   - `count[$1]++`: Count how many positions
   - `sum[contig]/count[contig]`: Calculate average
   
   **What it does:**
   ```
   c_0001 has positions 1-1000 with depths summing to 12,000
   → Average coverage = 12,000 / 1,000 = 12×
   ```

3. **`sort`**: Alphabetize by contig name

**Output file format:**
```
c_000000000001    45.2
c_000000000002    128.7
c_000000000003    8.3
c_000000000004    89.1
```

**What these numbers mean:**
- `45.2×` = On average, 45 reads covered each position (moderate abundance)
- `128.7×` = Very high coverage (abundant organism)
- `8.3×` = Low coverage (rare organism or poor assembly)

### 📊 Coverage interpretation guide:

| Coverage | Interpretation | Binning confidence |
|----------|----------------|-------------------|
| **<5×** | Very rare organism OR assembly error | ⚠️ Low confidence |
| **5-20×** | Low abundance organism | ⚙️ Moderate |
| **20-100×** | Medium abundance | ✅ Good |
| **>100×** | High abundance | ✅ Excellent |

---

## What Happens Next?

Now that we have:
- ✅ Reformatted contigs (clean names)
- ✅ BAM file (read alignments)
- ✅ Coverage information (abundance data)

**Next steps:**
1. Import this data into Anvi'o
2. Calculate tetranucleotide frequencies (composition)
3. Combine coverage + composition for binning
4. Visualize in the interactive interface!

---

## Your Turn: Running the Script

### On the VSC System

1. **Navigate to the course directory:**
   ```bash
   cd /scratch/leuven/347/vsc34774/EEG_2026
   ```

2. **Check that input files exist:**
   ```bash
   ls 01_subsampled_reads/
   ls 02_assembly/scaffolds.fasta
   ```

3. **Run the mapping script:**
   ```bash
   bash scripts/02_mapping.sh
   ```

4. **Monitor progress:**
   - Watch the terminal for progress messages
   - Each step prints a timestamp and status
   - Expected total runtime: ~30-60 minutes

5. **Check the output:**
   ```bash
   ls -lh 03_mapping/
   ```

   **You should see:**
   - `scaffolds_reform.fasta` - reformatted assembly
   - `cave.bam` - sorted alignments
   - `cave.bam.bai` - index
   - `cave_coverage.txt` - coverage values
   - `cave_mapping_stats.txt` - statistics

### Viewing Your Results

**Check mapping statistics:**
```bash
cat 03_mapping/cave_mapping_stats.txt
```

**Preview coverage values:**
```bash
head -20 03_mapping/cave_coverage.txt
```

**Count how many contigs you have:**
```bash
wc -l 03_mapping/cave_coverage.txt
```

**Find the highest coverage contigs:**
```bash
sort -k2 -n -r 03_mapping/cave_coverage.txt | head -10
```

**Find the lowest coverage contigs:**
```bash
sort -k2 -n 03_mapping/cave_coverage.txt | head -10
```

---

## Understanding Your Coverage Distribution

### Quick Statistics with AWK

**Calculate coverage statistics:**
```bash
awk '{sum+=$2; sumsq+=$2*$2; if(NR==1){min=$2; max=$2}} 
     $2>max{max=$2} $2<min{min=$2} 
     END{print "Mean:", sum/NR; 
         print "Min:", min; 
         print "Max:", max; 
         print "StdDev:", sqrt(sumsq/NR - (sum/NR)^2)}' \
     03_mapping/cave_coverage.txt
```

**Example output:**
```
Mean: 42.6
Min: 2.1
Max: 387.4
StdDev: 38.2
```

### What This Tells You

**Wide range (min=2, max=387):**
- Good! Indicates diverse organisms with different abundances
- You'll see clear separation in Anvi'o

**Narrow range (min=20, max=25):**
- All organisms similarly abundant
- Harder to separate by coverage alone
- Will rely more on composition signals

---

## Common Issues and Solutions

### ❌ Problem: "command not found: bwa"

**Solution:**
```bash
module load BWA
module load SAMtools
```

### ❌ Problem: Very low mapping percentage (<40%)

**Possible causes:**
1. Assembly quality issues
2. Adapter contamination in reads
3. Host DNA contamination

**Check:**
```bash
# Look at unmapped reads
samtools view -f 4 03_mapping/cave.bam | head
```

### ❌ Problem: Out of memory error

**Solution:** Use fewer threads or request more memory:
```bash
# Edit the script to reduce threads
THREADS=2  # instead of 4
```

### ❌ Problem: BAM file is empty or tiny

**Check assembly and reads:**
```bash
# Count contigs
grep -c ">" 02_assembly/scaffolds.fasta

# Count reads
zcat 01_subsampled_reads/cave_R1.fastq.gz | wc -l
# Should be divisible by 4
```

---

## Key Concepts Review

Before moving to the next section, make sure you understand:

✅ **Coverage = Abundance indicator**
- High coverage → abundant organism
- Low coverage → rare organism

✅ **Mapping connects reads to assembly**
- Recovers abundance information lost during assembly
- Allows us to quantify organism prevalence

✅ **Why we need sorted, indexed BAM files**
- Efficient access for downstream tools
- Standard format for genomics

✅ **Quality metrics matter**
- Mapping percentage indicates assembly completeness
- Proper pairing indicates assembly quality

---

## Next Steps

**You're now ready for:** [[Part 3 - Preparing Anvi'o Databases](https://claude.ai/chat/03_Anvio_Databases.md)](03_Anvio_Databases.md)

In the next section, you'll:
- Create an Anvi'o contigs database
- Import coverage information
- Calculate tetranucleotide frequencies
- Set up everything needed for interactive binning!

---

## Additional Resources

**Understanding SAM/BAM format:**
- [[SAM format specification](https://samtools.github.io/hts-specs/SAMv1.pdf)](https://samtools.github.io/hts-specs/SAMv1.pdf)
- [[Visual SAM/BAM explanation](https://davetang.org/wiki/tiki-index.php?page=SAMTools)](https://davetang.org/wiki/tiki-index.php?page=SAMTools)

**BWA algorithm details:**
- [[BWA MEM paper](https://arxiv.org/abs/1303.3997)](https://arxiv.org/abs/1303.3997)
- [[How does read mapping work?](https://www.ecseq.com/support/ngs/read-mapping-what-is-it-used-for)](https://www.ecseq.com/support/ngs/read-mapping-what-is-it-used-for)

**Coverage concepts:**
- [[What is coverage depth?](https://www.illumina.com/science/technology/next-generation-sequencing/plan-experiments/coverage.html)](https://www.illumina.com/science/technology/next-generation-sequencing/plan-experiments/coverage.html)
- [[Interpreting coverage in metagenomics](https://merenlab.org/2017/05/08/anvio-views/)](https://merenlab.org/2017/05/08/anvio-views/)