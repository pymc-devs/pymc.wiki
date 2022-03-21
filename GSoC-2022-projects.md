# Getting started

New contributors should first read the [developer](https://docs.pymc.io/developer_guide.html) guide and learn the basics of [Aesara](https://github.com/aesara-devs/aesara). Also they should read through some of the [examples](https://docs.pymc.io/projects/examples/en/latest/) in the [PyMC docs](https://docs.pymc.io). 

To be considered as a GSoC student, you should make a PR to PyMC. It can be something small, like a doc fix or simple bug fix. Some beginner friendly issues can be found [here](https://github.com/pymc-devs/pymc/labels/beginner%20friendly). 

If you are a student interested in participating, please contact us [via our Discourse site](https://discourse.pymc.io/).


# Projects

Below there is a list of possible topics for your GSoC project, we are also open to other topics, contact us on [Discourse](https://discourse.pymc.io/).
Keep in mind that these are only ideas and that some of them can't be completely solved in a single GSoC project.
When writing your proposal, choose some specific tasks and make sure your proposal is adequate for the GSoC time commitment. 
**We expect all projects to be 350h projects**, if you'd like to be considered for a 175h project you _must_ reach out on [Discourse](https://discourse.pymc.io/).  We will not accept 175h applications from people with whom we haven't discussed their time commitments before submitting the application.

## Create a Model class for easier deployment of PyMC models

After talking to users who are trying to deploy models, one thing that commonly comes up is that it's cumbersome to do so. One reason is that it's hard to fit a PyMC model, save it, and then load it in later for doing predictions, like scikit-learn allows to do.

https://github.com/pymc-devs/pymc/issues/4687

### Info

* Hours: 350
* Expected outcome: Model class that wraps PyMC models with a save and load method
* Skills required: Python
* Possible Mentors: Thomas Wiecki, Michael Osthege
* Difficulty: Easy



## Improve JAX support

There are now 2 JAX samplers available to be used in sampling_jax.py. It would be nice to add these to the standard sample() method. There are also several outstanding issues to run more models in the JAX backend which we need to address.

### Info

* Hours: 350
* Expected outcome: a sample() function with a JAX kwarg.
* Skills required: Python, JAX
* Possible Mentors: Thomas Wiecki, Michael Osthege
* Difficulty: Medium


## Implement projection predictive variable selection

[Projection predictive](https://mc-stan.org/projpred/index.html) inference is a decision theoretic Bayesian approach that decouples model estimation from decision making. Given a reference model previously built including all variables present in the data, projection predictive inference projects its posterior onto a constrained space of a subset of variables. Variable selection is then performed by sequentially adding relevant variables until predictive performance is satisfactory. 

### Required skills

People working on this project will need to be familiar with the [Projection predictive](https://mc-stan.org/projpred/index.html) methodology 

### Expected outcome

The expected outcome is a prototype of a new module. We don't expect the prototype written during GSoC to support all possible models, but we do expect basic functionality. We also expect a writeup/developer guide explaining the design of the prototype to make sure other people can continue the work after GSoC. For GSoC 2022 we are looking for an implementation that should easily work within Bambi, although it could be more general.

### Info

* Expected size: 350h
* Difficulty rating: hard
* Potential Mentors: Osvaldo Martin, Tomás Capretto

## Replace backends with McBackend
By default PyMC aggregates samples in an in-memory backend using NumPy, but there are interesting scenarios where other backends make sense.
For example, a direct storage to disk, or into a remote database.
McBackend sets out to standardize these "MCMC sample storage backends" and has built-in support for conversion to [ArviZ `InferenceData`](https://arviz-devs.github.io/arviz/).

This project is about evolving the interface/schema of McBackend to apply to SMC, prior and posterior predictive sampling, and refactoring the corresponding parts of the PyMC codebase to use it.
Implementing new backends (e.g. `xarray` or Dask) in McBackend and benchmarking their performance is also within the scope of this project.

### Potential mentors:
* Michael Osthege
* Colin Carroll

### Info

* Hours: 175
* Expected outcome: Removal of MultiTrace and replacement with McBackend
* Skills required: Python, NumPy, ArviZ/xarray
* Difficulty: Easy

## Add better support for time-series models

Time-series models are an important model class. We already have [several time-series distributions](https://github.com/pymc-devs/pymc/blob/master/pymc/distributions/timeseries.py) like AR1, GARCH1 and Gaussian Random walks. This project seeks to add other models like ARIMA and full state space model implementation in (similar to statsmodels but with `aesara.scan`)

### Potential mentors:
* Junpeng Lao
* [Meenal Jhajharia](https://mjhajharia.com)
* Ravin Kumar

### Info

* Hours: 350
* Expected outcome: a time series module in PyMC with AR1, GARCH1 etc
* Skills required: Python, statistics
* Difficulty: Medium


## Multi-output Gaussian Processes

Current GP implementations in PyMC are limited to single-output models. Adding support for multi-output GPs, such as coregionalization models and Hadamard multitask GPs, would greatly extend the capabilities of this important PyMC module.

### Potential mentors:
* Bill Engels
* Chris Fonnesbeck

### Info

* Hours: 350
* Expected outcome: A new GP class for multi-output GPs
* Skills required: Python, statistics, GPs
* Difficulty: Medium

## Fast Exact Gaussian Processes 

While flexible and elegant, Gaussian processes are notoriously poor at scaling with larger datasets, necessitating the use of approximations. With the new Aesara backend, there is now an opportunity to implement newer exact algorithms for fitting GPs that leverage GPUs. The [Black Box Matrix-Matrix algorithm](https://proceedings.neurips.cc/paper/2018/file/27e8e17134dd7083b050476733207ea1-Paper.pdf) is one example of this, and is currently only available in GPyTorch. 

### Potential mentors:
* Bill Engels
* Chris Fonnesbeck

### Info
* Hours: 350
* Expected outcome: An implementation of the Black Box Matrix-Matrix algorithm in PyMC
* Skills required: Python, statistics, GPs
* Difficulty: Medium

## Automatic marginalization of discrete variables

Marginalization of finite discrete variables can be done by enumerating the possible discrete states and summing the log-probability terms that are conditionally dependent on the discrete variables. This is often recommended for more efficient MCMC sampling. This project would involve making use of Aesara and Aeppl capabilities to generate log-probability graphs that automatically marginalize discrete variables defined in PyMC. This project could potentially be expanded to also include automatic posterior predictive draws of marginalized discrete variables, once posterior samples are taken.

For more information, see https://github.com/aesara-devs/aeppl/issues/21

### Potential mentors:
* Brandon Willard
* Ricardo Vieira

### Info
* Hours: 350
* Expected outcome: An aeppl implementation that marginalizes discrete variables
* Skills required: Python, statistics
* Difficulty: High

## Support for more types of Mixtures 

Aeppl, the lower-level PPL backend of PyMC, allows one to specify univariate mixtures models defined by indexing of discrete random variables. This project would extend this capacity to multivariate mixture models, as well as mixture models defined via `ifelse` and the more general Aesara `switch` statements based on discrete random variables, which would enable a larger expressiveness in the types of models that can be defined in PyMC.  

* Using Multivariate: https://github.com/aesara-devs/aeppl/issues/106
* Using IfElse https://github.com/aesara-devs/aeppl/issues/76
* Using Switch https://github.com/aesara-devs/aeppl/issues/77

### Info
* Hours: 350
* Expected outcome: An aeppl implementation that supports various mixtures
* Skills required: Python, statistics
* Difficulty: High

### Potential mentors:
* Brandon Willard
* Ricardo Vieira

## Support for transitive Scans

Aeppl, the lower-level PPL backend of PyMC, allows to define sequential probability models (e.g., timeseries, hidden markov models) in terms of random variables inside Aesara `Scan`s.  This project would extend this capacity to sequential models that are defined by variables that are "operated" but not defined inside `Scan`s, such as via indexing over sequences.  This would enable a larger expressiveness in the types of models that can be defined in PyMC. 
 
For more information, see https://github.com/aesara-devs/aeppl/issues/75

### Potential mentors:
* Brandon Willard
* Ricardo Vieira

### Info
* Hours: 350
* Expected outcome: An aeppl implementation that supports transitive Scans
* Skills required: Python, statistics
* Difficulty: High

## RV convolutions (marginalization of some continuous variables) 

Continuous variables can sometimes be marginalized out (in closed form) to generate more succinct and efficient log-probability graphs. A textbook example includes the convolution of two normal variables, which is equivalent to a single normal parametrized by the sum of the means and the sum of the variances of the individual normal variables. This project would involve cataloguing and defining substitution rules in Aeppl for convolution and, more generally, marginalized continuous variable probability models. 

For more information, see https://github.com/aesara-devs/aeppl/issues/21 and https://github.com/aesara-devs/aeppl/issues/25

### Potential mentors:
* Brandon Willard
* Ricardo Vieira

### Info
* Hours: 350
* Expected outcome: An aeppl implementation that does RV convolutions
* Skills required: Python, statistics
* Difficulty: High

## Refactor step sampler API

PyMC MCMC step samplers rely on global NumPy random seeding which can interfere with seeding behavior outside of PyMC internals. This project would aim to replace such use of global seeding by NumPy RandomState/RandomGenerators that must be passed locally to the functions that makes use of them. In addition, this also poses a good opportunity to refactor the general behavior of MCMC step samplers to be less stateful, and easier to interrupt / resume if users decide to do so (this can be useful in distributed / highly parallelized systems).

Related items:
* https://github.com/pymc-devs/pymc/issues/4301
* https://github.com/pymc-devs/pymc/issues/5093
* https://github.com/pymc-devs/pymc/issues/5164
* https://github.com/pymc-devs/pymc/issues/5378
* https://discourse.pymc.io/t/weird-random-number-generation-pattern-after-training-a-pymc3-model/8875

Example PR that removed global seeding from SMC samplers:
* https://github.com/pymc-devs/pymc/pull/5131/files

Discussion on making step methods less stateful:
* https://github.com/pymc-devs/pymc/discussions/5398

### Potential mentors:
* Ricardo Vieira
* Ravin Kumar

### Info
* Hours: 350
* Expected outcome: A more consistent step method API
* Skills required: Python, statistics
* Difficulty: Low

## Increase support for batched multivariate distributions

Current implementation of multivariate distributions in PyMC are restricted to work 2D inputs. This project would aim at increasing the support for multivariate distributions, making it possible to work with batched data (>2D) in a vectorized fashion. 

Related items:
* https://github.com/pymc-devs/pymc/issues/5383
* https://github.com/aesara-devs/aesara/issues/791

### Potential mentors:
* Sayam Kumar
* Ricardo Vieira
* Luciano Paz

### Info
* Hours: 350
* Expected outcome: Support for batch dimensions
* Skills required: Python, statistics
* Difficulty: Medium