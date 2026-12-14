# ci-github-actions-demo

## Workflows

- **CI:** On pushes to `main`, checks out the code, prints a greeting and runs
  the Python unit tests on versions 3.7, 3.8, 3.9 and 3.10 using a matrix.
- **Scheduled build:** Checks out the code and prints a completion message
  daily at midnight UTC (`0 0 * * *`). It can also be started manually from the
  Actions tab, or by pushing changes to its workflow file on `main`.

See [solution.md](solution.md) for the instructions for both parts.

The older Python versions are end-of-life, and the Ubuntu 22.04 GitHub-hosted
runner is scheduled for retirement in April 2027.

## Local tests

Run the tests locally with:

```shell
python -m unittest -v
```

The project uses only Python's standard library, so no additional dependencies
need to be installed.
