After initializing (`kgwasflow init`) [step](#configuration) and modifying the configuration files, kGWASflow can be run as below:

```shell
# Activating the conda environment
conda activate kgwasflow

# Change into your preferred working directory
cd path/to/your/work_dir 

# Run kgwasflow
kgwasflow run -t 16
```

Below are some of the run examples of kGWASflow:

```shell
Run examples:

1. Run kGWASflow with the default config file, default arguments and 16 threads:

  kgwasflow run -t 16 --snake-default

2. Run kGWASflow with a custom config file and default settings:

  kgwasflow run -t 16 -c path/to/custom_config.yaml

3. Run kGWASflow with user defined output directory:

  kgwasflow run -t 16 --output path/to/output_dir

4. Run kGWASflow in dryrun mode to see what tasks would be executed:

  kgwasflow run -t 16 -n

5. Run kGWASflow using mamba as the conda frontend:

  kgwasflow run -t 16 --conda-frontend mamba

6. Run kGWASflow and generate an HTML report:

  kgwasflow run -t 16 --generate-report
```

Information about how to use kGWASflow with Snakemake commands can be found in the [Snakemake Workflow Catalog](https://snakemake.github.io/snakemake-workflow-catalog/?usage=akcorut%2FkGWASflow).