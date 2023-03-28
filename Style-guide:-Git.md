# Branches
## Structure
### Permanent branches
* `main` (or `master` for legacy repositories)
  * Fully tested code ready for release
* `development`
  * For release-candidate code ready to be tested

### Feature branches
Feature branches should be as short-lived as possible and reference an issue directly.

#### Naming

All feature branches should reference an issue.

`[issue number]-[short name separated by hyphens]`

Examples:
* `9-some-issue`
* `12-some-other-issue`

See [here](https://deepsource.io/blog/git-branch-naming-conventions/#1-use-issue-tracker-ids-in-branch-names).