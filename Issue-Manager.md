Manage the Bartholomew Smith features related to Issues, which are:
- [Automatically create issues from tasklist](#automatically-create-issues-from-tasklist)


### Automatically create issues from tasklist
Automatically create issues from a tasklist in a Github Issue body. 
Exemple:
```markdown
- [ ] Task 1
- [ ] Task 2
- [ ] Task 3
```
Will create the issues "Task 1", "Task 2" and "Task 3" in the same repository.
To create issues in another repository you can do:
```markdown
- [ ] repository_name - Will create an issue with the same title of the issue with this task list in the repository 
"repository_name"
- [ ] [repository_name] Task title - Will create an issue with the title "Task tile" in the repository 
"repository_name" 
```
The `repository_name` also can be `owner/repository_name`

For more information about task lists see [About task lists](
https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/about-task-lists)
---

---------------------------------------------
- Update issues when checked/unchecked, opening or closing the related issue.
- Close the issue with the tasklist when all the issues in the tasklist are closed.
- Closes all the issues in the tasklist if the issue is closed.

## Configuration file
In the `.bartholomew.yaml` configuration file you can disable the Issue Manager
```yaml
issue_manager: 
  enabled: false
```
## Next features
- Automatically add issues to a project
