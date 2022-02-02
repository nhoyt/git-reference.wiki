[Back to TOC](Home)

## Adding a submodule

Assuming that the submodule will be located directly under the root folder of your working copy, issue the following commands:

    cd <my-repo>

    git submodule add <url> <submodule-name>

    git commit -am "Added submodule <submodule-name>"

    git diff --cached --submodule

## Cloning a repository that has submodules

These three commands:

    git clone <uri-of-repo-with-submodules>
    git submodule init
    git submodule update

are equivalent to this single command:

    git clone --recursive <uri-of-repo-with-submodules>

Important notes:

1. Be sure to use one of the above, either `git clone` followed by `git submodule init` and `git submodule update`, or `git clone --recursive`, to avoid subsequent problems with pushing changes to the submodule.

1. Once you have done one of the above, if you plan to make any changes to submodule files, be sure to `cd` into each submodule folder and checkout the `main` branch, e.g.,

    cd <submodule-name>
    git checkout main

Otherwise you will remain in a detached `HEAD` state and will not be able to commit or push changes.

## To make changes in your submodule

First check out a branch (usually `main`).

Important note: If you skip this step, the submodule will remain in a detached `HEAD` state.

    cd <submodule-name>
    git checkout main

Then `add`, `commit` and `push` changes to submodule remote.

Finally, `cd` out of the submodule folder to the parent repo working copy:

    cd ..

If you do a `git status` you will see that `<submodule-name>` has been modified. You can then `add`, `commit` and `push` those changes to the parent repo remote.

    git add <submodule-name>

    git commit -m "Updated ..."

    git push

## When ready to push commits in the main project

To check whether submodule commits have been pushed, use:

    git push --recurse-submodules=check

To push commits in the main project and all submodules

    git push --recurse-submodules=on-demand

## To initialize a submodule in a different working copy of the repository

When a submodule was added to your repository from elsewhere, and the changes were pushed to the upstream remote, use the following command:

    git submodule update --init <submodule-name>

## To pull the latest changes for all submodules and the main repo simultaneously

Use the following command from the parent repo:

    git pull origin <branch-name> --recurse-submodules

Assuming each submodule is tracking the `main` branch, you can add the following line in your `.gitmodules` file, in the section for the corresponding submodule:

  branch = main

and then use the shorter command (from the parent repo):

    git pull --recurse-submodules

## Updating submodules in your working copy

These three commands:

    cd <submodule-name>
    git fetch
    git merge origin/main

are equivalent to issuing the following command from the root folder of your working copy:

    git submodule update --remote <submodule-name>

The above command(s) will pull in any upstream changes.

## To remove a submodule

Use the following three commands:

    git submodule deinit <submodule-name>

    git rm <submodule-name>

    rm -rf .git/modules/<submodule-name>

## What certain submodule commands actually do

    git submodule update --remote <submodule-name>  =>
    cd <submodule-name> && git fetch && git merge origin/main
