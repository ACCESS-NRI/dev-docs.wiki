Projects should try to include continuous integration and deployment workflows for testing and release. Where possible, these should use [GitHub Actions](https://github.com/features/actions). Some recommended Actions and examples of their usage are given below.

# Checking out your repo

**Action**: [```actions/checkout```](https://github.com/marketplace/actions/checkout)

**Example usage**: https://github.com/ACCESS-NRI/intake-dataframe-catalog/blob/main/.github/workflows/ci.yml#L9

# Setting up Python

**Action** [```actions/setup-python```](https://github.com/marketplace/actions/setup-python)

**Example usage**: https://github.com/ACCESS-NRI/intake-dataframe-catalog/blob/main/.github/workflows/cd.yml#L16

# Customizable code linting/formatting

**Action**: [```pre-commit/action```](https://github.com/marketplace/actions/pre-commita)

**Example usage**: https://github.com/ACCESS-NRI/intake-dataframe-catalog/blob/main/.github/workflows/ci.yml#L11

# Setting up a conda environment

**Action**: [```conda-incubator/setup-miniconda```](https://github.com/marketplace/actions/setup-miniconda)

**Example usage**: https://github.com/ACCESS-NRI/intake-dataframe-catalog/blob/main/.github/workflows/ci.yml#L25

# Uploading code coverage reports to CodeCov

**Action**: [```codecov/codecov-action```](https://github.com/marketplace/actions/codecov)

**Example usage**: https://github.com/ACCESS-NRI/intake-dataframe-catalog/blob/main/.github/workflows/ci.yml#53

# Publishing a Python package to PyPI

**Action**: [pypa/gh-action-pypi-publish](https://github.com/pypa/gh-action-pypi-publish)

**Example usage**: https://github.com/ACCESS-NRI/intake-dataframe-catalog/blob/main/.github/workflows/cd.yml#L30

**Note**: For the example usage above to work, an owner of the GitHub repo must add a token to the repo Secrets called "PYPI_PASSWORD". Generate the token by logging into PyPI and going to "Account Settings" -> "API tokens" -> "Add API Token". Called this something like "mypackagename publish". Then add this token to your GitHub repo under "Settings" -> "Secrets and variables" -> "Actions" -> "New repository secret". Call the new Secret "PYPI_PASSWORD". **Note that this approach has been superseded by [trusted publishing](https://blog.trailofbits.com/2023/05/23/trusted-publishing-a-new-benchmark-for-packaging-security/)**

# Publishing a Python package to conda

**Action**: [```uibcdf/action-build-and-upload-conda-packages```](https://github.com/marketplace/actions/build-and-upload-conda-packages)

**Example usage**: https://github.com/ACCESS-NRI/intake-dataframe-catalog/blob/main/.github/workflows/cd.yml#L56

**Note** For the example usage above to work, an owner of both the GitHub repo and the `accessnri` Anaconda organization must add a token to the repo Secrets called "ANACONDA_TOKEN". Generate the token by logging into Anaconda.org, switching to the `accessnri` account and going to "Settings" -> "Access". Call your new token something like "mypackagename publish", allow read and write access, and set the expiration date to some time in the distant future (e.g. 5 years). Then add this token to your GitHub repo under "Settings" -> "Secrets and variables" -> "Actions" -> "New repository secret". Call the new Secret "ANACONDA_TOKEN".