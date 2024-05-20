Manage the Bartholomew Smith features related to Issues, which are:

- [Automatically create issues from tasklist](#automatically-create-issues-from-tasklist)
- [Automatically close parent issue when all children issues are closed](#automatically-close-parent-issue-when-all-children-issues-are-closed)
- [Automatically close all children issues when parent issue are closed](#automatically-close-all-children-issues-when-parent-issue-are-closed)
- [Automatically close/reopen issue when click in the checkbox](#automatically-closereopen-issue-when-click-in-the-checkbox)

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

The `repository_name` also can be `owner/repository_name`<br>
![Create issues from tasklist](create-issues-from-tasklist.png)<br>
For more information about task lists see [About task lists](
https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/about-task-lists)
It is enabled by default, you can disable it in `.bartholomew-smith.yml` file

```yaml
issue_manager: 
  create_issues_from_tasklist: false
```

---

### Automatically close parent issue when all children issues are closed

When all children issues are closed<br>
![Close parent issue when all children issues are closed](close-parent-issue-when-all-children-issues-are-closed.png)<br>
It is enabled by default, you can disable it in `.bartholomew-smith.yml` file

```yaml
issue_manager: 
  close_parent: false
```

---

### Automatically close all children issues when parent issue are closed

When close the parent issue, close all children issues<br>
![Close all children issues when parent issue are closed](automatically-close-all-children-issues-when-parent-issue-are-closed.png)<br>
It is enabled by default, you can disable it in `.bartholomew-smith.yml` file

```yaml
issue_manager: 
  close_subtasks: false
```

---

### Automatically close/reopen issue when click in the checkbox

When check/uncheck the issue checkbox in the parent issue task list close/reopen that issue.
It is enabled by default, you can disable it in `.bartholomew-smith.yml` file<br>
![Close/Reopen issue when click in the checkbox](close_reopen-issue-when-click-in-the-checkbox.png)<br>

```yaml
issue_manager: 
  handle_checkbox false
```
---
You can disable all the features of Issue Manager in `.bartholomew-smith.yml` file
```yaml
issue_manager:
  enable: false 
```
---
### Configuration

| Configuration               | values                    |
|-----------------------------|---------------------------|
| enabled                     | `true` (default), `false` |
| handle_tasklist             | `true` (default), `false` |
| create_issues_from_tasklist | `true` (default), `false` |
| close_subtasks              | `true` (default), `false` |
| close_parent                | `true` (default), `false` |
| handle_checkbox             | `true` (default), `false` |


---

## Next features

- Automatically add issues to a project
