# Chapter 108 — Back Up, Restore, and Migrate Workspaces

A workspace backup protects project files and IDE settings, but Git should remain the primary source-history mechanism. Close Eclipse before copying workspace data so metadata is not changing during the backup. For projects outside the workspace, back them up separately. Confirm that your backup can be opened or restored before relying on it.

To migrate, install a compatible Eclipse build, create or select a new workspace, import projects from their source locations, and restore only settings that are needed. Do not copy old `.metadata` into a newer setup without understanding compatibility; importing projects is often safer.

## Worked examples

**Example 1 — Back up source.** Commit/push Git repositories and copy any untracked work separately.

**Example 2 — Back up workspace settings.** Close Eclipse, copy the workspace to a safe location, and label the date/version.

**Example 3 — Restore one project.** Clone or copy its repository, then import using its build system instead of restoring the entire IDE state.

## Exercises with answers

1. Should you copy an open workspace while Eclipse is running? **Answer:** Prefer closing Eclipse first so workspace state is stable.
2. Does a Git commit back up untracked files? **Answer:** No. Check status and include important untracked files or back them up separately.

## Coding challenge — Restore test

Create a small project, commit it, back up the workspace while Eclipse is closed, then open the project in a fresh workspace.

**Solution:** Import from the repository or project directory, refresh its build model, and run the application/tests. Verify source and dependencies work without relying on the old workspace metadata.

Never store a single backup beside the only copy of the project; use a separate location and verify recovery.

## References

- [Workspace concepts](https://help.eclipse.org/latest/topic/org.eclipse.platform.doc.user/concepts/concepts-5.htm)
