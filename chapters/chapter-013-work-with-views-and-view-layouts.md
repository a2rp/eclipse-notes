# Chapter 013 — Work with Views and View Layouts

Views show a focused kind of information about the workspace. Package Explorer shows Java packages and source; Problems lists diagnostics; Outline summarizes the active file; Console shows process output. Many views have their own toolbar, filter, menu, and tab. A view's input may follow the active editor, so selecting a different file can change what Outline displays.

Open views through the Window menu. To move a view, drag its tab to a docking guide. Stack it with another view or place it beside the editor. Use the view menu to hide filters or configure columns when available. A closed view can usually be reopened without losing the project data it displayed.

## Worked examples

**Example 1 — Find a class.** In Package Explorer, expand project, source folder, and package; double-click a class to open it.

**Example 2 — Diagnose a problem.** Double-click an entry in Problems. Eclipse opens the matching file and moves to the relevant location.

**Example 3 — Inspect structure.** Select a Java file and use Outline to jump to a method or field.

## Exercises with answers

1. Which view summarizes members in the selected Java type? **Answer:** Outline.
2. If you close Console, does the running program's source disappear? **Answer:** No. Reopen Console from the Window menu; editor content is separate.

## Coding challenge — Arrange a coding layout

Place Package Explorer left, source editor center, and Problems and Console in a bottom tab group. Run a program and inspect each area.

**Solution:** Drag view tabs to docking guides until the explorer is beside the editor and the two diagnostic/output views share a bottom pane. Save the layout by keeping the perspective or using the available perspective-save command.

A common mistake is confusing a view tab with a file tab. Closing a view hides a tool; closing an editor closes a file tab.

## References

- [Views](https://help.eclipse.org/latest/topic/org.eclipse.platform.doc.user/concepts/concepts-4.htm)
