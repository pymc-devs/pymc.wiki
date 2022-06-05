# PyMC Installation for Linux

We recommend using [Anaconda](https://www.anaconda.com/) (or [Miniforge](https://github.com/conda-forge/miniforge)) to install Python on MacOS, which allows for packages to be installed using its `conda` utility.

```console
conda create -c conda-forge -n pymc_env python pymc
conda activate pymc_env
```
If you like, replace the name `pymc_env` with whatever environment name you prefer.

## JAX sampling

If you wish to enable sampling using the JAX backend via NumPyro (experimental), the following should also be installed:

```console
pip install jax jaxlib numpyro
```

Similarly, to use BlackJAX for sampling it should be installed via `pip`:

```console
pip install blackjax
```


## PyMC3 Installation

If you are looking for PyMC3, it can be installed from Conda Forge (conda-forge):

```console
conda create -c conda-forge -n pymc3_env python pymc3 theano-pymc mkl mkl-service
conda activate pymc3_env
```

Note that you **must** specifically request `theano-pymc` or you will get an obsolete version of PyMC3 that works with the now-abandoned `theano` library.  We encourage you to test this with the `--dry-run` flag to ensure you get up-to-date versions. 

While discouraged due to reports of installation problems you could try to install PyMC3 and its dependencies via PyPI using `pip`:

```console
pip install pymc3
```
