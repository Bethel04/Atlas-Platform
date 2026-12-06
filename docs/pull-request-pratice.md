# Atlas Pull Request Practice

## Purpose

This document records my practical exercise on GitHub Pull Requests.

## What I Learned

- A Pull Request allows proposed changes to be reviewed.
- The base branch is where changes will be merged.
- The compare branch contains the proposed changes.
- A Pull Request can be reviewed before merging.

## Project

Project Atlas


# PROJECT ATLAS
# WEEK 2 — WEDNESDAY: GITHUB PULL REQUESTS

## 1. Introduction

A Pull Request (PR) is a request to review proposed changes made on one branch before merging those changes into another branch.

Pull Requests are commonly used on GitHub to allow developers and team members to review code, discuss changes, identify errors and approve work before merging.

A developer can also create and review a Pull Request in their own repository.

## 2. Important Pull Request Concepts

### Base Branch
The base branch is the target branch that will receive the proposed changes.

Example: `master`

### Compare Branch
The compare branch is the source branch containing the proposed changes.

Example: `feature/practice-pull-request`

### Code Review
Code review is the process of examining proposed changes before merging them.

A reviewer checks whether the changes are correct, useful and free from unwanted modifications.

### Merge Pull Request
Merging a Pull Request integrates the changes from the compare branch into the selected base branch.

**Important:** GitHub merges into whichever branch is selected as the base branch, not necessarily `master`.

## 3. How a Pull Request Works

1. Create a feature branch.
2. Make changes on the feature branch.
3. Stage and commit the changes.
4. Push the feature branch to GitHub.
5. Open a Pull Request.
6. Select the base branch and compare branch.
7. Review the proposed changes.
8. Merge the Pull Request after the changes are approved or confirmed.
9. Update the local base branch using `git pull`.

## 4. Practical Exercise — Project Atlas

### Step 1: Navigate to the Project Repository

```bash
cd /home/bethel/Atlas-Platform1
```

This moves into the Project Atlas repository.

### Step 2: Check Repository Status

```bash
git status
```

This checks the current branch and whether there are uncommitted changes.

### Step 3: Create a Feature Branch

```bash
git switch -c feature/practice-pull-request
```

This creates a new branch and automatically switches to it.

### Step 4: Create Documentation

Create a Markdown file:

```bash
nano docs/pull-request-practice.md
```

The file records the practical exercise and what was learned about Pull Requests.

### Step 5: Stage the Documentation

```bash
git add docs/pull-request-practice.md
```

This stages the new file for committing.

### Step 6: Commit the Changes

```bash
git commit -m "add pull request practice documentation"
```

This saves the staged changes in the local Git repository.

### Step 7: Push the Feature Branch

```bash
git push -u origin feature/practice-pull-request
```

This uploads the feature branch to GitHub.

The `-u` option establishes an upstream tracking relationship between the local branch and its remote counterpart.

### Step 8: Create a Pull Request on GitHub

On GitHub:

- Open the Project Atlas repository.
- Select the Pull Requests section.
- Click New Pull Request.
- Select `master` as the base branch.
- Select `feature/practice-pull-request` as the compare branch.
- Enter a suitable title and description.
- Review the proposed changes.
- Create the Pull Request.

### Step 9: Review and Merge

After reviewing the proposed changes and confirming that everything is correct:

- Click Merge pull request.
- Confirm the merge.

GitHub successfully merged Pull Request #3 into `master`.

### Step 10: Update the Local Master Branch

First, switch to the local master branch:

```bash
git switch master
```

Then retrieve the merged changes from GitHub:

```bash
git pull origin master
```

This fetches the latest changes from the remote master branch and integrates them into the current local master branch.

### Step 11: Verify the Result

```bash
git status
```

Expected result:

```text
On branch master
Your branch is up to date with 'origin/master'.

nothing to commit, working tree clean
```

This confirms that the local master branch is up to date and there are no uncommitted changes.

## 5. Understanding Git Merge and Git Pull

### Git Merge

```bash
git merge master
```

If you are currently on `feature/login`, this command takes changes from your local `master` branch and merges them into `feature/login`.

- Source: `master`
- Target: `feature/login`

### Git Pull

```bash
git pull origin master
```

If you are currently on `feature/login`, this command fetches changes from GitHub's master branch and integrates them into your current local `feature/login` branch.

- Source: `origin/master`
- Target: `feature/login`

**Remember:** Git merge uses the specified local branch as its source, while Git pull fetches from a specified remote branch and integrates into the current branch.

## 6. What I Learned

- A Pull Request allows proposed changes to be reviewed before merging.
- Pull Requests are commonly used in collaborative software development.
- Developers can create Pull Requests in their own repositories.
- The base branch is the target branch.
- The compare branch contains the proposed changes.
- A Pull Request can be reviewed before merging.
- Merging a Pull Request integrates changes into the selected base branch.
- GitHub's remote master and my local master are separate until I retrieve updates.
- `git pull origin master` updates whichever local branch is currently checked out.

## 7. Practical Assessment

I successfully:

- Created a feature branch.
- Created and committed Pull Request documentation.
- Pushed the feature branch to GitHub.
- Created Pull Request #3.
- Selected master as the base branch.
- Selected feature/practice-pull-request as the compare branch.
- Reviewed the proposed changes.
- Successfully merged the Pull Request.
- Pulled the merged changes into my local master branch.
- Verified that my working tree was clean.

## 8. Conclusion

This practical exercise helped me understand how GitHub Pull Requests work, how developers review proposed changes and how changes are merged into a target branch.

I also learned the difference between GitHub's remote repository and my local repository and how to synchronise them using Git commands.

**Project:** Atlas  
**Curriculum:** Week 2 — Wednesday  
**Topic:** GitHub Pull Requests
