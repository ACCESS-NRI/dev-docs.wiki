# Git

## Repository creation and naming
In the first instance, all repositories should be created using the ACCESS-NRI [General Repository Template](https://github.com/ACCESS-NRI/template) which contains the correct software COPYRIGHT and LICENSE information.
Repositories should always have a `README.md` providing a description of the repo purpose, content and any useful links / references. The more detailed documentation that can be provided here the better.
### Naming
Repository names should have unique, all lower-case names with words separated by hyphen/dashes. Ideally repo names should be as semantic as possible. 
Examples: 
* `repo`
* `my-repo`
* `my-more-complex-repo`
## Branches
### Permanent branches
Permanent branches should contain two default branches:
* `main` (or `master` for legacy repositories)
  * Fully tested code ready for release
* `development`
  * For release-candidate code ready to be tested

### Adding features and creating feature branches
To add a new feature to an existing `development` branch, first create an [issue](https://docs.github.com/en/issues/tracking-your-work-with-issues/about-issues) to both describe the new feature and/or problem being solved, and generate a unique issue number for tracking. Feature branches should be as short-lived as possible and reference an issue directly (where possible). Issues should be closed when feature branches are merged or terminated.

### Naming
All feature branches should be named using the naming convention described above prefixed with a unique issue number.

`[issue number]-[short-name-separated-by-hyphens]`

Examples:
* `9-some-issue`
* `12-some-other-issue`

See [here](https://deepsource.io/blog/git-branch-naming-conventions/#1-use-issue-tracker-ids-in-branch-names).

# Github
All <i>direct</i> Github actions (e.g. repo creation, naming etc) follow the [Git style guide](https://github.com/ACCESS-NRI/dev-docs/wiki/Git-and-Github#git) above.
## Email Address
* Use the anu.edu.au email address for your commits.
* Enable 
## Pull Requests
### Reviewers
* Check that the Pull Request is actually "green-lit" for review before reviewing.
* The task of the reviewer is to review code, not to trigger the merge.
### Assignees
* The Assignee is responsible for triggering the merge.

## Issues
### Guidelines for creating issues

1. **Be clear and concise**: Explain the problem or issue in as few words as possible. Be specific and provide all relevant details.
2. **Short and descriptive title**: The title is the most visible part of your issue, you want it short and to the point.
3. **Provide context:** Explain why the problem is important and how it affects you or others. Provide any relevant background information that will help others understand the issue.
4. **Provide a way to reproduce the issue:** Clearly outline the steps needed to reproduce the issue, and provide any relevant logs or error messages. Ideally include a [Minimal Complete Verifiable Example (MCVE)](http://matthewrocklin.com/blog/work/2018/02/28/minimal-bug-reports).
5. **Include relevant files or code:** If the issue is related to a specific file or piece of code, include it in the issue description.
6. **Provide a desired outcome:** Explain what you expect to happen when the issue is resolved.
7. **Use proper grammar and spelling:** Poor grammar and spelling can make it difficult for others to understand your issue, so be sure to proofread your message before submitting it.
8. **Be respectful:** Treat others as you would like to be treated. Be respectful and polite in your interactions with others, even if you are frustrated or upset.
9. **Use relevant labels:** Use relevant labels to help others quickly identify the type of issue you are reporting.
10. **Provide updates:** Keep the issue updated as you continue to work on it, and provide any additional information that may be helpful to others.

By following these guidelines, you can help ensure that your GitHub issue is clear, concise, and easy for others to understand and work on.

### Anti-patterns

I don't want to issue-shame anyone, but empty issues are an anti-pattern. If you have time to create the issue, you can spend a minute putting in some descriptive text in the body of the issue. Not only is it good practice, an empty issue sends a message, and it isn't a good one.

It is my opinion that pull requests should always be associated with an issue. The issue is where you outline the problem, discuss approaches and background. The pull request is where the codebase is updated to fix the related issue, including detailed code review. I am happy to include this as a guideline, just not sure where to put it: might be more appropriate in the pull requests section.
