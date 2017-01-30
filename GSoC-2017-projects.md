## Convert sampling methods to pure Theano

Theano is the computational backend for PyMC3. It allows us to specify models as a graph, via a series of expressions, and then compute across it. Currently, our sampling methods partially use calls to Python functions and data structures, and partially use Theano's machinery. We anticipate a significant performance improvement to PyMC3 if these methods can be ported completely to Theano.

## Alternative computational engines

PyMC3 is based on Theano, and uses it for creating and computing the graph that comprises the probabilistic model. There has been interest in looking at the feasibility of using alternative libraries to fit PyMC models:

* PyTorch
* TensorFlow

This would take a lot of work, but may ultimately make modeling easier and computing more efficient, and therefore is worth exploring.


## Implement non-parametric Bayesian methods

Bayesian non-parametric methods are a powerful set of tools that allow for probabilistic inference without conditioning on a particular functional form. We have recently incorporated Gaussian processes into the master branch, but there are several opportunities to improving and expanding this capacity:

* implement Dirichlet processes
* implement Polya tree mixtures
* improve and automate Gaussian processes module

Such methods would greatly improve the ability for PyMC3 to be used as a black-box probabilistic machine learning tool.

## Implement Reimannian Manifold HMC

The current state-of-the-art in gradient-based MCMC is the Hamiltonian Monte Carlo method, which uses gradient information about the model to improve sampling. A further generalization of this approach is Reimannian Manifold HMC, which improves the auto-tuning behavior of the NUTS algorithm.