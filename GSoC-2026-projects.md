# Getting started

New contributors should first read the [contributing guide](https://www.pymc.io/projects/docs/en/latest/contributing/index.html) and learn the basics of [PyTensor](https://github.com/pymc-devs/pytensor). Also they should read through some of the [examples](https://docs.pymc.io/projects/examples/en/latest/) in the [PyMC docs](https://docs.pymc.io). 

To be considered as a GSoC student, you should make a PR to PyMC / PyTensor. It can be something small, like a doc fix or simple bug fix. Some beginner friendly issues can be found [here](https://github.com/pymc-devs/pymc/labels/beginner%20friendly). 

If you are a student interested in participating, please contact us [via our Discourse site](https://discourse.pymc.io/).


# Projects

Below there is a list of possible topics for your GSoC project, we are also open to other topics, contact us on [Discourse](https://discourse.pymc.io/).
Keep in mind that these are only ideas and that some of them can't be completely solved in a single GSoC project.
When writing your proposal, choose some specific tasks and make sure your proposal is adequate for the GSoC time commitment. 
**We expect all projects to be 350h projects**, if you'd like to be considered for a 175h project you _must_ reach out on [Discourse](https://discourse.pymc.io/).  We will not accept 175h applications from people with whom we haven't discussed their time commitments before submitting the application.

1. [Spatial modeling](#Spatial-modeling)
1. [Implement New Statespace Models](#Implement-New-Statespace-Models)
1. [Integrated Nested Laplace Approximations (INLA)](#integrated-nested-laplace-approximations-inla)
1. [Linear algebra rewrites](#Linear-algebra-rewrites)
1. [Extend automatic marginalization functionality](#integrated-nested-laplace-approximations-inla)

***

## Spatial modeling

This project will build on previous GSoC projects to continue improving PyMCs support for modeling spatial processes.  There are many possible algorithms one may choose to work on, such as Gaussian process based methods for point processes like [Nearest Neighbor GPs](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC5927603/) or the Vecchia approximation, and models that are types of Gaussian Markov Random Fields, like CAR, ICAR and BYM models.  Implementations of these can be found in the R package [CARBayes](https://cran.r-project.org/web/packages/CARBayes/vignettes/CARBayes.pdf) and [INLA](https://www.r-inla.org/).  

### Potential mentors:
* Bill Engels
* Chris Fonnesbeck

### Info
* Hours: 350
* Expected outcome: An implementation of one or more of the methods listed above, along with one or more notebook examples that can be added to the PyMC docs demonstrating these techniques.  
* Skills required: Python, statistics, GPs
* Difficulty: Medium


## Statespace Models
 
Linear state space models offer a general framework for implementing a huge number of time series models in PyMC. PyMC-Experimental currently has a [statespace module](https://www.pymc.io/projects/experimental/en/latest/statespace/models.html) that implements SARIMAX, VARMAX, and structural models. The module helps users with estimation, forecasting, and causal analysis using these models.

Currently the module does not match all statespace models offered in the [statsmodels.tsa.statespace](https://www.statsmodels.org/dev/statespace.html#models-and-estimation) module. In particular, [dynamic factor models](https://www.statsmodels.org/dev/statespace.html#dynamic-factor-models). This project could implement one or both of these models in the existing statespace framework.

In addition, the project would produce an example notebook showing how to do analysis with the new model, similar to the [SARIMAX notebook](https://github.com/pymc-devs/pymc-experimental/blob/main/notebooks/SARMA%20Example.ipynb) found here.

This project will require interacting with [PyTensor](https://pytensor.readthedocs.io/en/latest/), which is the backend used by PyMC. See https://www.pymc.io/projects/docs/en/v5.0.2/learn/core_notebooks/pymc_pytensor.html for more details. An understanding of time series analysis is also helpful, but not a requirement (you can learn as you go).
 
 ### Potential Mentors
 - Jesse Grabowski
 
 ### Info
 - Hours: 350
 - Expected outcome: New statespace model(s) in the `pymc_experimental.statespace` module
 - Skills required: Python; time series econometrics
 - Difficulty: Medium

## Integrated Nested Laplace Approximations (INLA)

Many problems that are not amendable to sampling but have decent approximations using laplace approximations. This project would implement an initial form of [INLA](https://arxiv.org/abs/1604.00860) similar to the method in [R-INLA](https://www.r-inla.org/). This project will likely require improving the sparse matrix support in pytensor as well.

### Info
* Hours: 350
* Expected outcome: An initial implementation of INLA which works decently for Linear Gaussian models. A notebook demonstrating it in action.
* Skills required: Python, Statistics
* Difficulty: Medium

### Potential mentors:
* Theo Rashid
* Rob Zinkov

## Streaming inference

This project works to extend the existing [Minibatch](https://www.pymc.io/projects/examples/en/latest/variational_inference/variational_api_quickstart.html#minibatches) functionality to support the streaming case. This would allow PyMC's Variational inference methods to be used on data larger than could fit in memory. This project would also work to introduce Minibatch support to all other inference methods in the library that would benefit from it, such as the recently introduced [Pathfinder](https://www.pymc.io/projects/examples/en/latest/variational_inference/pathfinder.html) functionality.

We strongly suspect this project should integrate with [Dask] APIs, so prior knowledge on that would make help in this project.

### Info
* Hours: 350
* Expected outcome: An improved Minibatch implementation for all inference methods that support it. A notebook demonstrating inference using a streaming data source.
* Skills required: Python, Dask, Optimization
* Difficulty: Medium

### Potential mentors:
* Chris Fonnesbeck
* Rob Zinkov

## Guide programs for Variational Inference

PyMC has support for Variational inference using blackbox methods which use a hardcoded guide program autogenerated for every model. It would be nice to give users the ability to write their own guide programs as is done in libraries like [Pyro](https://pyro.ai/). This project would work to introduce a guide program module as well as generalising the existing inference algorithms to support them.

### Info
* Hours: 350
* Expected outcome: A working implementation of guide programs for blackbox optimization using the ELBO as the loss. This should also include an example notebook showcasing the feature.
* Skills required: Python, Variational Inference, Optimization
* Difficulty: Hard

### Potential mentors:
* Rob Zinkov

## Linear algebra rewrites

The [COLA](https://github.com/wilson-labs/cola) library implements several optimizations for speeding up linear algebra operations. This project would work to introduce these optimizations to pytensor as a collection of graph rewrites. This [issue](https://github.com/pymc-devs/pytensor/issues/573) tracks the current state of this effort, but there is potential for massive speedups.

### Info
* Hours: 350
* Expected outcome: The creation of a sizeable portion of these rewrites along with a notebook demonstrating the potential speedups they offer on typical pymc programs.
* Skills required: Python, Linear Algebra
* Difficulty: Medium

### Potential mentors:
* Jesse Grabowski
* Rob Zinkov

## Extend automatic marginalization functionality

PyMC-Extras includes a specialized PyMC functionality that can marginalize (and recover) finite discrete univariate variables for more efficient MCMC sampling. Recently we also added support for marginalization of [DiscreteMarkovChain](https://github.com/pymc-devs/pymc-extras/pull/257), yielding automatically derived HiddenMarkovModels. 

A non-trivial example using this functionality in a multiple changepoint model can be found in [this gist](https://gist.github.com/ricardoV94/f986686ce86511b293c5dd6be374e51d)

This project would aim to extend this functionality in several ways:
1. Support marginalization of [truncated](https://www.pymc.io/projects/docs/en/stable/api/distributions/truncated.html) versions of other discrete distributions like Truncated Binomial or Truncated Poisson.
2. Support marginalization of variables with closed form solution such as `Beta + Binomial = BetaBinomial`
3. Contribute new pymc-examples showcasing the new/existing functionality.

These points are suggestions and not an exhaustive list. Not all points must be tackled in the proposed project.

This project will require interacting with [PyTensor](https://pytensor.readthedocs.io/en/latest/), which is the backend used by PyMC. See https://www.pymc.io/projects/docs/en/v5.0.2/learn/core_notebooks/pymc_pytensor.html for more details. An understanding of probability theory is helpful but not a requirement (you can learn as you go)

### Info
* Hours: 350
* Expected outcome: Support for marginalisation of Truncated distributions as well as finding closed form solutions for some conjugacy pairs.
* Skills required: Python, Probability
* Difficulty: Hard

### Potential mentors:
* Rob Zinkov