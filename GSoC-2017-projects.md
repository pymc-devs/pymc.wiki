## Getting started

New contributors should first learn about [Theano](http://deeplearning.net/software/theano/) and read through some of the [examples](http://pymc-devs.github.io/pymc3/examples.html) in the [PyMC3 docs](http://pymc-devs.github.io/pymc3/). Before tackling a bigger project it is a good idea to start with some beginner friendly issues which can be found [here](https://github.com/pymc-devs/pymc3/labels/beginner_friendly). 

## ODE solvers

Some applications, such as pharmacokinetic models and other compartment models, involve specifying and solving a set of ordinary differential equations. Such models would be greatly facilitated by the addition of an ODE solver to PyMC3.

### Potential mentors:
* Chris Fonnesbeck

## Extend Variational Inference support

Variational Inference algorithms have seen rapid advances and allow fitting of large-scale models to previously unattainable data set sizes. This is especially relevant for the field of [Bayesian Deep Learning](http://twiecki.github.io/blog/2016/06/01/bayesian-deep-learning/) which allows exploration of new architectures, like hierarchical deep nets, as well as providing uncertainty estimates of predictions and learned representations.

### Potential mentors:
* Taku Yoshioka
* Thomas Wiecki

## Convert sampling methods to pure Theano

Theano is the computational backend for PyMC3. It allows us to specify models as a graph, via a series of expressions, and then compute across it. Currently, our sampling methods partially use calls to Python functions and data structures, and partially use Theano's machinery. We anticipate a significant performance improvement to PyMC3 if these methods can be ported completely to Theano.

### Possible mentors:
* Colin Carroll

## Implement non-parametric Bayesian methods

Bayesian non-parametric methods are a powerful set of tools that allow for probabilistic inference without conditioning on a particular functional form. We have recently incorporated Gaussian processes into the master branch, but there are several opportunities to improving and expanding this capacity:

* implement Dirichlet processes
* implement Polya tree mixtures
* improve and automate Gaussian processes module

Such methods would greatly improve the ability for PyMC3 to be used as a black-box probabilistic machine learning tool.

### Possible mentors:
* Austin Rochford
* Thomas Wiecki

## Implement Riemannian Manifold HMC

The current state-of-the-art in gradient-based MCMC is the Hamiltonian Monte Carlo method, which uses gradient information about the model to improve sampling. A further generalization of this approach is Riemannian Manifold HMC, which improves the auto-tuning behavior of the NUTS algorithm and provides independent samples on extremely complex models [(Girolami and Calderhead, 2011)](http://onlinelibrary.wiley.com/doi/10.1111/j.1467-9868.2010.00765.x/abstract).

### Possible mentors:
* Chris Fonnesbeck
* John Salvatier
* Colin Carroll
* Thomas Wiecki

## Alternative computational engines

PyMC3 is based on Theano, and uses it for creating and computing the graph that comprises the probabilistic model. There has been interest in looking at the feasibility of using alternative libraries to fit PyMC models:

* PyTorch
* TensorFlow

This would take a lot of work, but may ultimately make modeling easier and computing more efficient, and therefore is worth exploring.

### Possible mentors:
* Thomas Wiecki
* Chris Fonnesbeck

## Integrate the emcee Sampler (Ensemble Sampling)

Some modelling problems involve too many datapoints or multimodal posterior distributions that mean our usual sampling approach using NUTS or even ADVI is not feasible. The [emcee sampler](http://dan.iel.fm/emcee/current/) offers a method to very quickly estimate a log-probability function using affine invariant, semi-independent Metropolis samplers based on [Goodman & Weare's ensemble method](http://msp.org/camcos/2010/5-1/camcos-v5-n1-p04-p.pdf).

Since emcee is pure Python, it's possible to [hack emcee onto PyMC2](http://twiecki.github.io/blog/2013/09/23/emcee-pymc/) (and also PyMC3), but it's a bit of a hack. This project would look into formally integrating emcee into PyMC3, to make it an available sampling option. Note the Stan project also [mentioned doing this in 2013](http://andrewgelman.com/2013/09/12/samplers-big-science-emcee-bat/)

### Possible mentors:
* Thomas Wiecki
* Chris Fonnesbeck

## Move backends to Blaze

We currently have custom code for various backends which store the sampler output (numpy ndarray, sqlite, hdf5). [Blaze](https://www.continuum.io/blog/developer/introducing-blaze-expressions) is a library which, together with [odo](https://github.com/blaze/odo), introduces an abstraction layer and allows targeting a large variety of backends. Thus, this project would code one backend targeting blaze and could remove all custom backends which would be handled by Blaze.

### Possible mentors:
* Thomas Wiecki 

## Add better support for time-series models

Time-series models are an important model class. We already have [several time-series distributions](https://github.com/pymc-devs/pymc3/blob/master/pymc3/distributions/timeseries.py) like AR1, GARCH1 and Gaussian Randomwalks. This project seeks to add other models like ARIMA and [Prophet](https://github.com/facebookincubator/prophet).