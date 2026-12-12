# Chapter 012 — Use and Switch Perspectives

A perspective is a named workbench layout suited to a task. A Java perspective may show Package Explorer, editor, Outline, and Problems. A Debug perspective typically emphasizes the Debug, Variables, Breakpoints, and Console views. Perspectives arrange the workbench; they do not change a project's source code or compiler settings.

Switch perspectives from the perspective selector or Window menu. You can open a new perspective, close one, or reset its layout. Resetting restores the selected perspective's default arrangement, so use it only if you are comfortable losing its customized view positions.

## Worked examples

**Example 1 — Move from coding to debugging.** Start a Java debug session; Eclipse may switch to Debug automatically. Return to Java after stopping if you prefer that layout.

**Example 2 — Keep both layouts.** The Java and Debug perspectives can each remember their own view arrangements. Switching back does not remove breakpoints.

**Example 3 — Create a custom layout.** Open the views you use, move them into convenient positions, and save the perspective if your Eclipse setup offers that command.

## Exercises with answers

1. Does switching perspective change Java source? **Answer:** No. It changes the workbench layout.
2. What does Reset Perspective do? **Answer:** It restores the current perspective's default view arrangement and can discard layout customization.

## Coding challenge — Compare layouts

Run a program in Run mode and then start it in Debug mode. Record which views become more prominent.

**Solution example:** Run mode foregrounds the editor and Console; Debug mode foregrounds Debug, Variables, Breakpoints, and Console. The exact layout depends on preferences and Eclipse package.

Do not close a project just because you want a different set of views. Change perspective instead.

## References

- [Perspectives](https://help.eclipse.org/latest/topic/org.eclipse.platform.doc.user/concepts/concepts-4.htm)
