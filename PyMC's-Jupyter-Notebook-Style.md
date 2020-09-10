PyMC3 has a very rich notebook (NB) gallery. With the goal of standardizing and giving an identity to this gallery, here are a few steps to check when you create or update a NB:

1. The import statements follow the following order, separate between standard-library imports and third-parties:
    - Absolute imports first (`import xyz as x`)
    - Relative imports second (`from xyz import function)`

    In each section, sort imports alphabetically, then leave a blank space after each section. For instance:

    ```python
    import os

    from glob import glob

    import arviz as az
    import matplotlib.pyplot as plt
    import pymc3 as pm

    from pandas.plotting import scatter_matrix
    from scipy.special import expit as logistic
    ```

    You can check that your imports are sorted correctly using [isort](https://github.com/PyCQA/isort) via [nbQA](https://github.com/nbQA-dev/nbQA), by running the following from the command line:

    ```bash
    nbqa isort your_notebook.ipynb --treat-comment-as-code '# %%' --lines-between-types 1 --check-only
    ```

    or, to let it sort your imports for you,

    ```bash
    nbqa isort your_notebook.ipynb --treat-comment-as-code '# %%' --lines-between-types 1 --nbqa-mutate
    ```

    This will be checked as part of the CI process - see [here](https://github.com/pymc-devs/pymc3/blob/master/.github/workflows/pre-commit.yml).

2. In a cell just below the cell where you imported matplotlib (usually the first one), set the ArviZ style and display format (this has to be in another cell than the MPL import because of the way MPL sets its defaults):

    ```python
    %config InlineBackend.figure_format = 'retina'
    RANDOM_SEED = 8927
    np.random.seed(RANDOM_SEED)
    az.style.use('arviz-darkgrid')
    ```

    A good practice is also to set a random seed as above, to improve reproducibility. Also, please check convergence (e.g. `assert all(r_hat < 1.03)`) because we sometime re-run notebooks automatically without carefully checking each one.

3. Once you're finished with your NB, add a very last cell with [the watermark package](https://github.com/rasbt/watermark). This will automatically print the versions of Python and the packages you used to run the NB -- reproducibility rocks!

    ```python
    %load_ext watermark
    %watermark -n -u -v -iv -w
    ```

    `watermark` should be in your virtual environment if you installed our `requirements-dev.txt`. Otherwise, just run `pip install watermark`.

4. Black-format with [black_nbconvert](https://github.com/dfm/black_nbconvert): on the command line, run `black_nbconvert /path/to/a/notebook.ipynb` and your NB will be formatted inplace automatically 😉 

    Again, `black_nbconvert` should be in your environment if you installed our `requirements-dev.txt`. Otherwise, just run `pip install black_nbconvert`.

    NB: sometimes, [Black will be frustrating](https://stackoverflow.com/questions/58584413/black-formatter-ignore-specific-multi-line-code/58584557#58584557) (well, who isn't?). In these cases, you can disable its magic for specific lines of code: just write `#fmt: on/off` to disable/re-enable it, like this:

    ```python
    # fmt: off
    np.array(
        [
            [1, 0, 0, 0],
            [0, -1, 0, 0],
            [0, 0, 1, 0],
            [0, 0, 0, -1],
        ]
    )
    # fmt: on
    ```

    You're all set now 🎉 You can push your changes, open a pull request, and, once it's merged, rest with the feeling of a job well done 👏 
    Thanks a lot for your contribution to open-source, we really appreciate it!
