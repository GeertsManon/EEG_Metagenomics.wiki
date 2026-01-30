# Introduction

This guide will walk you through installing Anvi'o on the VSC (Vlaams Supercomputer Centrum) infrastructure. These instructions are adapted from:

- **VSC documentation:** [Install Miniconda](https://docs.vscentrum.be/compute/software/python_package_management.html#install-miniconda)
- **Anvi'o official installation guide:** [Installing Anvi'o on Linux](https://anvio.org/install/linux/stable/)

For more detailed information or troubleshooting, please consult these official sources.

# What you'll install

## Conda
**Conda** is a package manager that helps you install and manage software environments. Think of it as an app store for scientific software. It keeps different tools organized and prevents conflicts between software versions. We will need this in order to download Anvi'o. 

📚 [Conda Documentation](https://docs.conda.io/projects/conda/en/latest/)

## Anvi'o
**Anvi'o** (Analysis and Visualization platform for 'omics data) is an interactive platform for genome binning and visualization. We'll use it to manually group assembled contigs into genome bins - essentially reconstructing individual genomes from mixed microbial communities.

🌐 [Anvi'o Website](https://anvio.org/) | 📖 [Anvi'o Tutorials](https://anvio.org/learn/)

# How you'll install

The installation steps differ depending on your working environment. Please follow the appropriate guide for your system:

If you're using the VSC cluster for the course, follow these instructions:

👉 [**Installation Steps for VSC Supercomputer**](https://github.com/GeertsManon/EEG_Metagenomics/wiki/02-Installing-Anvi'o-for-Metagenomics-Analysis#installation-steps-for-working-on-the-supercomputer)

If you prefer to work on your personal Mac (Intel or Apple Silicon):

👉 [**Installation Steps for Mac**](https://github.com/GeertsManon/EEG_Metagenomics/wiki/02-Installing-Anvi'o-for-Metagenomics-Analysis#installation-steps-for-working-on-a-mac-computer)

If you prefer to work on your personal Windows (at your own risk, though ;-) ):

👉 [**Installation Steps for Windows**](https://github.com/GeertsManon/EEG_Metagenomics/wiki/02-Installing-Anvi'o-for-Metagenomics-Analysis#installation-steps-for-working-on-a-mac-computer)

# Installation steps for VSC Supercomputer

**Step 1**: Install Miniconda

Download and install Miniconda (a lightweight version of Conda):
```bash
# Download Miniconda installer
wget https://repo.continuum.io/miniconda/Miniconda3-latest-Linux-x86_64.sh

# Install to your data directory
bash Miniconda3-latest-Linux-x86_64.sh -b -p $VSC_DATA/miniconda3
```

If the installation command didn't work (error about the path), try using the full path instead of the `$VSC_DATA` variable:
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

To assign taxonomy to our microbial genomes, we need a reference database of known organisms. We'll use the [**Genome Taxonomy Database (GTDB)**](https://gtdb.ecogenomic.org/), which provides standardized taxonomic classifications based on genome phylogeny for bacteria and archaea. This database enables Anvi'o to compare single-copy core genes in your contigs against thousands of reference genomes to predict which organisms are present in your sample.

```
module load DIAMOND
anvi-setup-scg-taxonomy --scgs-taxonomy-data-dir $VSC_DATA --num-threads 7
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

# Installation steps for Mac

**Step 1**: Install Miniconda

Download and install Miniconda (a lightweight version of Conda):
```bash
# For Intel Macs:
wget https://repo.anaconda.com/miniconda/Miniconda3-latest-MacOSX-x86_64.sh -O ~/miniconda.sh

# For Apple Silicon Macs (M1/M2/M3):
wget https://repo.anaconda.com/miniconda/Miniconda3-latest-MacOSX-arm64.sh -O ~/miniconda.sh

# Install Miniconda
bash ~/miniconda.sh -b -p $HOME/miniconda
```

**Step 2**: Configure Your Shell

Add Conda to your PATH so you can use it from anywhere:
```bash
# First, check which shell you're using
echo $SHELL

# If output is /bin/zsh (default on macOS Catalina and newer):
nano ~/.zshrc

# If output is /bin/bash (older macOS versions):
nano ~/.bashrc

# Add this line at the end:
export PATH="$HOME/miniconda/bin:$PATH"

# Save and exit (Ctrl+X, then Y, then Enter)

# Reload your configuration
# For zsh:
source ~/.zshrc

# For bash:
source ~/.bashrc
```

**💡 Tip:** Most modern Macs (2019+) use **zsh** by default. If `echo $SHELL` shows `/bin/zsh`, use `~/.zshrc`. Older Macs use **bash** and need `~/.bashrc`.

**Step 3**: Verify Conda Installation
```bash
# Check Conda is accessible
which conda
# Should output: /Users/yourname/miniconda/bin/conda

# Check version
conda --version
# Should output something like: conda 24.1.2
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
conda install -y -c conda-forge -c bioconda python=3.10 hmmer prodigal diamond nodejs
```

**Step 7**: Download databases

To assign taxonomy to our microbial genomes, we need a reference database of known organisms. We'll use the [**Genome Taxonomy Database (GTDB)**](https://gtdb.ecogenomic.org/), which provides standardized taxonomic classifications based on genome phylogeny for bacteria and archaea. This database enables Anvi'o to compare single-copy core genes in your contigs against thousands of reference genomes to predict which organisms are present in your sample.

```
anvi-setup-scg-taxonomy --scgs-taxonomy-data-dir $HOME --num-threads 7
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

# Installation steps for Windows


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
