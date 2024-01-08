# Getting started

New contributors should first read the [contributing guide](https://www.pymc.io/projects/docs/en/latest/contributing/index.html) and learn the basics of [PyTensor](https://github.com/pymc-devs/pytensor). Also they should read through some of the [examples](https://docs.pymc.io/projects/examples/en/latest/) in the [PyMC docs](https://docs.pymc.io). 

To be considered as a GSoC student, you should make a PR to PyMC. It can be something small, like a doc fix or simple bug fix. Some beginner friendly issues can be found [here](https://github.com/pymc-devs/pymc/labels/beginner%20friendly). 

If you are a student interested in participating, please contact us [via our Discourse site](https://discourse.pymc.io/).


# Projects

Below there is a list of possible topics for your GSoC project, we are also open to other topics, contact us on [Discourse](https://discourse.pymc.io/).
Keep in mind that these are only ideas and that some of them can't be completely solved in a single GSoC project.
When writing your proposal, choose some specific tasks and make sure your proposal is adequate for the GSoC time commitment. 
**We expect all projects to be 350h projects**, if you'd like to be considered for a 175h project you _must_ reach out on [Discourse](https://discourse.pymc.io/).  We will not accept 175h applications from people with whom we haven't discussed their time commitments before submitting the application.


## Replace backends with McBackend
By default PyMC aggregates samples in an in-memory backend using NumPy, but there are interesting scenarios where other backends make sense.
For example, a direct storage to disk, or into a remote database.
McBackend sets out to standardize these "MCMC sample storage backends" and has built-in support for conversion to [ArviZ `InferenceData`](https://arviz-devs.github.io/arviz/).

This project is about evolving the interface/schema of McBackend to apply to SMC, prior and posterior predictive sampling, and exploring options for interoperability with [nutpie](https://github.com/pymc-devs/nutpie).
This includes refactoring of the step method interface and how sampler stats are handled to be more compatible with McBackend datastructures.
Implementing new backends (e.g. `xarray` or Dask) in McBackend and benchmarking their performance is also within the scope of this project.

### Potential mentors:
* Michael Osthege
* Colin Carroll
* Osvaldo Martin

### Info

* Hours: 175
* Expected outcome: Refactoring of step method interfaces, overhaul of MultiTrace interface, removal of BaseTrace and InferenceDataConverter.
* Skills required: Python, NumPy, ArviZ/xarray
* Difficulty: Easy

## Better tools to interpret complex regression models 

Bambi allows building Generalized Linear Models for Location, Scale, and Shape. The interpretation of parameter estimates can be challenging, especially when the model contains several predictors of different nature, possibly transformed, and model parameters are modified with link functions. To simplify the understanding, researchers often prefer to concentrate on simpler and easily interpretable quantities and visualizations. However, calculating these quantities and their standard errors is both time-consuming and non-trivial.  [Bambi](https://bambinos.github.io/bambi/) currently has some [visualization features](https://github.com/bambinos/bambi/pull/517)  currently has some visualization features to aid in comprehending model predictions, and this plan aims to enhance these features. A useful reference for our goals is the R library [marginaleffects](https://vincentarelbundock.github.io/marginaleffects/index.html).

### Potential mentors:
* Tomás Capretto
* Osvaldo Martin

### Info
* Hours: 350
* Expected outcome: An implementation of one or more plotting functions to aid in the interpretation of Bambi's models
* Skills required: Python, Matplotlib, familiarity with generalized linear models, 
* Difficulty: Medium

## Fast Exact Gaussian Processes 

While flexible and elegant, Gaussian processes are notoriously poor at scaling with larger datasets, necessitating the use of approximations. With the new PyTensor backend, there is now an opportunity to implement newer exact algorithms for fitting GPs that leverage GPUs. The [Black Box Matrix-Matrix algorithm](https://proceedings.neurips.cc/paper/2018/file/27e8e17134dd7083b050476733207ea1-Paper.pdf) is one example of this, and is currently only available in GPyTorch. 

### Potential mentors:
* Bill Engels
* Chris Fonnesbeck

### Info
* Hours: 350
* Expected outcome: An implementation of the Black Box Matrix-Matrix algorithm in PyMC
* Skills required: Python, statistics, GPs
* Difficulty: Medium

## Spatial modeling

This project will improve PyMCs support for modeling spatial processes.  There are many possible algorithms one may choose to work on, such as Gaussian process based methods for point processes like [Nearest Neighbor GPs](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC5927603/) or the Vecchia approximation, and models that are types of Gaussian Markov Random Fields, like CAR, ICAR and BYM models.  Implementions of these can be found in the R package [CARBayes](https://cran.r-project.org/web/packages/CARBayes/vignettes/CARBayes.pdf) and [INLA](https://www.r-inla.org/).  Past work in PyMC has shown promising results and this project would build on that. 

### Potential mentors:
* Bill Engels
* Chris Fonnesbeck

### Info
* Hours: 350
* Expected outcome: An implementation of one or more of the methods listed above, along with one or more notebook examples that can be added to the PyMC docs demonstrating these techniques.  
* Skills required: Python, statistics, GPs
* Difficulty: Medium

## Extend automatic discrete marginalization functionality in PyMC-experimental

PyMC-Experimental includes a specialized PyMC [MarginalModel](https://github.com/pymc-devs/pymc-experimental/blob/main/pymc_experimental/marginal_model.py) subclass that can marginalize finite discrete univariate variables from the logp for more efficient MCMC sampling. 

A non-trivial example using this functionality in a multiple changepoint model can be found in [this gist](https://gist.github.com/ricardoV94/f986686ce86511b293c5dd6be374e51d)

This functionality is for now restricted to Bernoulli, Categorical and DiscreteUniform distributions. This project would extend it to truncated versions of other discrete distributions like TruncatedBinomial or TruncatedPoisson.

Secondly, this project would develop functionality to automatically recover marginalized variables after MCMC sampling. A manual implementation of this process is shown in the gist above. Note that in that gist we approximate the recovery by taking argmax(p) instead of sampling categorical(p). This was just for the sake of simplicity, although many times the posterior is so peaked that argmax(p) is valid enough.

This project could also contribute a pymc-example showcasing the new functionality.

This project will require interacting with [PyTensor](https://pytensor.readthedocs.io/en/latest/), which is the backend used by PyMC. See https://www.pymc.io/projects/docs/en/v5.0.2/learn/core_notebooks/pymc_pytensor.html for more details. An understanding of probability theory is helpful but not a requirement (you can learn as you go)

### Info
* Hours: 350
* Expected outcome: MarginalModel will allow marginalization of truncated discrete variables and will offer utility to recover marginalized variables.
* Skills required: Python, Probability
* Difficulty: High

### Potential mentors:
* Ricardo Vieira
* Rob Zinkov


## Support automatic derivation of arbitrary censoring logp

PyMC can automatically derive the logp of certain censoring processes such as left and/or right censoring, and rounding. This project would extend the ability to arbitrary forms of censoring of which left/right and rounding are just special cases. This would include interval censoring and binning.

<details>
 <summary>Expand for a more detailed description of the project</summary>

PyMC `logprob` sub-module allows the automatic derivation of logp from expressions like `pm.math.exp(pm.Normal.dist())` which corresponds to a `pm.LogNormal.dist()`. Mathematically, this represents a one-to-one transformation from one domain (real) to another (positive real). More complex probability distributions can be created by mapping arbitrary portions of the domain to new domains. Such mappings need not always be one-to-one. 

For example `pm.math.clip(pm.Normal.dist(), -1, +1)` maps everything to the left of `-1` to `-1`, everything to the right of `+1` to `+1`, and everything in between to the original domain. PyMC understands this expression corresponds to a [Censoring process](https://en.wikipedia.org/wiki/Censoring_(statistics)) and is able to infer the correct logp. This is used by [pm.Censored](https://www.pymc.io/projects/docs/en/stable/api/distributions/generated/pymc.Censored.html), to obtain Censored versions of any distributions for which the `logcdf` method is implemented.

```python
import pymc as pm

x = pm.Normal.dist()
print(pm.logp(x, -1).eval())  # -1.4189385332046727

x_censored = pm.math.clip(x, -1, 1)
print(pm.logp(x_censored, -1).eval())  # -1.8410216711108427
```

The goal of this project is to extend the class of censoring graphs that can be understood by PyMC. For instance in interval censoring, the values between (a, b) are censored, but outside this range the values can be perfectly observed (this is the reverse of what `pm.math.clip` does). Such process can be expressed by:

```python
import numpy as np

a = -1
b = 1
censoring_encoding = 0

x = pm.Normal.dist()
x_censored = pm.math.switch(
    pm.math.and_(x > a, x < b), 
    censoring_encoding, 
    x,
)
pm.logp(x_censored, 0.0)  # NotImplementedError: PyMC could not infer logp of input variable
```

The goal would be to make PyMC understand this type of graphs and generate the correct logp expressions. Extra challenge comes from understanding equivalent graphs. All the following represent the same interval censoring process, and should evaluate to equivalent logp expressions:

```python
x_censored = pm.math.switch(
  pm.math.and_(x > a, x < b), 
  interval_encoding, 
  x,
)

x_censored = pm.math.switch(
  x < a, 
  x, 
  pm.math.switch(
    x < b,
    interval_encoding, 
    x,
)

x_censored = pm.math.switch(
  x < b, 
  pm.math.switch(
    x < a,
    x,
    interval_encoding, 
  ),
  x,
)
```

Finally, such process needs not be restricted to one single encoding value. The subsequent graph maps x to -1 when it is below, a, and to 1 when it is above b, but leaves x unchanged in between:

```python
x = pm.Normal.dist()
x_censored = pm.math.switch(
  x < a,
  -1,
  pm.math.switch(
    x < b,
    x,
    1,
  ),
)
```

Note: We could have an arbitrary number of non-overlapping cutoff points and encoding codes. An example of this type of process is shown in the [binning pymc-example](https://www.pymc.io/projects/examples/en/latest/case_studies/binning.html)

</details>

This project will require learning how to parse [PyTensor](https://pytensor.readthedocs.io/en/latest/) graphs, which is the backend used by PyMC. See https://www.pymc.io/projects/docs/en/v5.0.2/learn/core_notebooks/pymc_pytensor.html for more details. An understanding of probability theory is helpful but not a requirement (you can learn as you go)

### Info
* Hours: 350
* Expected outcome: PyMC logprob submodule will understand arbitrary censoring encoding models.
* Skills required: Python, statistics
* Difficulty: High

### Potential mentors:
* Ricardo Vieira
* Larry Dong


## General framework for linear state space models
 
Linear state space models offer a general framework for implementing a huge number of time series models in PyMC. [Statsmodels](https://www.statsmodels.org/stable/examples/index.html#state-space-models), for example, uses a single state space framework to implement SARIMAX, VARMAX, exponential smoothing, factor models, and various decompositions. While implemention of these models is in principle possible in PyMC using `pytensor.scan`, important details require attention relating to performance and JAX/Numba backend compatibility, including support for [linear algebra functions](https://github.com/pymc-devs/pytensor/issues/161), [scan performance with linear algebra operations](https://gist.github.com/jessegrabowski/acd3235833163943a11654d78a72f04b), and a high-performance Kalman Filter implementation. Solving these problems would pave the way for a state space sub-module for PyMC, similar to the guassian process module, that would allow users to easily model time series using linear state space.
 
 ### Potential Mentors
 - Jesse Grabowski
 
 ### Info
 - Hours: 350
 - Expected outcome: A PyMC module simiar to`pm.gp` that would allow users to construct performant state space models
 - Skills required: Python; familiarity with `pytensor` and `pytensor.scan` or similar (`theano.scan`, `jax.lax.scan`); linear algebra; numba and jax; time series
 - Difficulty: High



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

### Info
* Hours: 350
* Expected outcome: A more consistent step method API
* Skills required: Python, statistics
* Difficulty: Low

