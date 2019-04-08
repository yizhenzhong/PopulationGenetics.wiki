Three arguments in [convert vcf file to dosage file](https://github.com/yizhenzhong/PopulationGenetics/blob/master/processVCF.py)

**vcf file** 
- test.vcf

**offset** (how many columns before the genotype)

- In this example, "#CHROM  POS     ID      REF     ALT     QUAL    FILTER  INFO    FORMAT  MP-0 ", the offset is 9


**convert**
- If use "genotype", convert vcf to genotype using the GT; if use "dosage", convert vcf to dosage using GP

```python
python processVCF.py vcf_file 9 dosage
```