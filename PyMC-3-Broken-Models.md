This is a repository of examples for PyMC 3 models that have stalled in development due to issues with PyMC.

[Cox survival model](http://nbviewer.ipython.org/gist/fonnesbeck/1be22dba803645fcc949): This is a common model in biostatistics, and the model can be fit using Metropolis sampling, but NUTS seems to have a tough time with it.

[Spatial disease model](https://gist.github.com/fonnesbeck/11bd6887121d27d6711a): This one is not runnable, partly because the data have privacy concerns, but it is an attempt to use deterministic transformations of vector-values variables using `theano.map`, unfortunately with very little success. [Here](https://gist.github.com/fonnesbeck/bea543e5281acad3c150) is the corresponding (similar) PyMC 2 implementation.