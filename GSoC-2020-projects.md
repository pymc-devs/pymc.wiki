## Getting started

New contributors should first read the [developer](https://docs.pymc.io/developer_guide.html#model-context-and-random-variable) guide and learn the basics of [Theano](http://deeplearning.net/software/theano/) (or Tensorflow 2 and Tensorflow Probability if you are looking to contribute to PyMC4). Also they should read through some of the [examples](http://pymc-devs.github.io/pymc3/examples.html) in the [PyMC3 docs](http://pymc-devs.github.io/pymc3/). 

To be considered as a GSoC student, you should make a PR to PyMC3 or PyMC4. It can be something small, like a doc fix or simple bug fix. Some beginner friendly issues can be found [here](https://github.com/pymc-devs/pymc3/labels/beginner_friendly). 

# Projects

* [Help in creating the upcoming PyMC4 based on Tensorflow Probability](#help-in-creating-the-upcoming-pymc4-based-on-tensorflow-probability)
* [Support more than one sampler in  PyMC4](#support-more-than-one-sampler-in-PyMC4)
* [Replace backends with xarray](#replace-backends-with-xarray)
* [Add better support for time-series models](#add-better-support-for-time-series-models)
* [Dirichlet processes](#dirichlet-processes)

## Help in creating the upcoming PyMC4 based on Tensorflow Probability (We should split this into more than one project)
PyMC3 is based on Theano, and uses it for creating and computing the graph that comprises the probabilistic model. Given the discontinuation of support for Theano, we are moving to TensorFlow Probability (TFP), a library for probabilistic reasoning and statistical analysis in TensorFlow.

TFP's focus is to provide a strong foundation upon which flexible statistical models for inference and prediction can be constructed from the ground up. However its focus is not to provide a high-level API which makes construction and fitting of common classes of models easy for applied users. Thus, the main goal for PyMC4 is to become a high-level interface for TFP that focuses on usability and high-level model specification and inference. Leveraging TFP will have many benefits for our developers and users alike. TensorFlow is widely supported and is a _de facto_ industry standard, making it a viable long-term solution for supporting computation for PyMC. With TFP, we can stand on the shoulders of giants and benefit from the work being done to build a highly performant and scalable statistical package with out-of-the-box support for GPUs and TPUs, as well as state-of-the-art inference algorithms including Markov Chain Monte Carlo and variational inference.

### Potential mentors
* Chris Fonnesbeck
* Thomas Wiecki
* Junpeng Lao
* Colin Carroll
* Maxim Kochurov

### Support more than one sampler in  PyMC4
The main goal for PyMC4 is to become a high-level interface for TFP that focuses on usability and high-level model specification and inference. PyMC4 currently only supports one sampler, this sampler is not suitable for discrete variables, also this sampler could have problems for multimodal distributions. Thus, PyMC4 should support more than one sampler and also it should be able to auto-assign samplers in a similar fashion as PyMC3 does. This is related to [#187](https://github.com/pymc-devs/pymc4/issues/187) and [#171](https://github.com/pymc-devs/pymc4/issues/171)

### Potential mentors
* 
* Osvaldo Martin
*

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
