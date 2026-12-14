# ci-github-actions-demo

A GitHub Actions workflow runs on pushes to `main`. It prints a greeting and
runs the Python unit tests on Python 3.7, 3.8, 3.9, and 3.10 using an Ubuntu
22.04 runner. A separate workflow runs daily at midnight UTC and prints a
completion message.

The older Python versions are end-of-life, and the Ubuntu 22.04 GitHub-hosted
runner is scheduled for retirement in April 2027.

Run the tests locally with:

```shell
python -m unittest -v
```

The project uses only Python's standard library, so no additional dependencies
need to be installed.