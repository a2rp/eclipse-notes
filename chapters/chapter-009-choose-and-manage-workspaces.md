# Chapter 009 — Choose and Manage Workspaces

A workspace is Eclipse's top-level working area. It holds workspace metadata and may also hold project directories. Projects can instead be stored elsewhere and imported into the workspace. Workspace settings such as perspectives and some preferences apply across projects; project settings can travel with the project when shared.

Use one workspace for related work when you want shared settings. Use separate workspaces when projects need very different configurations or when you want to isolate experiments. Switching workspaces starts a different Eclipse context; it does not automatically move project files.

## Worked examples

**Example 1 — Separate learning from work.** Use `eclipse-learning` for practice and `eclipse-work` for team repositories. This limits accidental changes across contexts.

**Example 2 — Import a project.** Use the relevant import wizard to make an existing project visible. Importing does not necessarily copy it; confirm the wizard's copy or link option.

**Example 3 — Back up.** Close Eclipse before copying an entire workspace for backup. For source code, use Git as the primary history; workspace metadata is not a replacement for source control.

## Exercises with answers

1. Does switching workspaces delete the previous one? **Answer:** No. It opens another workspace; the old folder remains on disk.
2. Should workspace metadata be treated as a Git history of your source? **Answer:** No. Use version control for source history and a separate backup strategy for IDE settings.

## Coding challenge — Plan two workspaces

Write a two-line plan naming a practice workspace and a team-project workspace, and state which one should contain a cloned repository.

**Solution example:** `Practice: D:\dev\learning-ws. Team: D:\dev\team-ws; clone team repositories into a project folder visible from the team workspace.` The exact path is your choice.

Do not move a workspace folder while Eclipse is open. Close the IDE first, then select the new location on the next launch.

## References

- [Workspace concepts](https://help.eclipse.org/latest/topic/org.eclipse.platform.doc.user/concepts/concepts-5.htm)
