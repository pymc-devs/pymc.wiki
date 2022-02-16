## Getting started

New contributors should first read the [developer](https://docs.pymc.io/developer_guide.html) guide and learn the basics of [Aesara](https://github.com/aesara-devs/aesara). Also they should read through some of the [examples](https://docs.pymc.io/projects/examples/en/latest/) in the [PyMC docs](https://docs.pymc.io). 

To be considered as a GSoC student, you should make a PR to PyMC. It can be something small, like a doc fix or simple bug fix. Some beginner friendly issues can be found [here](https://github.com/pymc-devs/pymc/labels/beginner%20friendly). 

If you are a student interested in participating, please contact us [via our Discourse site](https://discourse.pymc.io/).

# Projects

* [Improve JAX sampling](#improve-jax-sampling)
* [Implement projection predictive variable selection](#Implement-projection-predictive-variable-selection)
* [Replace backends with xarray](#replace-backends-with-xarray)
* [Add better support for time-series models](#add-better-support-for-time-series-models)
* [A toolbox to manage dimension metadata for GP models](#a-toolbox-to-manage-dimension-metadata-for-GP-models)

## Integrate JAX samplers into standard API

There are now 2 JAX samplers available to be used in sampling_jax.py. It would be nice to add these to the standard sample() method. 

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


## A toolbox to manage dimension metadata for GP models
GPs can be used for many things, one of them being Bayesian optimization and design of experiments.
A problem that comes up with such multidimensional applications is to keep track of the names, order, transformations, length-scale prior and metadata of these dimensions.
For example, one might want to model a concentration of a chemical in the log transform while modeling the reaction temperature untransformed.
The iterative nature of Bayesian optimization studies further complicates the practical application by adding or removing dimensions from the problem in the middle of the project.
In this GSoC project the goal is to analyze common challenges and come up with a self-sufficient Python package to support such workflows by tracking the aforementioned dimension metadata for problem definition, model construction and transformation of posterior samples.

### Potential mentors:
* Michael Osthege
* Eric Ma

## Marginalization of discrete variables
For more information, see https://github.com/aesara-devs/aeppl/issues/21

## RV convolutions (marginalization of some continuous variables) 
For more information, see https://github.com/aesara-devs/aeppl/issues/25

## Support for more types of Mixtures 
* Using Multivariate: https://github.com/aesara-devs/aeppl/issues/106
* Using IfElse https://github.com/aesara-devs/aeppl/issues/76
* Using Switch https://github.com/aesara-devs/aeppl/issues/77

## Support for transitive Scans
For more information, see https://github.com/aesara-devs/aeppl/issues/75