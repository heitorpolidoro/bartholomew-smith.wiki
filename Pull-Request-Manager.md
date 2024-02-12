Automatically creates a pull request with the repository's default branch as base
when a branch is created among other things.
Also it can copy the title and the body of an issue to use to create the pull request if:
- The branch starts with `issue-123` and there is an issue in the same repository with the number `123`
- - You can use multiples issues, like `issue-123-issue-321...`
- Enable the Pull Request auto merge feature, if is allowed in the repository. 
[Automatically merging a pull request](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/incorporating-changes-from-a-pull-request/automatically-merging-a-pull-request)

## Configuration file
In the `.bartholomew.yaml` configuration file you can disable the Pull Request Manager
```yaml
pull_request_manager: 
  enabled: false
```

Other configurations
```yaml
pull_request_manager:
  merge_method: SQUASH
```
| Configuration | values                                |
|---------------|---------------------------------------|
| merge_method  | `MERGE`, `REBASE`, `SQUASH` (default) |

## Next features
- Able to link with issues in another repo?
- Click Up integration
- Jira integration
