# Getting started

New contributors should first read the [developer](https://docs.pymc.io/developer_guide.html) guide and learn the basics of [Aesara](https://github.com/aesara-devs/aesara). Also they should read through some of the [examples](https://docs.pymc.io/projects/examples/en/latest/) in the [PyMC docs](https://docs.pymc.io). 

To be considered as a GSoC student, you should make a PR to PyMC. It can be something small, like a doc fix or simple bug fix. Some beginner friendly issues can be found [here](https://github.com/pymc-devs/pymc/labels/beginner%20friendly). 

If you are a student interested in participating, please contact us [via our Discourse site](https://discourse.pymc.io/).


# Projects

Below there is a list of possible topics for your GSoC project, we are also open to other topics, contact us on [Discourse](https://discourse.pymc.io/).
Keep in mind that these are only ideas and that some of them can't be completely solved in a single GSoC project.
When writing your proposal, choose some specific tasks and make sure your proposal is adequate for the GSoC time commitment. 
**We expect all projects to be 350h projects**, if you'd like to be considered for a 175h project you _must_ reach out on [Discourse](https://discourse.pymc.io/).  We will not accept 175h applications from people with whom we haven't discussed their time commitments before submitting the application.


## Integrate JAX samplers into standard API

There are now 2 JAX samplers available to be used in sampling_jax.py. It would be nice to add these to the standard sample() method. 

## Implement projection predictive variable selection

[Projection predictive](https://mc-stan.org/projpred/index.html) inference is a decision theoretic Bayesian approach that decouples model estimation from decision making. Given a reference model previously built including all variables present in the data, projection predictive inference projects its posterior onto a constrained space of a subset of variables. Variable selection is then performed by sequentially adding relevant variables until predictive performance is satisfactory. 
For GSoC 2022 we are looking for an implementation that should easily work within Bambi, although it could be more general.

### Potential mentors:
* Osvaldo Martin
* Tomás Capretto

## Replace backends with McBackend
By default PyMC aggregates samples in an in-memory backend using NumPy, but there are interesting scenarios where other backends make sense.
For example, a direct storage to disk, or into a remote database.
McBackend sets out to standardize these "MCMC sample storage backends" and has built-in support for conversion to [ArviZ `InferenceData`](https://arviz-devs.github.io/arviz/).

This project is about evolving the interface/schema of McBackend to apply to SMC, prior and posterior predictive sampling, and refactoring the corresponding parts of the PyMC codebase to use it.
Implementing new backends (e.g. `xarray` or Dask) in McBackend and benchmarking their performance is also within the scope of this project.

### Potential mentors:
* Michael Osthege
* Colin Carroll
* Ravin Kumar

## Add better support for time-series models

Time-series models are an important model class. We already have [several time-series distributions](https://github.com/pymc-devs/pymc/blob/master/pymc/distributions/timeseries.py) like AR1, GARCH1 and Gaussian Random walks. This project seeks to add other models like ARIMA and full state space model implementation in (similar to statsmodels but with `aesara.scan`)

### Potential mentors:
* Junpeng Lao
* Meenal Jhajharia

## Multi-output Gaussian Processes

Current GP implementations in PyMC are limited to single-output models. Adding support for multi-output GPs, such as coregionalization models and Hadamard multitask GPs, would greatly extend the capabilities of this important PyMC module.

### Potential mentors:
* Bill Engels
* Chris Fonnesbeck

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