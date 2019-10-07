## Overview
The project vcs is git, and in order to maintain a clean repository, have uniform naming and other policies there should be a standard to approach common tasks, e.g. branching, merging, etc.
## Branching Strategy
The project follows trunc + short lived feature branches approach. The main branch is `master`, feature branches are derived from the `master` branch and merged back via pull request. The release happens on the `master branch`.
More details on trunk based approach may be found [here](https://trunkbaseddevelopment.com/).
## General Policies
* merging to `master` happens only via pull requests at github, direct merging to `master` branch is prohibited
* when deriving new branch from master, always make sure you have an up-to-date local copy of the `master` branch, see `git pull` command
* each commit must have meaningfull and descriptive message 
## Branch Naming
Branches categorized by issue type: feature, bugfix. Concrete branch name should starts with issue category name followed by slash, issue identifie, hyphen, and issue name. For example:
```
feature/ISS-111-my-good-feature
bugfix/ISS-222-my-glorious-bugfix
```
## Commit Messages
Each commit must have meaningfull and descriptive message. The message must starts with issue identifier followed by a colon, whitespace, and finally the commit message itself. For example:
```
ISS-111: added email validation for user service
ISS-222: fixed NPE on saving event entity
```
## Merging Strategy
There are several merging strategies out htere. This project follows squash before merge merging strategy. This means that each branch must be squashed into a single commit before merge to `master`. This can be done either manually once the PR is approved and no further changes is expected on the branch, or via github feature (on a PR page, choose merge type squash).

An easy way to squash commits manually is:
1. find out the has of the commit which you derived your branch from (for eaxmple using `git log` command)
2. perform soft reset to that commit: `git reset --soft <commit_hash>`
3. now all of the changes made on your branch will become an unstashed changes. Stash and commit them using `git add .` and `git commit -m "<commit message>"`
4. force push the changes in your branch to the remote: `git push -u origin <your_branch_name> --force`

**WARNING! Never ever do a force push for `master` branch! Just don't.**

