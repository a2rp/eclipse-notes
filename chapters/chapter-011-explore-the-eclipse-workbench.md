# Chapter 011 — Explore the Eclipse Workbench

The workbench is Eclipse's main window. It combines editors, views, menus, toolbars, and perspectives. An editor is where you change a resource, such as Java source. A view presents information or controls, such as Package Explorer, Problems, Console, or Outline. A perspective is a saved arrangement of related views and editors.

Most views can be opened from the Window menu. The title bar identifies the active editor or view. Drag view tabs to rearrange them; use maximize and restore controls to focus on one area. If a view disappears, reopen it instead of assuming its data was deleted.

## Worked examples

**Example 1 — Open Problems.** Choose the Problems view. It lists build errors and warnings across projects and often shows the file and line involved.

**Example 2 — Open Console.** Run a Java program, then open Console. Select the correct console if several programs have run.

**Example 3 — Focus an editor.** Double-click an editor tab to maximize it; double-click again to restore the previous arrangement.

## Exercises with answers

1. Which area edits source code? **Answer:** An editor.
2. Which area commonly displays program output? **Answer:** The Console view.

## Coding challenge — Workbench tour

Create a Java project, open a source editor, Problems, Package Explorer, and Console. Run a program and name which area contains each result.

**Solution:** Source text is in the editor; project structure is in Package Explorer; compile diagnostics appear in Problems; runtime text appears in Console. These are distinct views even if their tabs share one pane.

If a view is missing, use the view-opening command. Resetting the whole perspective is a last resort because it can discard your chosen layout.

## References

- [Workbench user guide](https://help.eclipse.org/latest/topic/org.eclipse.platform.doc.user/concepts/concepts-4.htm)
