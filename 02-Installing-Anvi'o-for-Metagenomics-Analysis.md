# Introduction

This guide will walk you through installing Anvi'o on the VSC (Vlaams Supercomputer Centrum) infrastructure and on your local machine. These instructions are adapted from:

- **Miniconda installation**:
    - [Install Miniconda locally](https://www.anaconda.com/docs/getting-started/miniconda/install)
    - [Install Miniconda on the VSC](https://docs.vscentrum.be/compute/software/python_package_management.html#install-miniconda)
- **Anvi'o official installation guides:** 
    - [Installing Anvi'o on Linux](https://anvio.org/install/linux/stable/)
    - [Installing Anvi'o on Mac OSX](https://anvio.org/install/macos/stable/)
    - [Installing Anvi'o on Windows](https://anvio.org/install/windows/stable/)

For more detailed information or troubleshooting, please consult these official sources.

# What you'll install

## Conda
**Conda** is a package manager that helps you install and manage software environments. Think of it as an app store for scientific software. It keeps different tools organized and prevents conflicts between software versions. We will need this in order to download Anvi'o. 

📚 [Conda Documentation](https://docs.conda.io/projects/conda/en/latest/)

## Anvi'o
**Anvi'o** (Analysis and Visualization platform for 'omics data) is an interactive platform for genome binning and visualization. We'll use it to manually group assembled contigs into genome bins - essentially reconstructing individual genomes from mixed microbial communities.

🌐 [Anvi'o Website](https://anvio.org/) | 📖 [Anvi'o Tutorials](https://anvio.org/learn/)

# How you'll install

The installation steps differ depending on your working environment. Due to OpenOnDemand capacity limitations (~20 concurrent users), we recommend:
- **Mac users:** work locally on your computer: [**Installation Steps for Mac**](https://github.com/GeertsManon/EEG_Metagenomics/wiki/02-Installing-Anvi'o-for-Metagenomics-Analysis#installation-steps-for-mac)
- **Windows users:** work locally on your computer: [**Installation Steps for Windows**](https://github.com/GeertsManon/EEG_Metagenomics/wiki/02-Installing-Anvi'o-for-Metagenomics-Analysis#installation-steps-for-windows) 
- Alternatively, we can work on the VSC supercomputer: [**Installation Steps for VSC Supercomputer**](https://github.com/GeertsManon/EEG_Metagenomics/wiki/02-Installing-Anvi'o-for-Metagenomics-Analysis#installation-steps-for-vsc-supercomputer)

## Installation steps for VSC Supercomputer

**Step 1**: Install Miniconda

Download and install Miniconda (a lightweight version of conda):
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

**Step 2**: Configure your shell

Add conda to your PATH so you can use it from anywhere:
```bash
# Edit your bash configuration file
nano ~/.bashrc

# Add this line at the end:
export PATH="${VSC_DATA}/miniconda3/bin:${PATH}"

# Save and exit (Ctrl+X, then Y, then Enter)

# Reload your configuration
source ~/.bashrc
```

**Step 3**: Verify conda installation
```bash
# Check conda is accessible
which conda

# Check version
conda --version
```
> ❓ **Question**: What version of conda did you install?

**Step 4**: Accept conda Terms of Service (if needed)

If you see an error about Terms of Service when creating environments, run:
```bash
conda tos accept --override-channels --channel https://repo.anaconda.com/pkgs/main
conda tos accept --override-channels --channel https://repo.anaconda.com/pkgs/r
```

**Step 5**: Create Anvi'o environment

Create a dedicated environment for Anvi'o with Python 3.10:
```bash
conda deactivate
conda remove -n anvio-9 --all -y
conda create -y --name anvio-9 python=3.10 pip -c conda-forge
```

**Step 6**: Activate environment and install Anvi'o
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

**Step 8**: Verify installation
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

## Installation steps for Mac

**Step 0**: Start by opening your `Terminal` and going to your HOME directory: 

```
cd $HOME
```

**Step 1**: Install Miniconda

First, determine which architecture your Mac is built on: 

```
sysctl -n machdep.cpu.brand_string
```

- If the output of this command starts with `Apple M`, download `Miniconda` like this:
```bash
curl -O https://repo.anaconda.com/miniconda/Miniconda3-latest-MacOSX-arm64.sh -o ~/miniconda.sh
```

- If the output of this command starts with `Intel`, download `Miniconda` like this:
```bash
curl -O https://repo.anaconda.com/miniconda/Miniconda3-latest-MacOSX-x86_64.sh -o ~/miniconda.sh
```

And now install: 
```bash
bash ~/miniconda.sh -b -p $HOME/miniconda
```

**Step 2**: Configure your shell

Add conda to your PATH so you can use it from anywhere. First, check which shell you're using:
```bash
echo $SHELL
```

- If the output is `/bin/zsh` (default on macOS Catalina and newer):
```bash
nano ~/.zshrc
```

- If the output is `/bin/bash` (older macOS versions):
```bash
nano ~/.bashrc
```

Add this line at the end:
```bash
export PATH="$HOME/miniconda/bin:$PATH"
```

Save and exit (Ctrl+X, then Y, then Enter)


Reload your configuration: 
- For zsh:
```bash
source ~/.zshrc
```

- For bash:
```bash
source ~/.bashrc
```

**Step 3**: Verify conda installation
```bash
# Check version
conda --version
```

**Step 4**: Accept conda Terms of Service (if needed)

If you see an error about Terms of Service when creating environments, run:
```bash
conda tos accept --override-channels --channel https://repo.anaconda.com/pkgs/main
conda tos accept --override-channels --channel https://repo.anaconda.com/pkgs/r
```

> ❓ **Question**: What version of conda did you install?

**Step 5**: Create Anvi'o environment

Create a dedicated environment for Anvi'o with Python 3.10:
```bash
conda deactivate
conda remove -n anvio-9 --all -y
conda create -y --name anvio-9 python=3.10 pip -c conda-forge
```

**Step 6**: Activate environment and install Anvi'o
```bash
# Activate the new environment
conda activate anvio-9

# Install required dependencies
conda install -y -c conda-forge -c bioconda python=3.10 hmmer prodigal diamond nodejs anaconda::cmake

# Download Anvi'o v9 python source package
curl -L https://github.com/merenlab/anvio/releases/download/v9/anvio-9.tar.gz \
    --output $HOME/anvio-9.tar.gz

# Some packages may require installation with a more up-to-date C compiler on Mac OSX. Hence, please run the following commands first:
export CC=/usr/bin/clang
export CXX=/usr/bin/clang++

# Install Anvi'o
pip install $HOME/anvio-9.tar.gz
```

**Step 7**: Download databases

To assign taxonomy to our microbial genomes, we need a reference database of known organisms. We'll use the [**Genome Taxonomy Database (GTDB)**](https://gtdb.ecogenomic.org/), which provides standardized taxonomic classifications based on genome phylogeny for bacteria and archaea. This database enables Anvi'o to compare single-copy core genes in your contigs against thousands of reference genomes to predict which organisms are present in your sample.

First, let's determine how many CPU threads your Mac has available:
```bash
sysctl -n hw.ncpu
```

Use `hw.ncpu` value minus 2-3 to leave resources for your system. Fill in and run: 

```
NUM_THREADS=xxx
```

Then run: 
```
anvi-setup-scg-taxonomy --scgs-taxonomy-data-dir $HOME --num-threads $NUM_THREADS
```

**Step 8**: Verify installation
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

## Installation steps for Windows

Before installing Miniconda and Anvi'o on your computer, you need to set up the Linux Subsystem for Windows first. You must be running Windows 10 version 2004 or higher. 

**Step 1**: Check if `Powershell` is accessible by clicking the Windows icon (bottom-left) and typing `Powershell` into the search bar. If you do not have `Powershell` installed, follow these instructions to install it: 
- [Installing Linux Subsystem for Windows](https://learn.microsoft.com/en-us/windows/wsl/install)

Then, open `Powershell` and go to your HOME directory: 

```
cd $HOME
```

**Step 2**: Install Miniconda:
```
Invoke-WebRequest -Uri "https://repo.anaconda.com/miniconda/Miniconda3-latest-Windows-x86_64.exe" -OutFile ".\miniconda.exe"
Start-Process -FilePath ".\miniconda.exe" -ArgumentList "/S" -Wait
del .\miniconda.exe
```

After installing, open `Anaconda Powershell Prompt` by clicking the Windows icon (bottom-left) and typing `Anaconda Powershell Prompt` into the search bar to use Miniconda.

For more details, 
- [Installing Miniconda on Windows via PowerShell](https://www.anaconda.com/docs/getting-started/miniconda/install#powershell)

**Step 3**: Verify conda installation
```
# Check version
conda --version
```
> ❓ **Question**: What version of conda did you install?

**Step 4**: Create Anvi'o environment

Create a dedicated environment for Anvi'o with Python 3.10:
```
conda deactivate
conda remove -n anvio-9 --all -y
conda create -y --name anvio-9 python=3.10 pip -c conda-forge
```

**Step 5**: Activate environment and install Anvi'o
```
# Activate the new environment
conda activate anvio-9

# Install required dependencies
conda install -y -c conda-forge -c bioconda python=3.10 hmmer prodigal diamond nodejs anaconda::cmake

# Download Anvi'o v9 python source package
curl -L https://github.com/merenlab/anvio/releases/download/v9/anvio-9.tar.gz \
    --output anvio-9.tar.gz

# Install Anvi'o
pip install anvio-9.tar.gz
```

If you received an error, please go to [Installing Anvi'o on Windows](https://anvio.org/install/windows/stable/)

**Step 6**: Download databases

To assign taxonomy to our microbial genomes, we need a reference database of known organisms. We'll use the [**Genome Taxonomy Database (GTDB)**](https://gtdb.ecogenomic.org/), which provides standardized taxonomic classifications based on genome phylogeny for bacteria and archaea. This database enables Anvi'o to compare single-copy core genes in your contigs against thousands of reference genomes to predict which organisms are present in your sample.

First, let's determine how many CPU threads your Windows computer has available:
```
(Get-CimInstance -ClassName Win32_Processor).NumberOfLogicalProcessors
```

Use the output value minus 2-3 to leave resources for your system. Fill in and run: 
```
NUM_THREADS=xxx
```

Then run: 
```
anvi-setup-scg-taxonomy --scgs-taxonomy-data-dir ~ --num-threads $NUM_THREADS
```

**Step 7**: Verify installation
```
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

# Troubleshooting

For more detailed information or troubleshooting, please consult these official sources:
- **Anvi'o official installation guides:** 
    - [Installing Anvi'o on Linux](https://anvio.org/install/linux/stable/)
    - [Installing Anvi'o on Mac OSX](https://anvio.org/install/macos/stable/)
    - [Installing Anvi'o on Windows](https://anvio.org/install/windows/stable/)

If you've tried the solutions above and are still experiencing problems, please contact:

📧 **Manon Geerts:** [manon.geerts@kuleuven.be](mailto:manon.geerts@kuleuven.be)

Please include:
- Which system you're working on. If you're using a Mac, include information found in `About This Mac`.
- The exact error message you're seeing
- Which step you're stuck on

