# Gitot - Godot Git Tool

**Gitot** is a Git workflow plugin with LFS support **intended for solo developers** who
want fast, reliable Git operations (stage/unstage, commit, stash/pop, fetch/push/pull), inline diff gutter,
full diff viewer, and issue tracker without leaving Godot 4.7+ editor.

It wraps your system `git` binary via `OS.execute()` in pure GDScript (no GDExtension, no `libgit2`). **If Git works from your terminal, it works from Gitot.**

> **Gitot is under active development by a [solo developer](https://ko-fi.com/sigkgames) and is not yet widely tested. Commit or back up your work before trying a new version.** (see [[Testing]])

## Start here
- [[Installation]]: requirements and setup
- [[Git Basics]]: the git commands behind each button
- [[Settings]]: every option explained
- [[Credentials and GitHub Token]]: SSH, credential helpers, PAT
- [[Troubleshooting]]: common problems and Known Limitations

## Features
- [[Commit and Sync]]
- [[Branches]]
- [[Stash Manager]]
- [[Diff Viewer and Gutter]]
- [[Git LFS]]
- [[Issues Tracker]]

## Contributing
- [[Architecture]]
- [[Testing]]
- [[Implementation Details]]
- [Sponsor the dev](https://ko-fi.com/sigkgames)

Links: [Godot Asset Store](https://store.godotengine.org/asset/sigk/gitot/) · [Changelog](../blob/main/CHANGELOG.md) · [Issues](../issues) · [Discussions](../discussions)
