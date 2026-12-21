# Git

## Rebase a branch after its parent was squash merged

```sh
git fetch
git rebase --onto origin/main <parent-branch-or-commit> [<child-branch>]
```

`<parent-branch-or-commit>` is either:
- the local parent branch, as used for the PR
- the last commit included in the PR (required if you continued on the same branch)

`[<child-branch>]` is only needed if you're not already on it.

If already pushed: `git push --force-with-lease`

## Undo last commit (keep changes staged)

```sh
git reset --soft HEAD~1
```

## Add a missed file to the last commit

```sh
git add <file>
git commit --amend --no-edit
```

## Rename local branch

```sh
git branch -m new-name
```

## Check for whitespace issues

Find trailing whitespace and other whitespace errors.

```sh
git diff --check          # Unstaged whitespace
git diff --cached --check # Staged whitespace

git config --global alias.branch-check "diff --check origin/main...HEAD"
git branch-check          # Committed branch changes
```

## Duplicate filenames with different casing (Windows)

Remove the duplicate with the wrong casing, then stage the correct file if needed:

```sh
git ls-files ":(icase)*myfile*"
git -c core.ignorecase=false rm --cached -- Myfile
git -c core.ignorecase=false add -- MyFile
```

If unable to switch or pull, **save work first**:

```sh
git switch --discard-changes main
git fetch origin
git reset --hard origin/main
```

The reset also discards local commits on `main`. Create a new branch from updated `main`, then merge or cherry-pick your work.
