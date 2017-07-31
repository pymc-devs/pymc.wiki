This is currently a clearing house for ideas on the future development of PyMC. It will evolve into a roadmap after discussion.

## Database support

PyMC 2 supported a variety of database backends for storing traces. It may be worth choosing a small subset, e.g. RAM, SQLite, txt.

- Use Odo and Blaze could be used to support a multitude of backends
- Use BColz to reduce memory usage
- Dask 

## Alternative computational backends

PyMC3 is based on Theano, and uses it for creating and computing the DAG that comprises the probabilistic model. There has been interest in looking at the feasibility of using alternative libraries to fit PyMC models:

- PyTorch
- TensorFlow

This would take a lot of work, but may ultimately make modeling easier and computing more efficient, and therefore  is worth exploring.

## Model Checking

~~- Goodness of fit: posterior predictive checks~~
- Convergence diagnostics: ~~Gelman-Rubin~~, ~~Geweke~~
    + would be nice to automate convergence diagnostics, such that burn-in automatically halts following a criterion threshold

## Non-parametric Bayes

- Dirichlet Processes
- ~~Gaussian Processes~~
- Polya Tree Mixtures

## Specialized sub-models and modules

In the spirit of the `glm` module, it should be possible to automate the construction of many types of models or sub-models.

- radial basis functions
- splines
- survival models

## Non-MCMC Fitting Methods

MCMC methods do not scale well to large datasets. It will be important to start thinking about some of the alternatives that have emerged in the past few years, and how they might be implemented in PyMC.

- ~~[stochastic variational inference](http://www.jmlr.org/papers/v14/hoffman13a.html)~~
- [expectation propagation](https://arxiv.org/pdf/1412.4869.pdf)

## Additional Samplers

- [Riemmannian Manifold No U-Turn Sampler](http://arxiv.org/abs/1304.1920)

## Theano Extensions

- Handle large scale data by extending Theano to Spark

## Variational inference

- [Hierarchical Variational Models](https://arxiv.org/abs/1511.02386)
