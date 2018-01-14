## Getting started

New contributors should first learn about [Theano](http://deeplearning.net/software/theano/) and read through some of the [examples](http://pymc-devs.github.io/pymc3/examples.html) in the [PyMC3 docs](http://pymc-devs.github.io/pymc3/). Before tackling a bigger project it is a good idea to start with some beginner friendly issues which can be found [here](https://github.com/pymc-devs/pymc3/labels/beginner_friendly). 

## ODE solvers

Some applications, such as pharmacokinetic models and other compartment models, involve specifying and solving a set of ordinary differential equations. Such models would be greatly facilitated by the addition of an ODE solver to PyMC3.

### Potential mentors:
* Chris Fonnesbeck

## Alternative computational engines

PyMC3 is based on Theano, and uses it for creating and computing the graph that comprises the probabilistic model. Given the discontinuation of support for Theano, we are exploring using alternative libraries for future major versions of PyMC:

* PyTorch
* TensorFlow
* MXNet

This would take a lot of work, but may ultimately make modeling easier and computing more efficient, and therefore is worth exploring.

### Possible mentors:
* Thomas Wiecki
* Chris Fonnesbeck


## Implement Riemannian Manifold HMC

The current state-of-the-art in gradient-based MCMC is the Hamiltonian Monte Carlo method, which uses gradient information about the model to improve sampling. A further generalization of this approach is Riemannian Manifold HMC, which improves the auto-tuning behavior of the NUTS algorithm and provides independent samples on extremely complex models [(Girolami and Calderhead, 2011)](http://onlinelibrary.wiley.com/doi/10.1111/j.1467-9868.2010.00765.x/abstract).

### Possible mentors:
* Chris Fonnesbeck
* Colin Carroll
* Thomas Wiecki


## Implement better trace backend

We currently have custom code for various backends which store the sampler output (numpy ndarray, sqlite, hdf5). We are planning to discontinue some of them and instead implement a better text backend such as Blaze or xarray. [Blaze](https://www.continuum.io/blog/developer/introducing-blaze-expressions) is a library which, together with [odo](https://github.com/blaze/odo), introduces an abstraction layer and allows targeting a large variety of backends. Thus, this project would code one backend targeting blaze and could remove all custom backends which would be handled by Blaze. An alternative is to use xarray to store traces (more [discussion here](https://discourse.pymc.io/t/use-xarray-for-traces/73)), it is basically a multidimensional version of pandas.

### Possible mentors:
* Thomas Wiecki 
* Adrian Seyboldt


## Module for Approximate Bayesian computation (ABC)

Most of the current sampling method in PyMC3 rely on the availability of log-likelihood function and ideally, its gradient. However, log-likelihood function is not always available, or sometimes it is available but expensive to evaluate. In these cases, Approximate Bayesian computation (ABC) could be a very powerful tool. We are planning to extend the current SMC sampler in PyMC3 into a full ABC module similar to [elfi](https://github.com/elfi-dev/elfi) or [pyABC](https://github.com/neuralyzer/pyabc). 

### Possible mentors:
* Junpeng Lao 
* Osvaldo Martin

## Add better support for time-series models

Time-series models are an important model class. We already have [several time-series distributions](https://github.com/pymc-devs/pymc3/blob/master/pymc3/distributions/timeseries.py) like AR1, GARCH1 and Gaussian Randomwalks. This project seeks to add other models like ARIMA and [Prophet](https://github.com/facebookincubator/prophet).