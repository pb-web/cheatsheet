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
