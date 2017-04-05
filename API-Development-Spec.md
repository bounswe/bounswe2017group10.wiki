# API Development Spec
This page creates some practices & specifications for development of the API. From the usage of git to keep the code quality standard.

## Git
- Github shall be used for keeping API code.
- Commit messages shall start with a capital letter, do not contain dot at the end and be in imperative format https://chris.beams.io/posts/git-commit/ (Ex: "Optimise cultural heritage sorting with merge-sort").
- There shall be 2 main branches in the projects: `master` and `develop`.
  - `master` is the deploy branch. Whenever we do a push to this branch, new version of the application is deployed.
  - `develop` is the pre-deploy branch. We first pull request into `develop` branch, and periodically merge `develop` to `master` branch for deployment.
- For every feature, an issue should be made with checkpoints to demonstrate current status of the task.
- Whenever someone starts to work on a feature, s/he should open a branch with format `<topic>/<feature>` and work on it seperately.
- Whenever someone decides that the work on that feature branch is completed, s/he shall open a pull-request to merge the feature branch into **develop** branch. S/he should assign pull request to her/himself and assign 1 to 3 reviewers to that pull request. Only after review is completed, assignee (the one who opened the pull request) merges it into develop.

## Code Standard
-- This part will be filled after team decides technology stack to use in the project.

## API Documentation
- [API Blueprint](https://apiblueprint.org/documentation/) should be used for documenting the API. ([A nice tool for writing previewing API blueprint](https://apiary.io/))
- API should be versioned as v1, v2, ... etc. Only after each breaking change, api version should be increased.
- API shall use the RESTful architecture, a nice tutorial about it can be found [here](https://www.tutorialspoint.com/restful/)