# Chapter 028 — Use Syntax Highlighting, Folding, and Editor Navigation

Syntax highlighting colors language elements to make code easier to scan. Folding collapses methods, comments, and blocks so you can focus on one section. The ruler shows line numbers and markers. These visual aids improve navigation, but the compiler remains the authority for whether Java syntax and types are valid.

You can jump between matching braces, move to a line, and use Outline to select a field or method. If colors are hard to read, adjust the Java editor's syntax-color preferences or theme. Do not alter code formatting just to imitate colors in a screenshot.

## Worked examples

**Example 1 — Fold a method.** Use the fold control beside a method to collapse its body; expand it when editing.

**Example 2 — Go to a line.** Use Navigate > Go to Line, enter a line number, and inspect that location.

**Example 3 — Find a brace pair.** Place the cursor beside `{` or `}` and use the matching-bracket navigation command.

## Exercises with answers

1. Does syntax highlighting detect every logic bug? **Answer:** No. It displays syntax categories; logic errors can still compile.
2. What view can jump to a method in a long file? **Answer:** Outline.

## Coding challenge — Navigate a long class

Create a class with three methods. Collapse two, use Outline to jump to the third, and go to a chosen line number.

**Solution:** Use the fold controls or editor menu, select the method in Outline, and use Go to Line. This demonstrates navigation without scrolling through the entire file.

If a color theme makes comments and strings indistinguishable, change the editor colors or theme and verify contrast in a real source file.

## References

- [Java editor preferences](https://help.eclipse.org/latest/topic/org.eclipse.jdt.doc.user/reference/preferences/java/editor/ref-preferences-editor.htm)
