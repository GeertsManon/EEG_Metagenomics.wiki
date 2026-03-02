## Step 1: Connect to the supercomputer

<img alt="image" src="https://github.com/user-attachments/assets/e3e0084c-6ac2-4f4c-8af2-d0ac31de8a93" />


## Step 2: Request an interactive session

<img alt="image" src="https://github.com/user-attachments/assets/f3c32592-6e27-4e9f-b5c5-f1e9e7f6b606" />


- **`srun`** — SLURM command to submit and run an interactive job on the cluster

- **`-A lp_edu_eeg_2026`** — account/allocation to charge the compute time to; in this case the course allocation for EEG 2026 (**`-A`** is the same as  **`--account`)**

- **`-M genius`** — specifies the cluster to run on; Genius is one of KU Leuven's Tier-2 clusters (**`-M`** is the same as **`--cluster`**)

- **`--cpus-per-task=8`** — request 8 CPU threads for your session

- **`--time=3:00:00`** — maximum walltime of 3 hours; the job will be killed after this, regardless of what's running

- **`--pty`** — allocate a pseudo-terminal, needed for interactive sessions

- **`bash`** — start a bash shell as the interactive session

- **`-l`** — login shell, meaning it loads your full environment (`.bash_profile`, conda, modules, etc.) just like a normal login would