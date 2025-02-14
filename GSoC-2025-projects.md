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


## Implement New Statespace Models
 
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