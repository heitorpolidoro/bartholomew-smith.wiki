Manage the Bartholomew Smith features related to Pull Requests, which are:
- [Create the Pull Request](#create-pull-request)
- [Create the Pull Request with Issue information](#create-pull-request-with-issue-information)
- [Enable Auto-merge](#enable-auto-merge)
- [Auto Approve](#auto-approve)
- [Auto Update](#auto-update)
- [Configuration](#configuration)
---
### Create Pull Request
Automatically creates a pull request with the repository's default branch as base
when a branch is created using the branch name as title.
![Pull Request Created](create-pull-request.png)<br>
It is enabled by default, you can disable it in `.bartholomew-smith.yml` file
```yaml
pull_request_manager: 
  create_pull_request: false
```
---
### Create Pull Request with Issue Information
If the branch starts with `issue-` followed by an issue number of the same repository will copy the title and
the body of the issue also, marks that this Pull Request closes that issue.
![Pull Request Created With Issue Information](create-pull-request-with-issue.png)<br>
Also works with multiples issues, like `issue-123-issue-321...`
It is enabled by default, you can disable it in `.bartholomew-smith.yml` file
```yaml
pull_request_manager: 
  link_issue: false
```
---
### Enable Auto-merge
Enable the Pull Request auto merge feature. 
[Automatically merging a pull request](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/incorporating-changes-from-a-pull-request/automatically-merging-a-pull-request)
![Auto-merge Enabled](auto-merge-enabled.png)<br>
It is enabled by default and the default merge method is `SQUASH`, you can disable it or change the merge method in `.bartholomew-smith.yml` file
```yaml
pull_request_manager: 
  enable_auto_merge: false
  merge_method: REBASE
```
---
### Auto Approve (WiP)
You can set the ENV `AUTO_APPROVE_PAT` with the Personal Access Token to automatically approve
pull requests when the user who made the commit is the repository owner.
![Auto Approve](auto-approve.png)<br>
You can set a list of other users to enable the auto approve feature
```yaml
pull_request_manager:
  auto_approve_logins: [ImgBotApp] 
```
---
### Auto Update
Automatically updates Pull Requests
![Auto Update](auto-update.png)<br>
It is enabled by default, you can disable it in `.bartholomew-smith.yml` file
```yaml
pull_request_manager:
  auto_update: false 
```
---
You can disable all the features of Pull Request Manager in `.bartholomew-smith.yml` file
```yaml
pull_request_manager:
  enable: false 
```
---
### Configuration
| Configuration       | values                                |
|---------------------|---------------------------------------|
| enabled             | `true` (default), `false`             |
| create_pull_request | `true` (default), `false`             |
| link_issue          | `true`(default), `false`              |
| enable_automerge    | `true` (default), `false`             |
| merge_method        | `MERGE`, `REBASE`, `SQUASH` (default) |
| auto_approve_logins | list of github users to auto approve  |
| auto_update         | `true`(default), `false`              |

Configuration exemple:

```yaml
pull_request_manager:
  merge_method: MERGE
  link_issue: false
  auto_approve_logins: [ImgBotApp]
```
---
## Next features

- Able to link with issues in another repo?
- Click Up integration
- Jira integration
- Better Auto approve
