# Installation

1. Copy `addons/gitot/` into your project's `addons/` folder.
2. Enable **Gitot** in **Project → Project Settings → Plugins**.

Gitot is independent of Godot's built-in Version Control integration (Editor Settings → Version Control): nothing to configure there.

## Requirements

| Requirement | Needed for |
|---|---|
| Godot 4.7+ | Everything |
| `git` 2.23+ on your system `PATH` | Everything (Gitot disables itself with an error if missing). 2.32+ for the precise refresh after Stash Pop. |
| `git-lfs` (recommended) | The **Gitot LFS** panel only |
| GitHub Personal Access Token | The **Issues Tracker** only (see [[Credentials and GitHub Token]]) |

## First check
Before using sync features, make sure `git push` and `git pull` work from a terminal. Gitot uses the same credentials.

## Uninstalling
Click **Clear Token** in the Issues panel first. The token is stored in plaintext and cannot be cleared automatically on disable.
