[Back to TOC](Home)

## Note: Relative commit references

* `HEAD` refers to the current commit.
* `HEAD~<n>` refers to the `nth` generation ancestor of `HEAD`, following only the first parents.
* `HEAD^` refers to first parent of `HEAD`, equiv. to `HEAD~1`.
* If `HEAD` has two parents as the result of a merge, `HEAD^2` refers to second parent of `HEAD`,
  while `HEAD~2` refers to the first parent of the first parent of `HEAD` (i.e., `HEAD^2`
  and `HEAD~2` point to different commits).
* If `HEAD` has only one parent, `HEAD~2` refers to the parent's parent, and is equiv. to `HEAD^2`.

## Diff multiple files

### Compare working copy files to current commit

    git diff

### Compare working copy files to already-staged files

    git diff --cached

### Compare working copy files to those on remote

    git diff <remote-name>[/<branch-name>]      # git diff origin/main

or more generally, if comparing to tracking branch

    git diff <remote-name>


### Compare current commit to its first parent

    git diff HEAD^

### Compare current commit to the first parent of its first parent

    git diff HEAD~2

### Compare current commit to two commits back, including merged commits

    git diff HEAD^2

### Compare two named branches

    git diff <branch-1>..<branch-2>

* Use `--name-only` option to only list file names and `--dirstat`
  option to only list directories.

## Diff a specific file

### Compare `<filename>` with version in `previous` commit

    git diff HEAD^ <filename>

### Compare `<filename>` with version in `named` commit

    git diff <commit-hash-or-tag> <filename>

### Compare `<filename>` that was renamed in `named` commit

    git diff <commit-hash-or-tag> -- <old-filename> <new-filename>

### Compare `<filename>` in current branch with version in another branch

    git diff ..<branch-name> <path/to/filename>

### Compare `<filename>` in two named branches

    git diff <branch-1>..<branch-2> <path/to/filename>

### Compare working copy of `<filename>` with version on remote

    git diff <remote-name>[/<branch-name>] -- <filename>      # git diff origin/main -- <filename>