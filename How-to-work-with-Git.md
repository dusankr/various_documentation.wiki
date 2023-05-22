[Return to the main page](home.md)

# Table of Content

[[_TOC_]]

# Useful links:

- [Idaho University - nice, simple and **short** manual for personal work](https://uidaholib.github.io/get-git/)
- [LinkedIn GIT Course (free trial)](https://www.linkedin.com/learning/git-essential-training-the-basics-2019)
- [Introduction to Git with Scott Chacon of GitHub](https://www.youtube.com/watch?v=ZDR433b0HJY)
- [How to commit](https://herewecode.io/blog/a-beginners-guide-to-git-how-to-write-a-good-commit-message/)
- Jason Gochanour recommendation:
  * [Skim this page](https://rogerdudler.github.io/git-guide/)
  * [Beginner](https://www.youtube.com/watch?v=RGOj5yH7evk)
  * [Intermediate](https://www.youtube.com/watch?v=Uszj_k0DGsg)

# Git

Git is a distributed version control system that is used to track changes in code and collaborate with other developers. It was created by Linus Torvalds in 2005 and has since become the industry standard for version control.

## Pros

- **Distributed**: Git is a distributed version control system, which means that each user has a complete copy of the repository. This allows for easy collaboration between developers and the ability to work offline.
- **Branching and Merging**: Git makes it easy to create and manage branches, allowing for multiple developers to work on different features simultaneously. Merging changes from different branches is also straightforward with Git.
- **Fast**: Git is designed to be fast, even when dealing with large repositories or complex histories.
- **Open Source**: Git is open source, meaning that it is free to use and can be modified to suit your specific needs.

## Cons

- **Learning Curve**: Git can be difficult to learn at first, especially for developers who are new to version control. The command-line interface can also be intimidating for some users.
- **Complexity**: Git is a powerful tool that can be complex to use in certain situations, such as when dealing with merge conflicts or rewriting history.
- **Storage**: Because each user has a complete copy of the repository, storage can become an issue when dealing with very large repositories.

# Work with Git

There are several ways how to deal with repositories. User can work with Git from command line or
from IDE integration (PyCharm, Visual Studio, etc.) or some Git GUI client.

Repository can be created remotely in some service like GitHub, GitLab, etc. and cloned by Git
to local folder. Created locally at user's computer and then uploaded to remote repository.

Important note, following text is based on this [webpage](https://www.codementor.io/@mattgoldspink/git-cheatsheet-du1088tr0)

# How to create a repository

```
# create new repository in current directory
git init

# clone a remote repository
git clone [url]
# for example cloning the entire jquery repo locally
git clone https://github.com/jquery/jquery
```

## Branches and Tags

```
# List all existing branches with the latest commit comment 
git branch –av

# Switch your HEAD to branch
git checkout [branch]

# Create a new branch based on your current HEAD
git branch [new-branch]

# Create a new tracking branch based on a remote branch
git checkout --track [remote/branch]
# for example track the remote branch named feature-branch-foo
git checkout --track origin/feature-branch-foo

# Delete a local branch
git branch -d [branch]

# Tag the current commit
git tag [tag-name]
```

## Local changes

```
# List all new or modified files - showing which are to staged to be commited and which are not 
git status

# View changes between staged files and unstaged changes in files
git diff

# View changes between staged files and the latest committed version
git diff --cached
# only one file add the file name
git diff --cached [file]

# Add all current changes to the next commit
git add [file]

# Remove a file from the next commit
git rm [file]

# Add some changes in < file> to the next commit
# Watch these video's for a demo of the power of git add -p - http://johnkary.net/blog/git-add-p-the-most-powerful-git-feature-youre-not-using-yet/
git add -p [file]

# Commit all local changes in tracked  files
git commit –a
git commit -am "An inline  commit message"

# Commit previously staged changes
git commit
git commit -m "An inline commit message"

# Unstages the file, but preserve its contents

git reset [file]
```

## Commit history

```
# Show all commits, starting from the latest 
git log 

# Show changes over time for a specific file 
git log -p [file]

# Show who changed each line in a file, when it was changed and the commit id
git blame -c [file]
```

## Update and Publish

```
# List all remotes 
git remote -v

# Add a new remote at [url] with the given local name
git remote add [localname] [url]

# Download all changes from a remote, but don‘t integrate into them locally
git fetch [remote]

# Download all remote changes and merge them locally
git pull [remote] [branch]

# Publish local changes to a remote 
git push [remote] [branch]

# Delete a branch on the remote 
git branch -dr [remote/branch]

# Publish your tags to a remote
git push --tags
```

## Merge and Rebase

- good comparison of merge and rebase command for better understanding is on [jetbrains.com](https://www.jetbrains.com/help/pycharm/apply-changes-from-one-branch-to-another.html)

```
# Merge [branch] into your current HEAD 
git merge [branch]

# Rebase your current HEAD onto [branch]
git rebase [branch]

# Abort a rebase 
git rebase –abort

# Continue a rebase after resolving conflicts 
git rebase –continue

# Use your configured merge tool to solve conflicts 
git mergetool

# Use your editor to manually solve conflicts and (after resolving) mark as resolved 
git add <resolved- file>
git rm <resolved- file>
```


## Undo

```
# Discard all local changes and start working on the current branch from the last commit
git reset --hard HEAD

# Discard local changes to a specific file 
git checkout HEAD [file]

# Revert a commit by making a new commit which reverses the given [commit]
git revert [commit]

# Reset your current branch to a previous commit and discard all changes since then 
git reset --hard [commit]

# Reset your current branch to a previous commit and preserve all changes as unstaged changes 
git reset [commit]

#  Reset your current branch to a previous commit and preserve staged local changes 
git reset --keep [commit]
```

# Git UI Clients

- for a better visualisation of repository history, branches and many other features is possible to use UI clients.
- There are a lot of GUI available for all major OS. The list of most common is on Git [webpage](https://git-scm.com/downloads/guis)

<img src="figures/Sourcetree_example_01.PNG" alt= “” width="962" height="523">

# Common problems and their solution

- https://www.codementor.io/@citizen428/10-common-git-problems-fix-aajv0katd
- 

[Return to the main page](home.md)
