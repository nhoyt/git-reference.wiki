[Back to TOC](https://github.com/nhoyt/git-reference/wiki)

## List tags

### All tags with first line of annotation

    git tag -n    # -n implies --list (-l)

### All tags that match `<reg-exp>` pattern

    git tag -l <reg-exp>

## Create a tag

### Create annotated tag for the latest commit

    git tag -a <tag-name> -m "<comment>"

### Create annotated tag for a previous commit

    git tag -a <tag-name> <commit-hash>

### Push tag to origin remote

    git push origin <tag-name>

### Push all tags to origin remote

    git push origin --tags

## Delete a tag

### Delete tag locally and on origin remote

    git tag --delete <tag-name>

    git push --delete origin <tag-name>
