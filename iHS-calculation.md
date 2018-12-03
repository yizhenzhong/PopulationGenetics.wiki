To calculate iHS:

1. Download [1000 genome phase 3 vcf](ftp://ftp.1000genomes.ebi.ac.uk/vol1/ftp/release/20130502/) files
2. Select the target population (e.g. CEU)
2. Keep only biallelic sites
3. Remove duplicated positions
4. Run [selscan](https://github.com/szpiech/selscan) with vcf format input

```
./pipeline.sh
```