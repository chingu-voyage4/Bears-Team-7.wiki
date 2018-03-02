
## Project Structure

#### HTML
#### CSS
#### JavaScript
- Airbnb Javascript Style Guide

#### Stack
- VCS  - git & Github
- Project management - Github Projects
- Front end stack - VueJS
- Back end stack - (Not yet decided)
- Database - MongoDB

#### Git Workflow
1. Every feature and bug fix goes through 3 major steps. First an issue is filed, and then a team member will self assign the issue that makes sense to them
2. Then the team member can fork the most recent production ready code from ‘master’ branch to work on the new feature / bugfix into a new branch.
3. The name of the branch has a code to follow, for example if the task is to implement a feature that is proposed in issue #47, then the branch name would be “feature/47”.
4. Once the feature or bugfix is resolved, the code is checked for any linting errors, and pushed to it’s respective branch.
5. Then the member will create a PR to the dev branch for further review and testing.
6. Once merged into the dev branch, the member can start focusing on error handling, writing unit and snapshot tests etc.
7. Once that is done, another PR with passing tests and error handling from the same branch is sent to the ’dev’, at this point the feature is already well tested, and has most of the bugs fixed.
8. If this PR gets accepted in, the whole dev branch is pushed to staging where we’ll test this a bit more before sending to the production branch, master.

#### Branches
- dev
- staging
- master
- doc/feature/bugfix

#### Workflow diagram
https://coggle.it/diagram/Wo2UCRVlgwABAt8b/t/-

