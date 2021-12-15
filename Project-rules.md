### Branch
- Based on branch `master`

#### Naming convention
**1. Feature**
Naming your branch with the following format:
``` ruby
feature/<tracking type>/<issue No>/<short decription>
```
To be more precise, the following examples are the most frequently used branch name:

| Tracking type | Description | Example |
| ----- | ----- | ----- |
| Task | Implement **new** screen, API,... | `feature/new/123/rebuild-docker-image` |
| Task | Modify or **revamp** exist screens, APIs,... | `feature/revamp/123/modify-data-type-on-table-x` |
| Bug | **fix** bugs | `feature/bugfix/123/user-cannot-login` |
| Refactor | **refactor** functions, class, screen | `feature/refactor/123/gem-definitions` |

**2. Hotfix**
For urgent bugs, please naming your branch in the format below:
``` ruby
hotfix/parentTaskNo/taskNo/short-info
```
Note: `parentTaskNo` is optional
### Pull Request
- **Title**: same as branch name or commit. Eg: Feature #1234 User migration
- **Description**: Write as concrete as possible for the reviewer (`N/A` for empty)
- Add `WIP` to the title of PR, which is currently under development (not ready for reviewing)
- At least **2 approvals** needed before merging into develop
- PR should contain: API docs (for API mode only), unit test and no linting errors detected
### Commit
- `Force-push` are **NOT** allowed.
- Fix comments, update code by creating a new commit.
- Using merge `develop` for out-date feature branches. `Rebase` is not allowed.

Please follow the [conventional commit](https://www.conventionalcommits.org/en/v1.0.0/) messages:
``` ruby
<type>[optional scope]: <description>
```
**Note:** add `!` in the commit message as notation for breaking changes. 
Examples:
- Feature: `feat: add new app basic migrations`
- Feature: `feat!: Upgrade Rails version`
- Fix bugs: `fix(login): can not dispatch token`
- Documentation: `docs: Add API doc for login`
- Refactor: `refactor: Re-structure app basic`

### For create Pull request
- Fork project
- `git remote add origin ${forked repo: git@github.com:oNguyenVanHuy/training_blog.git}`
- `git remote add sun ${sun repo: git@github.com:oDoVanNam/training_blog.git}`
- New branch checkout from `develop` (run `git pull sun develop` first)
- Push new branch to `origin`: `git push origin new_branch`
- Create PR compare origin/new_branch -> sun/develop