# Background and Usage

This is a page for the creation of project-specific design decision documents for an enduring record of significant decisions made during throughout a given project. 

An example document is below:

| Name | Date | Context | Decision | Alternatives Considered |
|------|------|---------|----------|-------------------------|
| CI/CD Platform | 27/02/2025 | We need to pick a particular platform for CI/CD builds | Ended up picking GitHub Actions because it is tightly coupled to our development platform - GitHub! | Also considered CircleCI, since it was already used in some projects, but there was less knowledge in the team about it |


# Build-CI

## Build CI 2.0

| Name | Date | Context | Decision | Alternatives Considered |
|------|------|---------|----------|-------------------------|
| Don't Load and Find Compilers in Container | 06/03/2025 | For the runner image, we must do `spack load <compilers> && spack compiler find` in order to find upstream compilers every time we run the container. We were looking to find ways to do this at build time, or container start time, but the above commands are shell-specific and aren't propagated when attaching | Instead, extend `spack-config/spack-enable.bash` to run these | Attempted to have a long `CMD ". spack-enable && spack load ... && ...` but it exited prematurely |
| No schema for build-ci | 13/03/2025 | Is there anything that is a must-enforce for model component spack manifests? | Ended up going with sensible defaults via higher-level configuration scopes (but can be overridden by users) rather than a schema | Considered enforcing concretizer.unify:false and view:false via schema, but decided against it |
| Inject PR ref in spack manifests | 28/03/2025 | We needed a way to inject the PR version of the model component in the manifests without having to change the ref every commit | Change the manifest to a jinja template and fill in {{ pr }} on run. Also allows future data to be injected via a `inputs.spack-manifest-data-path` | Considered a more basic `sed` of a `__REF__` marker in the manifest, but was a bit sketchy |

# Build-CD

| Name | Date | Context | Decision | Alternatives Considered |
|------|------|---------|----------|-------------------------|