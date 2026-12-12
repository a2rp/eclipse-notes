# Chapter 018 — Customize Perspectives and Workbench Layout

You can arrange views to match your work. Drag a view tab toward an edge or docking guide to place it beside another pane; drag it onto an existing stack to create tabs. Minimize or maximize a pane when you need more editor space. The layout belongs to the active perspective, so a Debug layout and Java layout can differ.

Some Eclipse releases let you save a customized perspective under a new name. If you alter a built-in perspective, be aware that Reset Perspective restores its default arrangement and may discard your custom placements. Open views from Window > Show View when they are not visible.

## Worked examples

**Example 1 — Java coding layout.** Put Package Explorer left, editor center, and Problems/Console in a bottom pane.

**Example 2 — Debug layout.** Keep Debug and Variables near the editor, with Console below, so stepping and output are visible together.

**Example 3 — Restore a missing view.** Use Show View > Problems; its project errors reappear without changing source.

## Exercises with answers

1. Does moving a view alter the Java project? **Answer:** No, it changes only the workbench layout.
2. What happens when you reset a perspective? **Answer:** Eclipse restores its default arrangement, potentially removing custom view positions.

## Coding challenge — Make a focused coding layout

Arrange Package Explorer, editor, Outline, Problems, and Console so each is accessible. Then switch to Debug and arrange Debug and Variables.

**Solution:** Use docking guides to create the layout, then switch perspectives and position debug views. Keep the editor as the largest pane; tab Problems and Console together if screen space is limited.

If the layout becomes confusing, reset only the current perspective rather than deleting the workspace.

## References

- [Perspectives](https://help.eclipse.org/latest/topic/org.eclipse.platform.doc.user/tasks/tasks-7.htm)
