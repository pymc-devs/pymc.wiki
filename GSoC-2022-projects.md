## Getting started

New contributors should first read the [developer](https://docs.pymc.io/developer_guide.html) guide and learn the basics of [Theano-PyMC/Aesara](https://github.com/pymc-devs/Theano-PyMC). Also they should read through some of the [examples](http://pymc-devs.github.io/pymc3/examples.html) in the [PyMC3 docs](http://pymc-devs.github.io/pymc3/). 

To be considered as a GSoC student, you should make a PR to PyMC3. It can be something small, like a doc fix or simple bug fix. Some beginner friendly issues can be found [here](https://github.com/pymc-devs/pymc3/labels/beginner%20friendly). 

If you are a student interested in participating, please contact us [via our Discourse site](https://discourse.pymc.io/).

# Projects

* [Improve JAX sampling](#improve-jax-sampling)
* [Implement projection predictive variable selection](#Implement-projection-predictive-variable-selection)
* [Extend available models and improve formula syntax in Bambi](#Extend-available-models-and-improve-formula-syntax-in-Bambi)
* [Replace backends with xarray](#replace-backends-with-xarray)
* [Add better support for time-series models](#add-better-support-for-time-series-models)
* [Dirichlet processes](#dirichlet-processes)
* [New version refactoring](#new-version-refactoring)
* [A toolbox to manage dimension metadata for GP models](#a-toolbox-to-manage-dimension-metadata-for-GP-models)

## Improve JAX sampling

We recently added a JAX transpilation option to Theano. This allows PyMC3 model logp graphs to be executed on JAX instead of C and be run on the CPU, GPU or TPU. We can then also combine this with a [MCMC sampler written in JAX](https://github.com/blackjax-devs/blackjax/) to get rid of the Python call overhead all together and speed up PyMC3 a lot. See [this NB about the stochastic volatility model](https://gist.github.com/twiecki/a77104299535b64b58953de3c84df56f) for some early experiments.

### Potential mentors:
* Thomas Wiecki
* Brandon Willard
* Junpeng Lao
* Colin Carroll 

## Implement projection predictive variable selection

[Projection predictive](https://mc-stan.org/projpred/index.html) inference is a decision theoretic Bayesian approach that decouples model estimation from decision making. Given a reference model previously built including all variables present in the data, projection predictive inference projects its posterior onto a constrained space of a subset of variables. Variable selection is then performed by sequentially adding relevant variables until predictive performance is satisfactory. 
For GSoC 2022 we are looking for an implementation that should easily work within Bambi, although it could be more general.

### Potential mentors:
* Osvaldo Martin


## Extend available models and improve formula syntax in Bambi

Bambi is a high-level Bayesian model-building interface built on top of PyMC3. It is designed to make it extremely easy to fit Bayesian mixed-effects models common in biology, social sciences and other disciplines. Nevertheless, it still lacks support for a variety of non linear models like splines, BARTs or Gaussian Processes. In addition, the formula syntax lacks flexibility to specify group specific effects
(a.k.a. random effects). This project aims to improve the current formula syntax as well as expanding the models one can fit with Bambi.

### Potential mentors
* Thomas Wiecki
* Ravin Kumar

## Replace backends with xarray

We currently have various different backends. [ArviZ](https://arviz-devs.github.io/arviz/notebooks/XarrayforArviZ.html) uses xarray so we should convert our internal backend to xarray as well.

### Potential mentors:
* Colin Carroll
* Ravin Kumar

## Add better support for time-series models

Time-series models are an important model class. We already have [several time-series distributions](https://github.com/pymc-devs/pymc3/blob/master/pymc3/distributions/timeseries.py) like AR1, GARCH1 and Gaussian Random walks. This project seeks to add other models like ARIMA and full state space model implementation in (similar to statsmodels but with aesara.scan)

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

## New Version Refactoring

We're currently working on the [next version of PyMC3](https://github.com/pymc-devs/pymc3/issues/4463) and there's a lot of refactoring to do.  Among the most important refactorings is the creation of new `RandomVariable` `Op`s to replace our existing `Distribution` classes.  This project is a great way to learn the internals of both PyMC3 and Aesara, all while affecting dramatic performance and capability improvements to PyMC3 at large.

### Potential mentors:
* Brandon Willard
* Thomas Wiecki

## A toolbox to manage dimension metadata for GP models
GPs can be used for many things, one of them being Bayesian optimization and design of experiments.
A problem that comes up with such multidimensional applications is to keep track of the names, order, transformations, length-scale prior and metadata of these dimensions.
For example, one might want to model a concentration of a chemical in the log transform while modeling the reaction temperature untransformed.
The iterative nature of Bayesian optimization studies further complicates the practical application by adding or removing dimensions from the problem in the middle of the project.
In this GSoC project the goal is to analyze common challenges and come up with a self-sufficient Python package to support such workflows by tracking the aforementioned dimension metadata for problem defintion, model construction and transformation of posterior samples.

### Potential mentors:
* Michael Osthege
* Eric Ma