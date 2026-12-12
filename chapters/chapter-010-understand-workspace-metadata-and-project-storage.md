# Chapter 010 — Understand Workspace Metadata and Project Storage

Eclipse stores internal state in a hidden `.metadata` directory inside each workspace. It can include indexes, preferences, view state, and records about projects. Project source files may be inside the workspace or in external folders. This distinction explains why copying only `.metadata` does not copy source code, and why deleting `.metadata` can reset IDE state without repairing damaged source.

Treat `.metadata` as IDE-managed data. Do not hand-edit or delete files inside it while troubleshooting unless you have a backup and understand the effect. Prefer Eclipse's import, refresh, clean, and preference tools. If you need to recover source, inspect the actual project folder and its version-control history.

## Worked examples

**Example 1 — Locate a project.** Right-click a project and inspect its properties or resource location. The location tells you whether files are inside the workspace or elsewhere.

**Example 2 — Refresh external changes.** If a file was changed outside Eclipse and the IDE does not show it, refresh the project or enable refresh behavior. Eclipse's view can otherwise be stale.

**Example 3 — Rebuild indexes.** If navigation or error markers look stale, close and reopen the project or use the supported clean/rebuild options before considering workspace metadata repair.

## Exercises with answers

1. What is `.metadata` for? **Answer:** Eclipse's workspace-specific IDE state and metadata.
2. Does `.metadata` contain a guaranteed backup of all project source? **Answer:** No. Source lives in project resource folders and should be backed up or versioned separately.

## Coding challenge — Distinguish IDE state from source

For a sample project, list three source/configuration files and three kinds of workspace state.

**Solution example:** Source/project files: `Main.java`, `pom.xml`, `.project`. Workspace state: open perspective, workbench layout, indexes. Keep the source list under version control as appropriate; do not rely on layout metadata to preserve code.

A common mistake is deleting the entire workspace to fix one project marker. First identify whether the issue belongs to source, project configuration, or workspace state.

## References

- [Workspace concepts](https://help.eclipse.org/latest/topic/org.eclipse.platform.doc.user/concepts/concepts-5.htm)
