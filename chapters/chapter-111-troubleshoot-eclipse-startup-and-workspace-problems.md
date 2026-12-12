# Chapter 111 — Troubleshoot Eclipse Startup and Workspace Problems

When Eclipse will not start or a workspace fails to load, identify whether the issue is the IDE installation, Java runtime, workspace metadata, plug-in, or project. Read the error message and logs first. Try a new empty workspace to see whether the original workspace is the source of the problem. Keep project source safe during troubleshooting.

Check that Eclipse can use a supported Java runtime, that disk space is available, and that the workspace path is writable. If a workspace opens after a plug-in change, inspect installation details and Error Log. Avoid deleting `.metadata` as a first response; it can remove workspace settings and indexes.

## Worked examples

**Example 1 — Test a fresh workspace.** Start Eclipse with a new workspace path. If it opens, the original workspace may contain the problem.

**Example 2 — Verify runtime.** Check the Eclipse launch runtime requirement and installed Java path.

**Example 3 — Protect source.** Confirm project folders and Git repositories are backed up before attempting workspace repair.

## Exercises with answers

1. What does a successful fresh workspace test suggest? **Answer:** The installation can start, so the problem may be tied to the old workspace or its plug-ins/settings.
2. Should you immediately delete the workspace? **Answer:** No. Identify and back up project files first.

## Coding challenge — Isolate a startup failure

Write a safe troubleshooting sequence for a workspace that hangs while loading.

**Solution:** Record the error; close Eclipse; verify Java/disk/permissions; start a fresh workspace; if it works, back up source and isolate recent plug-ins or project state; use logs and supported recovery. Restore projects by importing rather than deleting the old workspace.

Do not run cleanup commands that recursively remove workspace folders unless you have verified the exact target and a backup.

## References

- [Eclipse troubleshooting](https://help.eclipse.org/latest/topic/org.eclipse.platform.doc.user/tasks/tasks-129.htm)
