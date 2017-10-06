# Git Workflow
We apply **fork based workflow** for this project, which means all code contributors need to fork this repo first, and making change on their own **forked repo**.

## Pull Request
Once you've made some change and wanted to merge it into the **central repo**, you need to initiate an pull request from your forked repo (either master branch or your dev branch) to the central repo.

Github provides three kinds of pull request, which are:
* __Allow merge commits__ - Add all commits from the head branch to the base branch with a merge commit.
* __Allow squash merging__ - Combine all commits from the head branch into a single commit in the base branch.
* __*Allow rebase merging*__ - Add all commits from the head branch onto the base branch individually.

For this project, we are applying the last option. The main reason is to make the commit history more clean and tidy.