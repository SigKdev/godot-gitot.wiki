# Commit and Sync

## Stage and commit
- Stage / unstage files one by one, by multi-selection (**Enter**) or in bulk (**Stage All / Unstage All**).
- Status colors and icons per file. Conflicted files and oversized files get a warning icon.
- Multiline commit messages. Files with accented or non-Latin names (`Lumière.mp3`) work.
- While a write runs, **Commit** shows "Working..." and the stage buttons are disabled. Message and Amend are cleared only on success.

## Amend
Toggle **Amend** to run `commit --amend` (a blank message keeps the old one via `--no-edit`). If the commit is already pushed (ahead count says so), a confirmation dialog blocks the amend first.

## Push and Pull
Push runs `git push -u origin HEAD`. The Push tooltip always states what it will do right now. Before pushing, Gitot decides from the ahead/behind counts (no git call):

| State | Action |
|---|---|
| In sync / ahead / no upstream yet | Normal push |
| **Diverged** | Confirmation dialog with the counts, then `--force-with-lease` |
| **Only behind** | Refused: "Pull first" (a forced push would rewind origin) |

`confirm_push` in [[Settings]] adds a confirmation to every push. Cancelling any dialog changes nothing and logs a message.

Results name the branch and repo (`Commits pushed to 'owner/repo' on branch 'dev'.`; a forced push says so). On failure you get the error, git's raw message and a **Hint** line with the common fail causes. Credentials: see [[Credentials and GitHub Token]].

## Tag versioning
Push with or without an annotated tag. Settings can auto-fill the tag name from the project **Version** (with an automatic `v` prefix) and the tag message from the commit message. The tag name is validated *before* the tag is created, so an unpushable tag is never made.

## Large-File Guard
Staging a file above `large_file_mb` (default 50 MB, `0` disables) is blocked and flagged. LFS-tracked files are exempt when LFS is ready, and a flagged file gets a one-click **Track with LFS** button. See [[Git LFS]].

## Repo status line
One line: `owner/repo · branch (local/remote) · ↑ahead ↓behind`. Detached HEAD is shown in red.
