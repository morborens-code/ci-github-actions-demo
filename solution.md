# GitHub Actions CI Demo: Solution

This lesson covers a basic CI workflow, Python unit tests, scheduled workflows,
and matrix builds.

## Repository setup

1. Create a GitHub repository named `ci-github-actions-demo` and initialize it
   with a README. The repository for this lesson is
   [morborens-code/ci-github-actions-demo](https://github.com/morborens-code/ci-github-actions-demo).
2. Clone it and enter the directory:

   ```powershell
   git clone git@github.com:morborens-code/ci-github-actions-demo.git
   cd ci-github-actions-demo
   ```

3. Add workflow files under `.github/workflows/`. GitHub detects workflows in
   this directory.

## Part 1: Continuous Integration

### Task 1: Basic workflow

Create `.github/workflows/ci.yml` to run on pushes to `main`. Use
`actions/checkout@v3` to check out the repository and a shell step to print:

```text
Hello, CI with GitHub Actions!
```

The complete workflow, including the later test and matrix changes, is shown
under [Task 4](#task-4-matrix-builds).

### Task 2: Run Python tests

1. Create `main.py` with a simple function:

   ```python
   def add(a: int, b: int) -> int:
       return a + b
   ```

2. Create `test_main.py` using `unittest`:

   ```python
   import unittest

   from main import add


   class TestAdd(unittest.TestCase):
       def test_positive_numbers(self):
           self.assertEqual(add(2, 3), 5)

       def test_negative_numbers(self):
           self.assertEqual(add(-2, -3), -5)

       def test_zero(self):
           self.assertEqual(add(0, 3), 3)


   if __name__ == "__main__":
       unittest.main()
   ```

3. Add `actions/setup-python@v4` and a test step to the CI workflow. Task 2
   requires Python 3.9; Task 4 extends this to four Python versions.
4. Run the tests locally:

   ```powershell
   python -m unittest -v
   ```

   The project uses only Python's standard library, so no additional
   dependencies need to be installed. The expected result is three passing
   tests.

## Part 2: Advanced GitHub Actions

### Task 3: Cron scheduling

Create `.github/workflows/scheduled.yml`:

```yaml
name: Scheduled build

on:
  schedule:
    - cron: "0 0 * * *"
  workflow_dispatch:
  push:
    branches:
      - main
    paths:
      - .github/workflows/scheduled.yml

jobs:
  scheduled-build:
    runs-on: ubuntu-24.04
    steps:
      - name: Check out code
        uses: actions/checkout@v3

      - name: Print completion message
        run: echo "Scheduled build completed successfully!"
```

The cron expression schedules the workflow daily at midnight UTC. Scheduled
workflows run from the default branch and GitHub may delay a scheduled run.
The `workflow_dispatch` event also allows a manual run from the Actions tab,
and changes to this workflow file on `main` trigger a verification run. Check
the run logs for `Scheduled build completed successfully!`.

### Task 4: Matrix builds

Update `.github/workflows/ci.yml` to test Python 3.7, 3.8, 3.9, and 3.10:

```yaml
name: CI

on:
  push:
    branches:
      - main

jobs:
  test:
    runs-on: ubuntu-22.04
    strategy:
      fail-fast: false
      matrix:
        python-version: ["3.7", "3.8", "3.9", "3.10"]
    steps:
      - name: Check out code
        uses: actions/checkout@v3

      - name: Print greeting
        run: echo "Hello, CI with GitHub Actions!"

      - name: Set up Python
        uses: actions/setup-python@v4
        with:
          python-version: ${{ matrix.python-version }}

      - name: Run tests
        run: python -m unittest -v
```

Each version runs in a separate job; `fail-fast: false` lets the other jobs
finish even if one fails. The requested Python versions are end-of-life, and
the Ubuntu 22.04 GitHub-hosted runner is scheduled for retirement in April
2027.

## Push and verify

1. Commit and push the files to `main`:

   ```powershell
   git add README.md solution.md main.py test_main.py .github/workflows/ci.yml .github/workflows/scheduled.yml
   git commit -m "Add GitHub Actions CI exercises"
   git push origin main
   ```

2. Open the repository's [Actions tab](https://github.com/morborens-code/ci-github-actions-demo/actions)
   and select the latest **CI** run. Check that all four matrix jobs succeeded,
   the greeting appears, and each job reports three passing tests.
3. Open **Scheduled build** and select **Run workflow** to test it manually,
   or wait for the scheduled time. Check the run's completion message.
