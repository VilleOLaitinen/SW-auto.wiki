## Version Control System Ways of Working

### Etiquette on branches:
Main branch is reserved for major ”feature ready” versions to be merged from the Release branch.
Each team member branches out from the main development branch. Individual tasks are completed within these branches, and in case of major features we create a dedicated branch for that feature to be merged back to individual development branch on completion.

These dedicated branches should also contain the Issue Key from Jira to keep track of what branch might be tied to a specific Jira issue.
When individual development branch has complete features, we will merge them back to the main Development branch.

_Low-level diagram of workflow between branches:_
![](https://i.imgur.com/hqFemGr.png)

### Etiquette on commits:
Commit messages should contain a clear, short message on what issue has been solved or what feature has successfully been implemented.
Commit message should also begin with a proper Jira Issue Key when appliable to keep track of which commits are linked to specific Jira issues.
Use common sense regarding on how often to commit, but general rule of thumb would be every time you manage to fix an issue or successfully implement a feature. Especially commit every time you solve a specific Jira issue so people can check out your commit after the linked Jira issue is updated.

### Etiquette on pull/merge requests:
Pull requests are to be done whenever person-specific development branch is finished working on the task assigned during Sprint planning, or when a bigger unplanned fix or feature has been completed. The responder should be your assigned teammate working on the same part of the project (front/backend) or if unavailable tag another person in the project Discord to let them know a review is needed.

All pending pull requests are to be solved before planning further steps on sprints at the latest.


