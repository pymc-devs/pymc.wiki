## Planned new features

- Python 3 compatibility
- Automatic multiprocessing
    - See https://github.com/pymc-devs/pymc/issues/48 for discussion.
- New gradient-based samplers
- multiple chains
- replace Fortran likelihoods with Theano


## Database support

Do we want to support a variety of databases for storing traces? My experience was that this can be a pain. I recommend choosing a small subset, e.g. RAM, SQLite, txt.


## Features to port from PyMC 2

- factor potentials: these are very handy for imposing arbitrary constraints on a model
- goodness of fit functions: will require having functions for distribution expected values and random number generators
- graphing routines?

## Wish list

- automatic convergence diagnostics: if we go to multiple parallel chains, we would be able to calculate the G-R statistic on the fly.
- additional non-parametric Bayesian methods: GP, DP, etc.
- D3 graphics
