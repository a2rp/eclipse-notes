# Chapter 008 — Launch Eclipse for the First Time

On first launch, Eclipse asks which workspace to use. Choose a stable folder where you have permission to create and edit files. The workspace is not the Eclipse application folder, and it is not necessarily the same thing as a Git repository. It can contain several projects, while a repository can be located inside or outside it.

You can ask Eclipse to remember the selected workspace. The launcher may offer a workspace switcher later. If a workspace is already open in another Eclipse process, avoid opening it concurrently unless you understand the risks; two IDE processes writing workspace metadata can cause confusing state.

## Worked examples

**Example 1 — Create a workspace.** Enter a new path such as `D:\dev\eclipse-workspace`. Eclipse creates it when needed and opens the workbench.

**Example 2 — Reopen a workspace.** Use the workspace selector to choose an existing folder. Projects that were already in it should become available after loading.

**Example 3 — Find the current workspace.** Use the workspace details or resource location shown by Eclipse to confirm which folder is active before importing projects.

## Exercises with answers

1. Can a single workspace contain multiple Eclipse projects? **Answer:** Yes.
2. Why use a stable workspace location? **Answer:** It prevents accidental loss or movement of IDE metadata and project files.

## Coding challenge — Workspace identity note

Create a text file outside your project named `workspace-notes.txt` and record the workspace path, the Eclipse package installed, and the JDK you intend to use.

**Solution example:** `Workspace: D:\dev\eclipse-workspace; tools: Java Development Tools; project JDK: installed JDK selected in project settings.` Keep personal machine paths out of shared source files.

A common mistake is choosing a folder called `eclipse` for both the program and the workspace. Separate names make backups and upgrades easier.

## References

- [Eclipse workbench](https://help.eclipse.org/latest/topic/org.eclipse.platform.doc.user/concepts/concepts-4.htm)
