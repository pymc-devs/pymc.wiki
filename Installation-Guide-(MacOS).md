# PyMC Installation on MacOS

We recommend using [Anaconda](https://www.anaconda.com/) (or [Miniforge](https://github.com/conda-forge/miniforge)) to install Python on MacOS, which allows for packages to be installed using its `conda` utility.

```bash
conda create -c conda-forge -n pymc_env python=3.9 pymc
conda activate pymc_env
```

If you like, replace the name `pymc_env` with whatever environment name you prefer.