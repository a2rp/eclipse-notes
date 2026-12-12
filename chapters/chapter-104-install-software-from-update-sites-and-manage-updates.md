# Chapter 104 — Install Software from Update Sites and Manage Updates

An update site provides installable Eclipse features. Use only update sites from a trusted project or organization and verify that they support your Eclipse release. A feature may depend on other plug-ins, so installation can update several components at once. Read the change list before applying it.

Keep Eclipse and plug-ins updated according to your team's compatibility policy. Before a major update, back up important workspaces and note installed features. If an update causes a problem, use supported rollback or reinstall options; do not delete random files from the Eclipse installation directory.

## Worked examples

**Example 1 — Add update site.** Enter the approved repository location in Install New Software, wait for the catalog, and select only the required feature.

**Example 2 — Check updates.** Use the update command and review candidate versions and dependencies.

**Example 3 — Maintain a stable setup.** Record Eclipse and plug-in versions for a shared development environment.

## Exercises with answers

1. Why verify an update site's source? **Answer:** Installed features execute within Eclipse and can access project data.
2. What should be backed up before a major upgrade? **Answer:** Important workspace/project data and the list of installed tools/settings needed to restore the environment.

## Coding challenge — Plan a safe update

Write a five-step update plan for a development machine.

**Solution:** Record current versions; back up source/workspace; verify compatibility and trusted source; install a small update and restart; open a test project, build, and run tests before relying on the new environment.

Do not interrupt an installation midway. Let Eclipse finish and restart when prompted.

## References

- [Installing new software](https://help.eclipse.org/latest/topic/org.eclipse.platform.doc.user/tasks/tasks-124.htm)
