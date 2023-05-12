<p align="center">
<img src="https://github.com/akcorut/kGWASflow/assets/42179487/5806f4ef-acf0-433a-99dd-aeac3a911280)">
</p>

[kGWASflow](https://github.com/akcorut/kGWASflow) is a [Snakemake](https://snakemake.github.io/) workflow developed for performing k-mers-based genome-wide association study (GWAS) based on the method developed by [Voichek et al. (2020)](https://www.nature.com/articles/s41588-020-0612-7). It performs several pre-GWAS analyses, including read trimming, quality control, and k-mer counting. It implements the [kmersGWAS method](https://www.nature.com/articles/s41588-020-0612-7) for performing k-mers-based GWAS. The workflow also provides multiple post-GWAS analysis options, such as mapping k-mers to a reference genome, finding and mapping the source reads for k-mers, assembling source reads of k-mers, and mapping them to a reference genome. kGWASflow is highly customizable and offers users multiple options to choose from depending on the user needs. 

kGWASflow increases the accessibility of k-mers based GWAS for users while also allowing for additional expansion and improvement in the future.

**kGWASflow** workflow steps:

- Preprocessing
- k-mers-based GWAS
- Post-GWAS Analyses

<h3 align="center">kGWASflow Workflow Overview</h3>

![My project-1-3](https://user-images.githubusercontent.com/42179487/198741149-406abb40-5d1c-4ed0-9a2f-1c6fd9ebed3c.png)


***

### Citation

‼️**kGWASflow manuscript** is **in preparation**.‼️ In the meantime,

If you use kGWASflow in your research, please cite using the DOI: [10.5281/zenodo.7834410](https://doi.org/10.5281/zenodo.7834410) and the original method paper by [Voichek et al. (2020)](https://www.nature.com/articles/s41588-020-0612-7):

* Kivanc Corut. akcorut/kGWASflow: v1.2.3. (2023). https://doi.org/10.5281/zenodo.7916305  

* Voichek, Y., Weigel, D. Identifying genetic variants underlying phenotypic variation in plants without complete genomes. Nat Genet 52, 534–540 (2020). https://doi.org/10.1038/s41588-020-0612-7


***


### Developer information

kGWASflow was developed by [Adnan Kivanc Corut ](https://www.github.com/akcorut).

