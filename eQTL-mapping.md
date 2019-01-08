## eQTL mapping

The eQTL mapping is to test the associations between genotype and gene expression (~20k). 

Prevailing approaches include Matrix eQTL, FastQTL (QTLtools).

| Features  |Matrix eQTL   | FastQTL  | 
|---|---|---|
| Speed (for GTEx tissues) | ~ 20 hrs  | ~ 5 hrs  | 
| Parallelization| No   | Yes  |
| Multi-testing correction  | gloabl FDR  | Permutation based with beta approximation   | 
| Output | p, t-stat, slope | p, slope |
| Platform | R | Linux (C++) |




