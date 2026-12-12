# Chapter 071 — Use Git Version Control with EGit

EGit integrates Git into Eclipse. It can show repository status, stage changes, commit, branch, merge, and synchronize with remotes. Git tracks snapshots of files; it does not track every workspace layout preference. A repository may be inside the workspace or elsewhere and can contain one or more Eclipse projects.

A basic workflow is: inspect changes, stage intended files, write a descriptive commit message, commit locally, then push to a remote. A local commit is not automatically uploaded. Do not commit generated output, secrets, or machine-specific settings unless the project intentionally requires them.

## Worked examples

**Example 1 — See changed files.** Open Git Staging; unstaged edits appear in the Unstaged Changes list.

**Example 2 — Stage one file.** Move only `Main.java` to Staged Changes, leaving unrelated edits unstaged.

**Example 3 — Commit.** Enter a message such as `Add greeting output`, then Commit.

## Exercises with answers

1. Does Commit send changes to GitHub? **Answer:** No. It creates a local commit; Push sends it to a remote.
2. Why stage selected files instead of all changes? **Answer:** A commit should contain one coherent, reviewed change.

## Coding challenge — Make a clean commit

Change a greeting string, inspect the diff, stage only its source file, and commit with a meaningful message.

**Solution:** The staged diff shows only the greeting change; commit it as `Update greeting text`. Confirm the file leaves the unstaged list. Push only when the remote and branch are ready.

If Git Staging is unavailable, confirm EGit is installed and the project is inside a Git repository.

## References

- [EGit User Guide](https://help.eclipse.org/latest/topic/org.eclipse.egit.doc/help/EGit/User_Guide/Introduction.html)
