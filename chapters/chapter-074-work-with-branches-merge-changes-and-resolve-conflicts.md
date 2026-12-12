# Chapter 074 — Work with Branches, Merge Changes, and Resolve Conflicts

A branch is a movable name for a line of commits. Create a feature branch to isolate work from the main line. Merge brings changes from another branch into the current branch. A conflict occurs when Git cannot automatically combine edits; Eclipse's merge editor shows competing versions.

Before merging, commit or stash your work and update the target branch. Resolve each conflict by creating the intended final content, remove conflict markers, save, and mark the file resolved. Then build and test before committing the merge.

## Worked examples

**Example 1 — Create feature branch.** Create `feature/greeting` from the current main branch and switch to it.

**Example 2 — Fast-forward/merge.** Merge the feature branch back after its commit is ready.

**Example 3 — Resolve a conflict.** Keep a greeting change from one branch and a punctuation change from another, combining them if both are desired.

## Exercises with answers

1. Should you resolve a conflict by always choosing “ours”? **Answer:** No. Choose or combine changes based on the intended behavior.
2. What follows conflict resolution? **Answer:** Save, inspect for markers, build, test, then complete the merge commit.

## Coding challenge — Merge two edits

Branch A changes message to `Hello`; branch B changes it to `Hello!`. Resolve to `Hello, Mina!` by adding the name.

**Solution:** Final code: `System.out.println("Hello, Mina!");`. Remove all conflict markers and run the class; expected output includes the name and punctuation.

Do not merge while important uncommitted edits are hidden in the working tree.

## References

- [EGit branches and merging](https://help.eclipse.org/latest/topic/org.eclipse.egit.doc/help/EGit/User_Guide/Tasks.html)
