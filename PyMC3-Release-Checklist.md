This documents the recommended procedure for creating a new release of PyMC3. Each of the following steps should be executed in order:

1. Create branch for release, and check out this branch.

1. Ensure that the example notebooks in `docs/source/notebooks` run without error. 

1. Update `RELEASE-NOTES.md` with all important changes since the previous release.

1. Increment the version number. This is currently located in three places:

    * `setup.py`
    * `pymc3\__init__.py`
    * `docs\source\conf.py`

1. Install for local development (with new version number), and run tests:

    ```bash
    python setup.py develop
    pytest pymc3/tests
    ```

1. Test that it installs with `pip`:

    * create test virtual environment (virtualenv)
    * activate virtualenv
    * install to virtualenv with `pip`
    * deactivate and delete virtualenv

1. Push branch to GitHub and confirm TravisCI test pass. 

1. Merge into master.

1. Tag release:

    ```
    git tag -a <version_number> -m <release_message>
    ``` 

1. Push tag to GitHub:

    ```
    git push --tags
    ```

1. Release on PyPI:

    ```bash
    python setup.py sdist upload
    python setup.py bdist_wheel upload
    ```

1. Release on CondaForge

    Update `meta.yml` information.

