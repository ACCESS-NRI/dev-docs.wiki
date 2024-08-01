# CI/CD

Projects should try to include continuous integration and deployment workflows for testing and release. Where possible, these should use [GitHub Actions](https://github.com/features/actions). We have our own repository for custom actions at [ACCESS-NRI/actions](https://github.com/ACCESS-NRI/actions/). Some recommended Actions and examples of their usage are given at the bottom of this document.

## Actions Versioning

When we use actions and reusable workflows in GitHub Actions, we require certain levels of strictness for the version. 

We allow the following, from least to most strict:
* For ACCESS-NRI-internal actions (`access-nri/*` actions of any type) we allow any type of version reference. This includes branch references (including `@main`), tag references (`@2.0.1`) or commit references (`@as2u9e8u2e8u29eu9u8e29e`). This is because we these are developed in-house and are safely maintained. One use case for a less-restrictive version is that the `@main` branch reference can be employed so there are not as many pull requests to update the hashes for cross-repository actions/workflows. 
* For GitHub-published actions (`actions/*`) we allow major branch references (`@v5`), tag references (`@v5.0.1`) or commit references (`@3e892h2b983dhn239dj`). This is because these are core GitHub-created workflows and we have relative certainty as to their stability. 
* For any other action (`*/*`) we only allow commit references (`@r928jn2hdb293e2e298hd`) as we don't have any guarantee as to their stability, or the creators security policies. Although it isn't very readable, you can still put the tag that is associated with that commit in a comment (eg. `- uses some/action@o2udndj29d23jd29d298jdu32  # v0.2.1`).  

## Common Pitfalls (and how to step around them)

### Matrices at the Workflow Level (or, How to Create Dependent Jobs for Each Element of a Matrix)

**TL;DR:** Use a matrix job that calls a reusable workflow that has an input of `${{ matrix.element }}` - the reusable workflow can have multiple jobs!

GitHub Actions allows jobs to be done in parallel based on a matrix, like so:

```yml
jobs:
  test:
    name: Test Script With Python Version ${{ matrix.py-version }}
    runs-on: ubuntu-latest
    strategy:
      matrix:
        py-version: ['3.9', '3.10', '3.11']
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: ${{ matrix.py-version }}
      - run: python -m pytest my_script.py
```

Visually, it'd look something like this:

```txt
 ┌───[Test (3.9)]───┐
─┼───[Test (3.10)]──┼─
 └───[Test (3.11)]──┘
```

This works well for simple jobs, but sometimes the task at hand may be quite complex, and you don't necessarily want to have 1000 steps in the one matrix job - maybe you want to break it up into multiple, dependent jobs, for example one for testing and one for running - something that looks like this (given our previous example):

```txt
 ┌───[Test (3.9)]───[Run (3.9)]───┐
─┼───[Test (3.10)]──[Run (3.10)]──┼─
 └───[Test (3.11)]──[Run (3.11)]──┘
```

#### Pitfall 1: Just make `test` require `run`?

Initially, I'd just made a `run` job require `test`, like so:

```yml
# NOTE: THIS WILL NOT WORK!
jobs:
  test:
    name: Test Script With Python Version ${{ matrix.py-version }}
    runs-on: ubuntu-latest
    strategy:
      matrix:
        py-version: ['3.9', '3.10', '3.11']
    steps:
      # Test each ${{ matrix.py-version }} thing
  run:
    name: Run Script With Python Version ${{ matrix.py-version }}
    runs-on: ubuntu-latest
    needs:
      - test  # run only if the associated `py-version` succeeds
    steps:
      # Run each ${{ matrix.py-version }} thing
```

But this actually leads to random behavior, because all the matrix jobs in `test` complete, *only then* `run` starts, with no knowledge of any of the matrix element jobs:

```txt
 ┌───[Test (3.9)]───┐
─┼───[Test (3.10)]──┼──[Run]──
 └───[Test (3.11)]──┘
```

#### Pitfall 2: Each Dependent Job Gets a Matrix, too?

Okay, so why not just make `run` know about the matrix, and `needs: test`?

```yml
# NOTE: THIS WILL NOT WORK, EITHER!
jobs:
  test:
    name: Test Script With Python Version ${{ matrix.py-version }}
    runs-on: ubuntu-latest
    strategy:
      matrix:
        py-version: ['3.9', '3.10', '3.11']
    steps:
      # Test each ${{ matrix.py-version }} thing
  run:
    name: Run Script With Python Version ${{ matrix.py-version }}
    runs-on: ubuntu-latest
    needs:
      - test  # run only if the associated `py-version` succeeds
    strategy:  # I'll just add this, then...
      matrix:
        py-version: ['3.9', '3.10', '3.11' ]
    steps:
      # Run each ${{ matrix.py-version }} thing
```

But, each `py-version` job that spawn with `test` and `run` are not linked. For example, the failure of `[Test (3.9)]` would not stop `[Run (3.9)]` specifically from running. They fan in and out, like this:

```txt
 ┌───[Test (3.9)]───┐ ┌───[Run (3.9)]───┐
─┼───[Test (3.10)]──┼─┼───[Run (3.10)]──┼─
 └───[Test (3.11)]──┘ └───[Run (3.11)]──┘
```

#### Solution: Contain `Test`, `Run` in Reusable Workflow

The only way to have dependent, matrix-element-aware jobs is to contain them in a reusable workflow. Since the calling of a reusable workflow is technically a single 'job' (which, within the reusable workflow, can contain more jobs), we can do the following, instead:

```yml
### File: .github/workflows/test-and-run-all-things.yml
on:
  pull-request:
jobs:
  test-and-run-all-versions:
    name: Test and Run with ${{ matrix.py-version }}
    strategy:
      matrix:
        py-version: ['3.9', '3.10', '3.11']
    uses: .github.workflows/test-and-run-one-thing.yml  # a local reusable workflow!
    with:
      py-version: ${{ matrix.py-version }}

### File: .github.workflows/test-and-run-one-thing.yml
on:
  workflow_call:
    inputs:
      py-version:
        type: string
        required: true
        description: A version of python to test and run
jobs:
  test:
    name: Test Script With Python Version ${{ matrix.py-version }}
    runs-on: ubuntu-latest
    steps:
      # Test each ${{ inputs.py-version }} thing (not matrix.py-version!)
  run:
    name: Run Script With Python Version ${{ matrix.py-version }}
    runs-on: ubuntu-latest
    needs:
      - test  # run only if the associated `py-version` succeeds
    steps:
      # Run each ${{ inputs.py-version }} thing (not matrix.py-version!)
```

Which gives us our satisfying:

```txt
 ┌───[Test (3.9)]───[Run (3.9)]───┐
─┼───[Test (3.10)]──[Run (3.10)]──┼─
 └───[Test (3.11)]──[Run (3.11)]──┘
```

#### Further Reading

* [GitHub Article on Reusable Workflows](https://docs.github.com/en/actions/using-workflows/reusing-workflows)
* [GitHub Article on Matrices](https://docs.github.com/en/actions/using-jobs/using-a-matrix-for-your-jobs)

### Dynamic `default`s in `inputs`

**TL;DR**: You can't set a `default` of anything in `${{ ... }}`, only static strings. Instead create a job/step that sets that kind of default as an `env`. 

Currently, [only `string`s are allowed in `default`s](https://docs.github.com/en/actions/creating-actions/metadata-syntax-for-github-actions#inputsinput_iddefault). Sometimes, you need the `default` of an `input` to be based on another `input`, or an `env`, or any other thing available in `${{ ... }}`. However, these are not interpreted by GitHub Actions, and no error will be thrown. 

#### The Way That (Annoyingly) Doesn't Work

For example:

```yaml
inputs:
  name:
    type: string
    required: true
  nickname:
    type: string
    required: false
    default: ${{ inputs.name }}
jobs:
  print-name:
    runs-on: ubuntu-latest
    steps:
      - run: echo 'My name is ${{ inputs.name }} and you can call me ${{ inputs.nickname }}!'
```

The result of this with `inputs.name: Jim` will give `"My name is Jim and you can call me !"`, with the empty string being substituted for `${{ inputs.nickname }}`. 

#### The Way That Does Work

So, one has to set the default in a kind of roundabout way. One way to do this is to have a job or step that sets the default as an `env` instead, like so:

```yaml
inputs:
  name:
    type: string
    required: true
  nickname:
    type: string
    required: false
    # default: ${{ inputs.name }}
jobs:
  set-defaults:
    runs-on: ubuntu-latest
    outputs:
      nickname: ${{ steps.defaults.outputs.nickname }}
    steps:
      - id: defaults
        run: |
          if [ -z "${{ inputs.nickname }}" ]; then
            echo "nickname=${{ inputs.name }}" >> $GITHUB_OUTPUT
          else
            echo "nickname=${{ inputs.nickname }}" >> $GITHUB_OUTPUT
          fi
  print-name:
    runs-on: ubuntu-latest
    needs:
      - set-defaults
    steps:
      - run: echo 'My name is ${{ inputs.name }} and you can call me ${{ needs.set-defaults.outputs.nickname }}!'
```

Which will give the appropriate `"My name is Jim and you can call me Jim!"` with no `inputs.nickname`, but will give the correct one when `inputs.nickname` is set - for example, `"My name is Jim and you can call me Jimbo!"` with `inputs.nickname: Jimbo`.

This can be simplified to the step level, if you don't want to make it it's own job. 

## Example Usage of Common Actions

### Checking out your repo

**Action**: [```actions/checkout```](https://github.com/marketplace/actions/checkout)

**Example usage**: https://github.com/ACCESS-NRI/intake-dataframe-catalog/blob/main/.github/workflows/ci.yml#L9

### Setting up Python

**Action** [```actions/setup-python```](https://github.com/marketplace/actions/setup-python)

**Example usage**: https://github.com/ACCESS-NRI/intake-dataframe-catalog/blob/main/.github/workflows/cd.yml#L16

### Customizable code linting/formatting

**Action**: [```pre-commit/action```](https://github.com/marketplace/actions/pre-commita)

**Example usage**: https://github.com/ACCESS-NRI/intake-dataframe-catalog/blob/main/.github/workflows/ci.yml#L11

### Setting up a conda environment

**Action**: [```conda-incubator/setup-miniconda```](https://github.com/marketplace/actions/setup-miniconda)

**Example usage**: https://github.com/ACCESS-NRI/intake-dataframe-catalog/blob/main/.github/workflows/ci.yml#L25

### Uploading code coverage reports to CodeCov

**Action**: [```codecov/codecov-action```](https://github.com/marketplace/actions/codecov)

**Example usage**: https://github.com/ACCESS-NRI/intake-dataframe-catalog/blob/main/.github/workflows/ci.yml#53

### Publishing a Python package to PyPI

**Action**: [pypa/gh-action-pypi-publish](https://github.com/pypa/gh-action-pypi-publish)

**Example usage**: https://github.com/ACCESS-NRI/intake-dataframe-catalog/blob/main/.github/workflows/cd.yml#L30

**Note**: The example above uses PyPI "Trusted Publishing". See [here](https://docs.pypi.org/trusted-publishers/) for documentation on how to add a trusted publisher to a PyPI project.

### Publishing a Python package to conda

**Action**: [```uibcdf/action-build-and-upload-conda-packages```](https://github.com/marketplace/actions/build-and-upload-conda-packages)

**Example usage**: https://github.com/ACCESS-NRI/intake-dataframe-catalog/blob/main/.github/workflows/cd.yml#L56

**Note** For the example usage above to work, an owner of both the GitHub repo and the `accessnri` Anaconda organization must add a token to the repo Secrets called "ANACONDA_TOKEN". Generate the token by logging into Anaconda.org, switching to the `accessnri` account and going to "Settings" -> "Access". Call your new token something like "mypackagename publish", allow read and write access, and set the expiration date to some time in the distant future (e.g. 5 years). Then add this token to your GitHub repo under "Settings" -> "Secrets and variables" -> "Actions" -> "New repository secret". Call the new Secret "ANACONDA_TOKEN".