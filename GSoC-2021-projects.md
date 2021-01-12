## Getting started

New contributors should first read the [developer](https://docs.pymc.io/developer_guide.html) guide and learn the basics of [Theano-PyMC/Aesara](https://github.com/pymc-devs/Theano-PyMC). Also they should read through some of the [examples](http://pymc-devs.github.io/pymc3/examples.html) in the [PyMC3 docs](http://pymc-devs.github.io/pymc3/). 

To be considered as a GSoC student, you should make a PR to PyMC3. It can be something small, like a doc fix or simple bug fix. Some beginner friendly issues can be found [here](https://github.com/pymc-devs/pymc3/labels/beginner_friendly). 

# Projects

* [Improve JAX sampling](#improve-jax-sampling)
* [Replace backends with xarray](#replace-backends-with-xarray)
* [Add better support for time-series models](#add-better-support-for-time-series-models)
* [Dirichlet processes](#dirichlet-processes)

## Improve JAX sampling

We recently added a JAX transpilation option to Theano. This allows PyMC3 model logp graphs to be executed on JAX instead of C and be run on the CPU, GPU or TPU. We can then also combine this with a [MCMC sampler written in JAX](https://github.com/blackjax-devs/blackjax/) to get rid of the Python call overhead all together and speed up PyMC3 a lot. See [this NB about the stochastic volatility model](https://gist.github.com/twiecki/a77104299535b64b58953de3c84df56f) for some early experiments.

### Potential mentors:
* Thomas Wiecki
* Brandon Willard
* Junpeng Lao
* Colin Carroll 

## Replace backends with xarray

We currently have various different backends. [ArviZ](https://arviz-devs.github.io/arviz/notebooks/XarrayforArviZ.html) uses xarray so we should convert our internal backend to xarray as well.

### Potential mentors:
* Colin Carroll
* Ravin Kumar

## Add better support for time-series models

Time-series models are an important model class. We already have [several time-series distributions](https://github.com/pymc-devs/pymc3/blob/master/pymc3/distributions/timeseries.py) like AR1, GARCH1 and Gaussian Random walks. This project seeks to add other models like ARIMA and [Prophet](https://github.com/facebookincubator/prophet).

### Potential mentors
* Ravin Kumar
* Thomas Wiecki
* Brandon Willard

## Dirichlet processes

Dirichlet processes are an infinite-dimensional generalization of the Dirichlet distributions
that can be used to set priors on unknown distributions. This can be useful, for example to build infinite component mixture models.
It's [currently possible](http://docs.pymc.io/notebooks/dp_mix.html) to implement (truncated) Dirichlet processes in PyMC3, but the process is quite manual and involved.  This project would seek to add a (truncated) stick-breaking process distribution to PyMC3, along with several flavours of Dirichlet processes based on it.

### Potential mentors:
* Chris Fonnesbeck
* Austin Rochford
* Maxim Kochurov

