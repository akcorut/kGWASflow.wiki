## Phenotype Sheet: **`phenos.tsv`**

Add phenotype information to `config/phenos.tsv`. For each phenotype you need to specify the name of the phenotype (column `pheno_name`) and the path of the  correspondig phenotype file (column `pheno_path`). 

### Example phenos.tsv:

Below is an example **phenos.tsv** file. First columns corresponds to phenotype name and the second column corresponds to its file path.

| pheno_name | pheno_path |
|---|---|
| Flowering_Time | path/to/pheno/Flowering_Time.pheno |
| Seed_Oil | path/to/pheno/Seed_Oil.pheno |
| UpperLeaf_Angle | path/to/pheno/UpperLeaf_Angle.pheno |

**Note:** The name in in the pheno_name column must match to name of the .pheno file. For example, if pheno_name name is "Flowering_Time", .phone file must be named as Flowering_Time.pheno. See above table for examples.

### Example Phenotype File (pheno_name.pheno)

The format of the phenotye file has to match the description in [the kmersGWAS manual](https://github.com/voichek/kmersGWAS/blob/master/manual.pdf):

> The phenotype file should be with two columns separated by tabs (\t), with “accession_id” and “phenotype_value” in the header. The first column lists the name of the individuals, as in the kmers_table, and the second, phenotype_value, the phenotypic values in numerical form.

Below is an example of a **phenotype file** (pheno_name.pheno):

| accession_id | phenotype_value |
|---|---|
| 33-16 | 81.704 |
| 38-11 | 83.33 |
| 4226 | 73.066 |
| 4722 | 83.016 |
| A188 | 67.996 |
| A214N | 87.855 |
| A239 | 73.357 |