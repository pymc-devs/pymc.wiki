# Getting started

New contributors should first read the [developer](https://docs.pymc.io/developer_guide.html) guide and learn the basics of [PyTensor](https://github.com/pymc-devs/pytensor). Also they should read through some of the [examples](https://docs.pymc.io/projects/examples/en/latest/) in the [PyMC docs](https://docs.pymc.io). 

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

