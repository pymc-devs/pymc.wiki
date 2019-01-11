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

