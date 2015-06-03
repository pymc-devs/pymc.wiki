This is a repository of examples for PyMC 3 models that have stalled in development due to issues with PyMC.

---

[Cox survival model](http://nbviewer.ipython.org/gist/fonnesbeck/1be22dba803645fcc949): This is a common model in biostatistics, and the model can be fit using Metropolis sampling, but NUTS seems to have a tough time with it.

- Problem: `quadpotential` has a tough time with the scaling:

    PositiveDefiniteError: Scaling is not positive definite. Simple check failed. Diagonal contains negatives. Check indexes [ 3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27
     28 29 30 31 32 33 34 35 36 37 38 39 40 41 42 43 44 45 46 47 48 49 50 51 52
     53 54 55 56 57 58 59 60 61 62 63 64 65 66 67 68 69 70 71 72 73 74 75 76 77
     78 79 80 81]

[Spatial disease model](https://gist.github.com/fonnesbeck/11bd6887121d27d6711a): This one is not runnable, partly because the data have privacy concerns, but it is an attempt to use deterministic transformations of vector-values variables using `theano.map`, unfortunately with very little success. [Here](https://gist.github.com/fonnesbeck/bea543e5281acad3c150) is the corresponding (similar) PyMC 2 implementation.

- Problem: The stochastics do not mix at all. 

[Binomial model](https://github.com/pymc-devs/pymc3/issues/658) [Gist](https://gist.github.com/fonnesbeck/4f0e9d8a5e6b69556233)
 - NUTS struggles with the `market_share` because its basically flat, so it gets up close to the edge and then struggles to get itself close to its desired acceptance probability causing it to take very longggg paths. This is a problem we should fix. Probably we should do stan's thing of auto transforming bounded problems into unbounded problems. Or we could see if we can do Radford Neal's trick of reflecting off boundaries. 

[Mixture model](https://github.com/pymc-devs/pymc3/issues/443): ElemwiseCategorical doesn't seem to work. Metropolis gets stuck.

[Categorical model](https://github.com/pymc-devs/pymc3/issues/316): Doesn't work for NUTS because Dirichlet can be U shaped which gives non PD scaling. Stan's auto stretching of bounded regions should fix this problem. 