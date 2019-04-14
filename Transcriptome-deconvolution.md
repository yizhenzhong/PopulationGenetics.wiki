Here I explored several deconvolution algorithms to explore the best practice to understand the biological processes underlying the transcriptome variation.

Matrix factorization uses a loss function (mean squared error loss or median absolute error) to evaluate the approximation of <a href="https://www.codecogs.com/eqnedit.php?latex=X\approx&space;U\times&space;V" target="_blank"><img src="https://latex.codecogs.com/gif.latex?X\approx&space;U\times&space;V" title="X\approx U\times V" /></a>. Solving this approximation uses gradient-based method or Bayesian approach.

Here _X_ is of n * p dimension where n is the number of molecular measurements and p is the number of samples. _U_ is n * k and _V_ is k * p.


### PCA (principal component analysis)

In PCA, the columns in U are orthogonal to each other and are ranked by the explained variation.

### ICA (Independent component analysis)

ICA decompose a multivariate signal into independent non-Gaussian signals. 


### NMF 
NMF has a constrain on all elements of the _U_ and _V_ matrices to be greater than or equal to zero. 
There are generally three types of loss, squared Euclidean, Kullback-Leibler (KL) and Itakura-Saito (IS). These are respectively quadratic, linear and invariant with respect to the feature scale.


review of matrix factorization with application of NMF on GTEX https://www.sciencedirect.com/science/article/pii/S0168952518301240

### Topic modeling
topic modeling on GTEx 
https://journals.plos.org/plosgenetics/article?id=10.1371/journal.pgen.1006599

### Tensor decomposition
Tensor decomposition on TwinsUK data
https://www.nature.com/articles/ng.3624#methods

Bayesian tensor decomposition
https://www.biorxiv.org/content/10.1101/097048v2