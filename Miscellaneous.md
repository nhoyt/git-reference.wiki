[Back to TOC](Home)

## `show` command

To view a file from a previous commit:

    git show REVISION:<path-to-file-in-repository>

Examples:

    git show HEAD^:<filename>    # show version of file from one commit back

    git show HEAD~4:<filename<   # show version of file from four commits back

REVISION could also be a SHA, tag name or branch name.

## `stash` command

Use the `stash` command when you want to save the current state of the working directory and the index, but want to go back to a clean working directory.

    git stash push

Calling `git stash` without any arguments is equivalent to `git stash push`

To remove a single stashed state from the stash list and, for example, apply the changes to a new branch, use:

    git stash pop

## Syncing a fork with upstream repository

First, create a remote that references the original repo from which
your fork was created:

    git remote add upstream <original-repo-url>

Fetch the branches and their respective commits from the `upstream`
repo:

    git fetch upstream

Checkout the local branch into which you want to merge the upstream changes:

    git checkout <local-branch-name>

Merge the changes from `upstream/<branch-name>`:

    git merge upstream/<branch-name>

If necessary, push the changes to the fork's `origin`:

    git push origin main

Lastly, you probably want to delete the 'upstream' remote:

    git remote remove upstream

## Using `git pull --rebase`

If you rewrite history, e.g., update `user.email` for commits,
when you pull in the updates, use `git pull --rebase`.

Stack Overflow: "You should use `git pull --rebase` when your
changes do not deserve a separate branch."

## What certain commands actually do

    git pull           =>  git fetch && git merge

    git pull --rebase  =>  git fetch && git rebase

    git remote update  =>  git fetch --all

    git remote prune   =>  git fetch --all --prune
