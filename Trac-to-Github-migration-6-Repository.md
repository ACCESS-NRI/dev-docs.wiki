In order to migrate Trac to GitHub, you need to create a GitHub repository to host the GitHub issues.

In the case of migrating CABLE Trac to GitHub, the repository is https://github.com/CABLE-LSM/CABLE-Trac-archive, created from the https://github.com/orgs/CABLE-LSM/repositories page.

1. On the https://github.com/orgs/CABLE-LSM/repositories page, create the repository.
1. On the https://github.com/CABLE-LSM/CABLE-Trac-archive/settings/access page, click on the Add Teams button and add `CABLE-LSM/devs` with `Role: Write`.
1. You will also need to create a Personal Access Token for organizational repositories. At https://github.com/settings/tokens create a Personal Access Token with scopes: `admin:org, admin:public_key, admin:repo_hook, repo, user`. Some of these scopes are not strictly necessary.
