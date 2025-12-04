# Git Ops

> Dans la mesure où on travaille maintenant tous dans le même monorepo, il est d'autant plus important que tout le monde soit à l'aise avec le workflow et les opérations git nécessaires à la gestion d'un historique cohérent, en particulier :
> squash, rebase, commit --amend, consolider une PR en un seul commit, rebase depuis origin/dev ou une autre remote branch, etc...

## Git Rebase: rewriting history

The `git rebase` command will let you "rewrite" the git commit history.

It can be used in particular to:
- Combining multiple commits into one ("squash"),
- Updating a commit message ("reword"),
- Deleting a commit ("drop"),
- Re-ordering commits,
- Re-applying changes from a branch into another branch,

> [!CAUTION] 
> Rebasing is actually modifying the git history, it should only be used on a feature branch, never on a common branch (`dev`, `main`, etc...)

### "Squashing" commits into other commits

Use `git rebase -i HEAD~3` to interactively rebase the last 3 commits on the current branch.

From there, you can select "squash" or "fixup" for the commits you want to combine with the previous commits (you can chain multiple).

```diff
pick 1a05561 # WIP1: update README
- pick 9d035ec # WIP2: update README
+ squash 9d035ec # WIP2: update README
- pick 2d8c55d # WIP3: update README
+ fixup 2d8c55d # WIP3: update README

# Rebase 2ec1adf..2d8c55d onto 2ec1adf (3 commands)
#
# Commands:
# p, pick <commit> = use commit
# r, reword <commit> = use commit, but edit the commit message
# e, edit <commit> = use commit, but stop for amending
# s, squash <commit> = use commit, but meld into previous commit
# f, fixup [-C | -c] <commit> = like "squash" but keep only the previous
#                    commit's log message, unless -C is used, in which case
#                    keep only this commit's message; -c is same as -C but
#                    opens the editor
# ...
# These lines can be re-ordered; they are executed from top to bottom.
#
# If you remove a line here THAT COMMIT WILL BE LOST.
#
# However, if you remove everything, the rebase will be aborted.
```

