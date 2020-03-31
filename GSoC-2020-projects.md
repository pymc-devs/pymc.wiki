## Getting started

New contributors should first read the [developer](https://docs.pymc.io/developer_guide.html) guide and learn the basics of [Theano](http://deeplearning.net/software/theano/) (or Tensorflow 2 and Tensorflow Probability if you are looking to contribute to PyMC4). Also they should read through some of the [examples](http://pymc-devs.github.io/pymc3/examples.html) in the [PyMC3 docs](http://pymc-devs.github.io/pymc3/). 

To be considered as a GSoC student, you should make a PR to PyMC3 or PyMC4. It can be something small, like a doc fix or simple bug fix. Some beginner friendly issues can be found [here](https://github.com/pymc-devs/pymc3/labels/beginner_friendly). 

# Projects

* [Support more than one sampler in  PyMC4](#support-more-than-one-sampler-in-PyMC4)
* [Add Gaussian Proccess interface to PyMC4](#add-gaussian-proccess-interface-to-PyMC4)
* [Add variational inference interface to PyMC4](#add-variational-inference-interface-to-PyMC4)
* [Fork and streamline Theano to better serve PyMC3](#fork-and-streamline-Theano-to-better-serve-PyMC3)
* [Replace backends with xarray](#replace-backends-with-xarray)
* [Add better support for time-series models](#add-better-support-for-time-series-models)
* [Dirichlet processes](#dirichlet-processes)
* [Improve support for predictive sampling](#extend-and-improve-predictive-sampling)


## Support more than one sampler in  PyMC4
The main goal for PyMC4 is to become a high-level interface for [TensorFlow Probability](https://www.tensorflow.org/probability) that focuses on usability and high-level model specification and inference. PyMC4 currently only supports one sampler, this sampler is not suitable for discrete variables, also this sampler could have problems for multimodal distributions. Thus, PyMC4 should support more than one sampler and also it should be able to auto-assign samplers in a similar fashion as PyMC3 does. This is related to [#187](https://github.com/pymc-devs/pymc4/issues/187) and [#171](https://github.com/pymc-devs/pymc4/issues/171)

## Potential mentors
* Junpeng Lao
* Thomas Wiecki
* Osvaldo Martin

### Add Gaussian Process and optimization methods interface to PyMC4
The main goal for PyMC4 is to become a high-level interface for [TensorFlow Probability](https://www.tensorflow.org/probability) that focuses on usability and high-level model specification and inference. PyMC4 currently lacks support for Gaussian Process and optimization methods. This project looks to bring PyMC4 GP and optimization features at least on par to those of PyMC3.

### Potential mentors
* Chris Fonnesbeck
* Osvaldo Martin


### Add variational inference interface to PyMC4
The main goal for PyMC4 is to become a high-level interface for [TensorFlow Probability](https://www.tensorflow.org/probability) that focuses on usability and high-level model specification and inference. PyMC4 currently lacks support for Variational Inference. This project looks to bring PyMC4 GP and optimization features at least on par to those of PyMC3.

### Potential mentors
* Maxim Kochurov
* Luciano Paz

## Fork and streamline Theano to better serve PyMC3
PyMC3 is based on Theano, and uses it for creating and computing the graph that comprises the probabilistic model. Given the discontinuation of support for Theano, we have decided to fork the project and keep maintaining it until we have a PyMC4 version on par with PyMC3. This a vital project to ensure the functionality of PyMC3.

### Potential mentors
* Junpeng Lao
* Brandon Willard
* Ravin Kumar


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
* Austin Rochford
* Maxim Kochurov

## Extend and Improve Predictive Sampling

PyMC3 has minimal support for predictive sampling, meaning that its models are difficult to use for predictive applications.  Predictive sampling is supported only for relatively limited cases related to model critiquing.  In particular, there is no built-in support for predictive sampling for unseen cases (out-of-sample prediction) of the sort needed for machine learning-style application. Issues involved including extending distribution transformations to forward sampling, handling changes in the shape of predictors and observed random variables, and automatically selecting variables from the posterior distribution in predictive sampling.

### Potential mentors:
* 