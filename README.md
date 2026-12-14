# ci-github-actions-demo

A GitHub Actions workflow runs on pushes to `main`. It prints a greeting and
runs the Python unit tests on Python 3.9 using an Ubuntu 24.04 runner.

Run the tests locally with:

```shell
python -m unittest -v
```

The project uses only Python's standard library, so no additional dependencies
need to be installed.