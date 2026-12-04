# PROJECT ATLAS
## WEEK 2 — MONDAY: GIT AND GITHUB DEEP DIVE

### 1. Introduction to Git

Git is a distributed version control system used to track changes in files and coordinate work among developers.

It allows developers to:
- Track changes made to project files.
- Save different versions of their work.
- Return to previous versions when necessary.
- Work with other developers.
- Synchronise local repositories with remote repositories such as GitHub.

### 2. Understanding Git repositories

A Git repository is a project directory that Git tracks.

There are two important types:

**Local repository:** The repository stored on your computer. You can create files, stage changes and commit without an internet connection.

**Remote repository:** A repository hosted on another server, such as GitHub. It allows you to store and share your project online.

In Project Atlas, our working directory is:

`~/Atlas-Platform1`

Our GitHub remote is:

`https://github.com/Bethel04/Atlas-Platform.git`

### 3. Initialising a Git repository

For a new project, use:

```bash
git init
```

This initialises Git tracking in the current directory.

**Important:** We did not need to run `git init` during Monday's practical because Atlas-Platform1 was already a Git repository.

To enter an existing repository:

```bash
cd ~/Atlas-Platform1
```

### 4. Understanding the Git workflow

Git uses three important areas:

1. Working directory — where you create and modify files.
2. Staging area — where you prepare selected changes for a commit.
3. Local repository — where Git stores committed project history.

The general workflow is:

Working directory → Staging area → Local repository → Remote repository.

### 5. Checking repository status

Command:

```bash
git status
```

This displays the current state of the repository.

It helps identify:
- The current branch.
- Modified files.
- Untracked files.
- Staged changes.
- Whether the local branch is ahead of or behind its remote-tracking branch.

### 6. Understanding git add

The `git add` command stages changes for the next commit.

To stage one specific file:

```bash
git add filename
```

Example:

```bash
git add git-practice.md
```

To stage changes in the current directory and its subdirectories:

```bash
git add .
```

To force-add an ignored file:

```bash
git add -f filename
```

**Important:** `git add` can stage new files, modifications and deletions. It does not upload files to GitHub.

### 7. Understanding git commit

A commit records staged changes in the local repository's history.

Command:

```bash
git commit -m "Meaningful commit message"
```

Example from our practical:

```bash
git commit -m "Add Git Monday practice notes"
```

A meaningful commit message should clearly describe the change being introduced.

Our successful commit was identified by the shortened hash:

`f55535c`

The commit contained one new file with 17 inserted lines.

### 8. Understanding Git history

The `git log` command displays the repository's commit history.

To display the three most recent commits in a compact format:

```bash
git log --oneline -3
```

Explanation:
- `git log` — displays commit history.
- `--oneline` — displays each commit on one line.
- `-3` — limits the output to three commits.

We used this command to confirm that our new commit was saved locally.

### 9. Understanding .gitignore

A `.gitignore` file tells Git which untracked files or patterns to ignore.

It is commonly used for:
- `.env` files containing secrets.
- Temporary files.
- Log files.
- Cache directories.
- Dependency folders that should not be committed.

Example:

```gitignore
.env
*.log
__pycache__/
```

**Important:** Adding an already-tracked file to `.gitignore` does not automatically remove it from Git tracking.

If a secret has already been pushed to GitHub, adding it to `.gitignore` does not make the exposed secret safe. Rotate the affected credential.

### 10. Understanding git fetch and git pull

**git fetch**

```bash
git fetch
```

Downloads updates from the remote repository and updates remote-tracking information without automatically integrating those changes into your current branch.

Use it when you want to inspect incoming changes first.

**git pull**

```bash
git pull
```

Fetches remote updates and integrates them into your current branch.

The main difference:

- Fetch downloads updates for inspection.
- Pull downloads and integrates updates.

### 11. Understanding git push

The `git push` command sends local commits to a remote repository.

Command:

```bash
git push origin master
```

Explanation:
- `push` — sends local commits to the remote.
- `origin` — the name of our configured remote.
- `master` — the branch we are pushing.

Unlike `git add` and `git commit`, pushing requires network access.

### 12. Practical exercise: Creating and pushing a Markdown file

**Objective:** Practise checking changes, staging, committing, verifying history and pushing to GitHub.

#### Step 1: Enter the project directory

```bash
cd ~/Atlas-Platform1
```

#### Step 2: Create a Markdown file

```bash
nano git-practice.md
```

We created the following content:

```markdown
# Project Atlas

## Git and GitHub Monday Practical

Today I am practising:

1. Git repositories
2. Staging changes
3. Creating commits
4. Writing meaningful commit messages

## What I Have Learned

- Git tracks changes in files.
- `git add` moves changes into the staging area.
- `git commit` saves staged changes in the repository history.
- `.gitignore` tells Git which untracked files to ignore.
```

#### Step 3: Display the file

```bash
cat git-practice.md
```

The `cat` command displays the contents of a file.

#### Step 4: Check Git status

```bash
git status
```

Git identified `git-practice.md` as an untracked file.

#### Step 5: Stage the file

```bash
git add git-practice.md
```

We checked again:

```bash
git status
```

Git displayed the file under:

`Changes to be committed`

This confirmed that the file had entered the staging area.

#### Step 6: Commit the file

```bash
git commit -m "Add Git Monday practice notes"
```

The commit was successful.

Git reported:
- One file changed.
- Seventeen insertions.
- A new file created.
- A commit identifier of `f55535c`.

#### Step 7: Verify the commit

```bash
git log --oneline -3
```

This confirmed that our new commit appeared in local Git history.

#### Step 8: Check repository status

```bash
git status
```

Git reported that the local branch was ahead of `origin/master` by one commit.

This meant the commit existed locally but had not yet been pushed to GitHub.

#### Step 9: Push to GitHub

```bash
git push origin master
```

Our first attempt failed because the computer could not resolve GitHub's hostname. We retried when network access was available, and the push succeeded.

Git confirmed:

`master -> master`

#### Step 10: Final verification

```bash
git status
```

Our final output was:

```text
On branch master
Your branch is up to date with 'origin/master'.

nothing to commit, working tree clean
```

This confirmed that our local branch and GitHub's remote-tracking branch were synchronised and that no uncommitted changes remained.

### 13. Common Git commands learned

| Command | Purpose |
|---|---|
| `git init` | Initialise a new repository |
| `git status` | Check repository status |
| `git add filename` | Stage a specific file |
| `git add .` | Stage changes in current directory and subdirectories |
| `git add -f filename` | Force-add an ignored file |
| `git commit -m "message"` | Record staged changes |
| `git log --oneline -3` | Display the last three commits |
| `git fetch` | Download remote updates without integrating them |
| `git pull` | Fetch and integrate remote updates |
| `git push origin master` | Push local commits to the remote master branch |

### 14. Important lessons from Monday

1. Git commits are stored locally and do not require internet access.
2. GitHub receives local commits when we push them.
3. Staging and committing are two different operations.
4. A commit message should describe the change clearly.
5. `.gitignore` prevents specified untracked files from being added accidentally.
6. `git fetch` and `git pull` perform different functions.
7. A clean working tree does not automatically mean that the local branch is synchronised with GitHub.
8. Always verify the repository after important Git operations.

### 15. Assessment questions

1. What is Git?
2. What is the difference between a local and remote repository?
3. What is the purpose of `git status`?
4. Explain the difference between `git add` and `git commit`.
5. What is a staging area?
6. What is the purpose of `.gitignore`?
7. What happens when you commit without pushing?
8. Explain the difference between `git fetch` and `git pull`.
9. What does `git push origin master` do?
10. Why should we use meaningful commit messages?


**Monday practical result:** Successfully created `git-practice.md`, committed it locally and pushed it to the Atlas GitHub repository.

### Next lesson: Week 2 — Tuesday: Git Branching.

Topics: feature branches, switching branches, and resolving a deliberately created merge conflict.
