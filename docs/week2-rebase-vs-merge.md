# Week 2: Git Merge vs Git Rebase

## 1. Introduction

Git Merge and Git Rebase are two ways of integrating changes from one branch into another.

Both help developers keep their branches updated, but they handle commit history differently.

## 2. Git Merge

Git Merge combines the histories of two branches.

It preserves the existing commits and can create a merge commit.

### Syntax

```bash
git switch feature-branch
git merge master
```

### Explanation

- `git switch feature-branch` switches to the feature branch.
- `git merge master` brings changes from master into the current feature branch.

### What I learned

Git Merge joins branch histories together without rewriting the existing commits.

## 3. Git Rebase

Git Rebase takes the commits from the current branch and replays them on top of another branch.

This creates a more linear commit history.

### Syntax

```bash
git switch feature-branch
git rebase master
```

### Explanation

- `git switch feature-branch` makes the feature branch the current branch.
- `git rebase master` replays the feature branch's commits on top of master.

### What I learned

Git Rebase changes the commit history of the current branch by creating new commit IDs for the replayed commits.

It does not rewrite the master branch.

## 4. Practical Exercise: Git Merge

I created a practice branch:

```bash
git switch -c pratice/rebase-merge
```

I created a login feature commit and merged the practice branch into master.

The merge produced a merge commit:

```text
17afd90 Merge branch 'pratice/rebase-merge'
```

This demonstrated how Git Merge joins branch histories.

## 5. Practical Exercise: Git Rebase

I created another practice branch:

```bash
git switch -c pratice/rebase-demo
```

I created a login feature file:

```bash
echo "Login feature: initial implementation" > login-demo.txt
git add login-demo.txt
git commit -m "Add login feature"
```

I switched to master:

```bash
git switch master
```

I created a project configuration file:

```bash
echo "Project configuration: updated" > config-demo.txt
git add config-demo.txt
git commit -m "update project configuration"
```

I returned to my practice branch:

```bash
git switch pratice/rebase-demo
```

I performed the rebase:

```bash
git rebase master
```

Git successfully rebased the branch.

### Verification

I checked the commit history:

```bash
git log --oneline --graph --all --decorate -10
```

The result showed:

```text
198b246 (HEAD -> pratice/rebase-demo) Add login feature
78ae984 (master) update project configuration
```

The original login feature commit ID was `b60d04e`. After rebasing, it became `198b246`.

This happened because Git replayed the login feature commit on top of a different parent commit.

My login feature work was preserved.

## 6. Differences Between Merge and Rebase

| Git Merge | Git Rebase |
|---|---|
| Joins branch histories | Replays commits |
| Can create a merge commit | Creates new commit IDs |
| Preserves existing commit history | Rewrites the current branch's commit history |
| Useful for shared branches | Useful for private feature branches |

## 7. Important Note About Pushing After Rebase

When a branch has already been pushed to GitHub and is later rebased locally, its commit IDs may change.

An ordinary `git push` may be rejected because the local and remote histories no longer match.

For a branch you own, after confirming it is safe to update the remote history, you can use:

```bash
git push --force-with-lease
```

This is safer than `git push --force`, but it must still be used carefully.

When working with shared branches, coordinate with teammates before rewriting history.

## 8. Key Lessons

1. Merge combines branch histories.
2. Rebase replays commits on top of another branch.
3. Rebase changes the commit IDs of replayed commits.
4. Rebase changes the current branch, not the target branch.
5. Merge is generally safer for shared branches.
6. Rebase is useful for maintaining a clean, linear history.

**Project:** Atlas

**Topic:** Git Merge vs Git Rebase
