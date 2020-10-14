PyMC3 has a very rich notebook (NB) gallery. With the goal of standardizing and giving an identity to this gallery, here are a few steps to check when you create or update a NB:

1. In a cell just below the cell where you imported matplotlib (usually the first one), set the ArviZ style and display format (this has to be in another cell than the MPL import because of the way MPL sets its defaults):

    ```python
    RANDOM_SEED = 8927
    np.random.seed(RANDOM_SEED)
    az.style.use("arviz-darkgrid")
    ```

    A good practice is also to set a random seed as above, to improve reproducibility. Also, please check convergence (e.g. `assert all(r_hat < 1.03)`) because we sometime re-run notebooks automatically without carefully checking each one.

2. We run some code-quality checks on our notebooks during Continuous Integration. The easiest way to make sure your notebook(s) pass the CI checks is using [pre-commit](https://github.com/pre-commit/pre-commit). You can install it with

    ```bash
    pip install -U pre-commit
    pre-commit install
    ```

    Then, to run the code-quality checks, you can do, e.g.:

    ```bash
    pre-commit run --files notebook1.ipynb notebook2.ipynb
    ```

    replacing `notebook1.ipynb` and `notebook2.ipynb` with any notebook you've modified.

3. (note: this step will eventually be merged in with step 2) You should format your notebook using [black](https://github.com/psf/black), which can be run via [nbqa](https://github.com/nbQA-dev/nbQA), e.g.:

    ```python
    pip install -U nbqa
    nbqa black notebook1.ipynb notebook2.ipynb
    ```

    replacing `notebook1.ipynb` and `notebook2.ipynb` with any notebook you've modified.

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


4. Once you're finished with your NB, add a very last cell with [the watermark package](https://github.com/rasbt/watermark). This will automatically print the versions of Python and the packages you used to run the NB -- reproducibility rocks!

    ```python
    %load_ext watermark
    %watermark -n -u -v -iv -w
    ```

    `watermark` should be in your virtual environment if you installed our `requirements-dev.txt`. Otherwise, just run `pip install watermark`.

You're all set now 🎉 You can push your changes, open a pull request, and, once it's merged, rest with the feeling of a job well done 👏 
Thanks a lot for your contribution to open-source, we really appreciate it!