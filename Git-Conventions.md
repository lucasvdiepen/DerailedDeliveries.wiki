## Branches

Always create a new branch when working on a new feature or fix.

Branch names are always formatted the following: `prefix/branch-name`.

Never use capital letters in branch names.

### Prefixes
| Prefix | Description |
| ----------- | ----------- |
| feature | Used when making new features |
| fix | Used when fixing bugs |
| hotfix | Used when just editing a few values |
| test | Used when testing. This branch will not be merged |

## Pull requests

Always choose the `develop` branch as the target branch.

### Draft

We use draft pull requests for when you want feedback on your work but the branch is not ready for merging.

If you marked your pull request ready for review but you've changed your mind, please convert the pull request back to draft.

### Ready

When a pull request is ready for review and not on draft, it will be merged when possible.

Note: When a pull request is merged the branch will be deleted, so create a new branch from develop if you want to continue working.

## Agreements

List of agreements:
* We work on seperate branches and make pull requests for every feature or fix.
* The dev lead checks on all conventions in general and on script logic before it is merged.
* The art lead checks if all art follows the styleguide before it is merged.
* The art lead checks if all assets follow the asset naming convention before it is merged.
* The feature or fix should be tested by the pull request author and someone else before it is merged.
* The latest version of the develop branch should be merged in the feature or fix branch before it is merged.