# Chapter 073 — Stage, Commit, and Review Changes

Staging selects the exact changes for the next Git commit. Eclipse's Git Staging view separates unstaged and staged files and can show line-level diffs. Review the staged diff, write a message that describes the change, then commit. Keep commits focused so they are easier to understand and revert.

A file may contain both desired and unrelated edits. Stage only intended files or use the diff editor to stage selected lines when supported. Before committing, check for secrets, generated files, accidental formatting, and unresolved conflict markers.

## Worked examples

**Example 1 — Stage a source change.** Move `Calculator.java` to Staged Changes and review additions/removals.

**Example 2 — Leave README unstaged.** If the README edit is unrelated, keep it out of the calculator commit.

**Example 3 — Amend carefully.** Amend only when you intend to replace the last local commit and understand whether it has already been shared.

## Exercises with answers

1. What is the staging area for? **Answer:** It defines the snapshot included in the next commit.
2. What makes a good commit message? **Answer:** It briefly describes the specific change, such as `Handle empty input in parser`.

## Coding challenge — Stage a focused change

Edit `Calculator.add` and an unrelated note file. Commit only the Java change.

**Solution:** Stage `Calculator.java` alone, verify the staged diff excludes the note file, and commit `Add calculator addition method`. The note remains unstaged for a separate change.

A green clean status means no uncommitted changes; it does not mean the code passed tests. Run the project's checks before sharing.

## References

- [EGit staging and committing](https://help.eclipse.org/latest/topic/org.eclipse.egit.doc/help/EGit/User_Guide/Tasks.html)
