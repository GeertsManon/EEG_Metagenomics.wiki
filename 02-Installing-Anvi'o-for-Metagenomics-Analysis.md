# Introduction

This guide will walk you through installing Anvi'o on the VSC (Vlaams Supercomputer Centrum) infrastructure. These instructions are adapted from:

- **VSC documentation:** [Install Miniconda](https://docs.vscentrum.be/compute/software/python_package_management.html#install-miniconda)
- **Anvi'o official installation guide:** [Installing Anvi'o on Linux](https://anvio.org/install/linux/stable/)

For more detailed information or troubleshooting, please consult these official sources.

---

# What you'll install

## Conda
**Conda** is a package manager that helps you install and manage software environments. Think of it as an app store for scientific software. It keeps different tools organized and prevents conflicts between software versions. We will need this in order to download Anvi'o. 

📚 [Conda Documentation](https://docs.conda.io/projects/conda/en/latest/)

## Anvi'o
**Anvi'o** (Analysis and Visualization platform for 'omics data) is an interactive platform for genome binning and visualization. We'll use it to manually group assembled contigs into genome bins - essentially reconstructing individual genomes from mixed microbial communities.

🌐 [Anvi'o Website](https://anvio.org/) | 📖 [Anvi'o Tutorials](https://anvio.org/learn/)

---

# Installation steps

**Step 1**: Install Miniconda

Download and install Miniconda (a lightweight version of Conda):
```bash
# Download Miniconda installer
wget https://repo.continuum.io/miniconda/Miniconda3-latest-Linux-x86_64.sh

# Install to your data directory
bash Miniconda3-latest-Linux-x86_64.sh -b -p $VSC_DATA/miniconda3
```
If the installation command doesn't work (you see an error about the path), try using the full path instead of the `$VSC_DATA` variable:
```bash
# First, find your VSC user number
pwd
# This shows something like: /user/leuven/347/vsc34774
```

Your VSC user number is the last part (e.g., `vsc34774`). Now construct your full path: 
- Replace XXX with your faculty number (e.g., 347), which comes from the middle part of your home directory path shown by `pwd`
- Replace vscXXXXX with your VSC username (e.g., vsc34774)

```
bash Miniconda3-latest-Linux-x86_64.sh -b -p /data/leuven/XXX/vscXXXXX/miniconda3
```

Example for user vsc34774:
```bash
bash Miniconda3-latest-Linux-x86_64.sh -b -p /data/leuven/347/vsc34774/miniconda3
```

**Step 2**: Configure Your Shell

Add Conda to your PATH so you can use it from anywhere:
```bash
# Edit your bash configuration file
nano ~/.bashrc

# Add this line at the end:
export PATH="${VSC_DATA}/miniconda3/bin:${PATH}"

# Save and exit (Ctrl+X, then Y, then Enter)

# Reload your configuration
source ~/.bashrc
```

**Step 3**: Verify Conda Installation
```bash
# Check Conda is accessible
which conda

# Check version
conda --version
```
> ❓ **Question**: What version of Conda did you install?

**Step 4**: Accept Conda Terms of Service (if needed)

If you see an error about Terms of Service when creating environments, run:
```bash
conda tos accept --override-channels --channel https://repo.anaconda.com/pkgs/main
conda tos accept --override-channels --channel https://repo.anaconda.com/pkgs/r
```

**Step 5**: Create Anvi'o Environment

Create a dedicated environment for Anvi'o with Python 3.10:
```bash
conda create -y --name anvio-9 python=3.10
```

**Step 6**: Activate Environment and Install Anvi'o
```bash
# Activate the new environment
source activate anvio-9

# Download Anvi'o v9
curl -L https://github.com/merenlab/anvio/releases/download/v9/anvio-9.tar.gz \
    --output $VSC_DATA/anvio-9.tar.gz

# Install Anvi'o
pip install $VSC_DATA/anvio-9.tar.gz

# Install required dependencies
conda install -y -c conda-forge -c bioconda python=3.10 hmmer prodigal
conda install -c conda-forge nodejs
```

**Step 7**: Download databases

```
module load DIAMOND
anvi-setup-scg-taxonomy --scgs-taxonomy-data-dir $VSC_DATA --num-threads 7
```

```
WARNING
===============================================
Please remember that the data anvi'o uses for SCG taxonomy is a courtesy of The
Genome Taxonomy Database (GTDB), an initiative to establish a standardised
microbial taxonomy based on genome phylogeny, primarly funded by tax payers in
Australia. Please don't forget to cite the original work, doi:10.1038/nbt.4229
by Parks et al to explicitly mention the source of databases anvi'o relies upon
to estimate genome level taxonomy. If you are not sure how it should look like
in your methods sections, anvi'o developers will be happy to help you if you
can't find any published example to get inspiration.
```

**Step 8**: Verify Installation
```bash
# Check Anvi'o version
anvi-interactive --version
```

You should see: 
```
Anvi'o .......................................: eunice (v9)                                                                                                                                                           
Python .......................................: 3.10.19                                                                                                                                                               

Profile database .............................: 40                                                                                                                                                                    
Contigs database .............................: 24                                                                                                                                                                    
Pan database .................................: 21                                                                                                                                                                    
Genome data storage ..........................: 7                                                                                                                                                                     
Structure database ...........................: 2                                                                                                                                                                     
Metabolic modules database ...................: 4                                                                                                                                                                     
tRNA-seq database ............................: 2                                                                                                                                                                     
Genes database ...............................: 6                                                                                                                                                                     
Auxiliary data storage .......................: 2                                                                                                                                                                     
Workflow configurations ......................: 4                                                                                                                                                                     
```

---

# Troubleshooting

**Problem:** `conda: command not found`

**Solution:** Make sure you ran `source ~/.bashrc` or open a new terminal

---

**Problem:** Terms of Service error

**Solution:** Run the `conda tos accept` commands from Step 4

---

**Problem:** Installation fails

**Solution:** Check you have enough space in `$VSC_DATA`. You can do this by typing `myquota`.

---

**Still having issues?**

If you've tried the solutions above and are still experiencing problems, please contact:

📧 **Manon Geerts:** [manon.geerts@kuleuven.be](mailto:manon.geerts@kuleuven.be)

Please include:
- The exact error message you're seeing
- Which step you're stuck on
