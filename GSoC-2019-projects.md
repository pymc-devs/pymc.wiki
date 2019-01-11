## Getting started

New contributors should first learn about [Theano](http://deeplearning.net/software/theano/) and read through some of the [examples](http://pymc-devs.github.io/pymc3/examples.html) in the [PyMC3 docs](http://pymc-devs.github.io/pymc3/). Before tackling a bigger project it is a good idea to start with some beginner friendly issues which can be found [here](https://github.com/pymc-devs/pymc3/labels/beginner_friendly). 

## Bayesian Additive Regression Trees

Bayesian Additive Regression Trees (BART) is a Bayesian nonparametric approach to estimating functions using regression trees. A BART model consist on a sum of regression trees with (homoskedastic) normal additive noise. Regression trees are defined by recursively partitioning the input space, and defining a local model in each resulting region of input space in order to approximate some unknown function. BARTs are useful and flexible model to capture interactions and non-linearities and have been proved useful tools for variable selection.

### Potential mentors:
* Osvaldo Martin
* Austin Rochford

## ODE solvers

Some applications, such as pharmacokinetic models and other compartment models, involve specifying and solving a set of ordinary differential equations. Such models would be greatly facilitated by the addition of an ODE solver to PyMC3.

### Potential mentors:
* Chris Fonnesbeck
* Osvaldo Martin
* Michael Osthege

## Alternative computational engines

PyMC3 is based on Theano, and uses it for creating and computing the graph that comprises the probabilistic model. Given the discontinuation of support for Theano, we are exploring using alternative libraries for future major versions of PyMC:

* PyTorch
* TensorFlow
* MXNet

This would take a lot of work, but may ultimately make modeling easier and computing more efficient, and therefore is worth exploring.

### Potential mentors:
* Thomas Wiecki
* Chris Fonnesbeck

## Implement better trace backend

We currently have custom code for various backends which store the sampler output (numpy ndarray, sqlite, hdf5). We are planning to discontinue some of them and instead implement a better text backend such as Blaze or xarray. [Blaze](https://www.continuum.io/blog/developer/introducing-blaze-expressions) is a library which, together with [odo](https://github.com/blaze/odo), introduces an abstraction layer and allows targeting a large variety of backends. Thus, this project would code one backend targeting blaze and could remove all custom backends which would be handled by Blaze. An alternative is to use xarray to store traces (more [discussion here](https://discourse.pymc.io/t/use-xarray-for-traces/73)), it is basically a multidimensional version of pandas.

### Potential mentors:
* Thomas Wiecki 
* Adrian Seyboldt


## Module for Approximate Bayesian computation (ABC)

Most of the current sampling method in PyMC3 rely on the availability of log-likelihood function and ideally, its gradient. However, log-likelihood function is not always available, or sometimes it is available but expensive to evaluate. In these cases, Approximate Bayesian computation (ABC) could be a very powerful tool. We are planning to extend the current SMC sampler in PyMC3 into a full ABC module similar to [elfi](https://github.com/elfi-dev/elfi) or [pyABC](https://github.com/neuralyzer/pyabc). 

### Potential mentors:
* Junpeng Lao 
* Osvaldo Martin

## Add better support for time-series models

Time-series models are an important model class. We already have [several time-series distributions](https://github.com/pymc-devs/pymc3/blob/master/pymc3/distributions/timeseries.py) like AR1, GARCH1 and Gaussian Random walks. This project seeks to add other models like ARIMA and [Prophet](https://github.com/facebookincubator/prophet).

## Bayesian Nonparametrics

It's [currently possible](http://docs.pymc.io/notebooks/dp_mix.html) to implement (truncated) Dirichlet processes in PyMC3, but the process is quite manual and involved.  This project would seek to add a (truncated) stick-breaking process distribution to PyMC3, along with several flavours of Dirichlet processes based on it.

### Potential mentors:
* Austin Rochford

## webmc3

[webmc3](https://github.com/AustinRochford/webmc3) is web interface for exploring PyMC3 traces, inspired by [ShinyStan](https://github.com/stan-dev/shinystan) and built with [Dash](https://github.com/plotly/dash).  This project would add many more visualizations, sampling diagnostics, and possible model comparisons to webmc3.  In addition, the project could involve improving webmc3's layout and design.

### Potential mentors:
* Austin Rochford

