# PyMC Installation on MacOS

We recommend using [Anaconda](https://www.anaconda.com/) (or [Miniforge](https://github.com/conda-forge/miniforge)) to install Python on MacOS, which allows for packages to be installed using its `conda` utility.

```bash
conda create -c conda-forge -n pymc_env python=3.9 pymc
conda activate pymc_env
```
If you like, replace the name `pymc_env` with whatever environment name you prefer.

## Jax sampling

If you wish to enable sampling using the Jax backend via NumPyro (experimental), the following should also be installed:

```console
conda install jax numpyro
```

Similarly, to use Blackjax for sampling it should be installed via `pip`:

```console
pip install blackjax
```


## PyMC v3 installation

If you are looking for PyMC3, then replace the above with 

```console
conda create -c conda-forge -n pymc3_env python=3.9 pymc3
conda activate pymc3_env
```
For older (Intel) Macs, you can should also install the Intel Math Kernel Library (MKL) for improved speed:

```console
conda create -c conda-forge -n pymc3_env python=3.9 pymc3 theano-pymc mkl mkl-service
conda activate pymc3_env
```

Note that you **must** specifically request `theano-pymc` or you will get an obsolete version of PyMC3 that works with the now-abandoned `theano` library.  We encourage you to test this with the `--dry-run` flag to ensure you get up-to-date versions. 