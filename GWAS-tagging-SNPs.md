To find SNPs tagged by GWAS variants (r2>0.8) in a population

Steps:
1. Convert 1000 Genomes vcf files to plink file format for a population
* http://www.internationalgenome.org/faq/can-i-convert-vcf-files-plinkped-format/).
* plink --vcf <input vcf> --make-bed --out <output plink> --keep <samples of a population>

2. Extract GWAS variants
* optional: Genome-wide significant (p<5e-8)
* optional: Is [dbSNP](ftp://ftp.ncbi.nih.gov/snp/organisms/human_9606_b150_GRCh37p13/)

3. Prune GWAS variants 

4. Get all SNPs tagged by GWAS variants (r2>0.8)

```
./extract_gwas.sh
```