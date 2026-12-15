# Git practice

This repository records practice with Git configuration, aliases, branching, merge
conflicts, rebasing, resets, squashing, and reflog inspection.

## Branches

- `develop` integrates the HTML page, image, stylesheet, calculator base class, and
  advanced-operation overloads.
- `otherOperation` contains the separate subtraction, division, multiplication, and
  square-root exercise, following the assignment's branch sequence.
- `feature/images`, `feature/styles`, `feature/images-rebase`, and
  `feature/styles-rebase` preserve both rounds of basic feature work.
- `advancedOperation` contains the staged overload commits before they were merged
  into `develop`.

## Configuration and aliases

The `task.assignment-scope` setting demonstrates system, global, and repository
precedence. Windows denied permission to change Git's machine-wide config, so the
system-level value was placed in `.git/gitconfig-system` and used as an isolated
system config for the exercise. The values were verified with:

```powershell
$env:GIT_CONFIG_SYSTEM = "$PWD\.git\gitconfig-system"
git config --show-origin --get-all task.assignment-scope
```

Repository aliases:

- `git st` — short branch-aware status
- `git lg` — decorated graph of all branches
- `git unstage` — restore a staged path to the working tree

Useful history checks include `git log --oneline`, `git log --graph --all`,
`git log --stat`, `git log -p -1`, and `git reflog`.
