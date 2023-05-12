## Installation

### Installing via Bioconda 

‼️This is the **preferred method**.‼️

In order to use this worklow, you need [`conda`](https://docs.conda.io/projects/conda/en/latest/user-guide/install/index.html) to be installed (to install `conda`, please follow the instructions [here](https://docs.conda.io/projects/conda/en/latest/user-guide/install/index.html)).

```bash
# Create a new conda environment with kgwasflow 
# and its dependencies
conda create -c bioconda -n kgwasflow kgwasflow

# Activate kGWASflow conda environment
conda activate kgwasflow

# test kGWASflow
kgwasflow --help
```

***

### Installing via GitHub (Alternative Method)

Alternatively, kGWASflow can be installed by cloning [the GitHub repository](https://github.com/akcorut/kGWASflow).

```bash
# Clone this repository to your local machin
git clone https://github.com/akcorut/kGWASflow.git

# Change into the kGWASflow directory
cd kGWASflow
```

After cloning the GitHub repo, you can install snakemake and the other dependencies using `conda` as below:

```bash
# This assumes conda is installed
conda env create -f environment.yaml

# Activate kGWASflow conda environment
conda activate kGWASflow
```

Finally, you can install kGWASflow using the setup script as below:

```bash
# Install kgwasflow
python setup.py install

# Test kgwasflow
kgwasflow --help
```

***

If installed correctly, you should see the below prompt on the command line when you execute the command `kgwasflow --help`.



```bash
     _     _______          __      _____  __ _
    | |   / ____\ \        / /\    / ____|/ _| |
    | | _| |  __ \ \  /\  / /  \  | (___ | |_| | _____      __
    | |/ / | |_ | \ \/  \/ / /\ \  \___ \|  _| |/ _ \ \ /\ / /
    |   <| |__| |  \  /\  / ____ \ ____) | | | | (_) \ V  V /
    |_|\_\_____|   \/  \/_/    \_\_____/|_| |_|\___/ \_/\_/

    kGWASflow: A Snakemake Workflow for k-mers Based GWAS

Usage: kgwasflow [OPTIONS] COMMAND [ARGS]...

  kGWASflow is a Snakemake workflow for performing k-mers-based GWAS.

  For more options, run: kgwasflow --help kgwasflow init --help kgwasflow run
  --help kgwasflow test --help

Options:
  --version   Show the version and exit.
  -h, --help  Show this message and exit.

Commands:
  init  Initialize a new kGWASflow working directory.
  run   Run kGWASflow workflow.
  test  Test kGWASflow workflow.
```