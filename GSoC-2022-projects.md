## Getting started

New contributors should first read the [developer](https://docs.pymc.io/developer_guide.html) guide and learn the basics of [Theano-PyMC/Aesara](https://github.com/pymc-devs/Theano-PyMC). Also they should read through some of the [examples](https://docs.pymc.io/en/v3/nb_examples/index.html) in the [PyMC3 docs](https://docs.pymc.io). 

To be considered as a GSoC student, you should make a PR to PyMC. It can be something small, like a doc fix or simple bug fix. Some beginner friendly issues can be found [here](https://github.com/pymc-devs/pymc/labels/beginner%20friendly). 

If you are a student interested in participating, please contact us [via our Discourse site](https://discourse.pymc.io/).

# Projects

* [Improve JAX sampling](#improve-jax-sampling)
* [Implement projection predictive variable selection](#Implement-projection-predictive-variable-selection)
* [Replace backends with xarray](#replace-backends-with-xarray)
* [Add better support for time-series models](#add-better-support-for-time-series-models)
* [New version refactoring](#new-version-refactoring)
* [A toolbox to manage dimension metadata for GP models](#a-toolbox-to-manage-dimension-metadata-for-GP-models)

## Improve JAX sampling

We recently added a JAX transpilation option to Theano. This allows PyMC model logp graphs to be executed on JAX instead of C and be run on the CPU, GPU or TPU. We can then also combine this with a [MCMC sampler written in JAX](https://github.com/blackjax-devs/blackjax/) to get rid of the Python call overhead all together and speed up PyMC a lot. See [this NB about the stochastic volatility model](https://gist.github.com/twiecki/a77104299535b64b58953de3c84df56f) for some early experiments.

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


## Replace backends with xarray

We currently have various different backends. [ArviZ](https://arviz-devs.github.io/arviz/notebooks/XarrayforArviZ.html) uses xarray so we should convert our internal backend to xarray as well.

### Potential mentors:
* Colin Carroll
* Ravin Kumar

## Add better support for time-series models

Time-series models are an important model class. We already have [several time-series distributions](https://github.com/pymc-devs/pymc/blob/master/pymc/distributions/timeseries.py) like AR1, GARCH1 and Gaussian Random walks. This project seeks to add other models like ARIMA and full state space model implementation in (similar to statsmodels but with aesara.scan)

### Potential mentors
* Ravin Kumar
* Thomas Wiecki
* Brandon Willard


## New Version Refactoring

We're currently working on the [next version of PyMC](https://github.com/pymc-devs/pymc/issues/4463) and there's a lot of refactoring to do.  Among the most important refactorings is the creation of new `RandomVariable` `Op`s to replace our existing `Distribution` classes.  This project is a great way to learn the internals of both PyMC and Aesara, all while affecting dramatic performance and capability improvements to PyMC at large.

### Potential mentors:
* Brandon Willard
* Thomas Wiecki

## A toolbox to manage dimension metadata for GP models
GPs can be used for many things, one of them being Bayesian optimization and design of experiments.
A problem that comes up with such multidimensional applications is to keep track of the names, order, transformations, length-scale prior and metadata of these dimensions.
For example, one might want to model a concentration of a chemical in the log transform while modeling the reaction temperature untransformed.
The iterative nature of Bayesian optimization studies further complicates the practical application by adding or removing dimensions from the problem in the middle of the project.
In this GSoC project the goal is to analyze common challenges and come up with a self-sufficient Python package to support such workflows by tracking the aforementioned dimension metadata for problem definition, model construction and transformation of posterior samples.

### Potential mentors:
* Michael Osthege
* Eric Ma