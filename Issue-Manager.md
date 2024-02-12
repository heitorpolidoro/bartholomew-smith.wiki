The Issue Manager will:
- Automatically create issues from tasklist.
- Update issues when checked/unchecked, opening or closing the related issue.
- Close the issue with the tasklist when all the issues in the tasklist are closed.
- Closes all the issues in the tasklist if the issue is closed.

For more information about task lists see [About task lists](
https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/about-task-lists)

You can command to create issues in another repository, to do that just put the repository name in the tasklist.

Examples:
```markdown
- [ ] Task name - Will create an issue with the title "Task name" in the same repository
- [ ] repository_name - Will create an issue with the same title of this issue in the repository 
"repository_name"
- [ ] [repository_name] Task title - Will create an issue with the title "Task tile" in the repository 
"repository_name" 
```
The `repository_name` also can be `owner/repository_name`.

## Configuration file
In the `.bartholomew.yaml` configuration file you can disable the Issue Manager
```yaml
issue_manager: 
  enabled: false
```
## Next features
- Automatically add issues to a project
