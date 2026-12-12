# Chapter 062 — Use Outline, Breadcrumbs, and Quick Navigation

Outline gives a compact list of elements in the active file, such as fields, constructors, and methods. Breadcrumbs show the enclosing project/package/type path above the editor and can help navigate nested structures. Quick navigation commands move between declarations or locations without repeated tree expansion.

These tools follow the active editor. If Outline appears empty or unrelated, activate the intended source file and check that it is recognized as Java. In a large class, filter or sort members if the view supports it.

## Worked examples

**Example 1 — Jump to a method.** Select `calculate` in Outline; the editor moves to its declaration.

**Example 2 — Use breadcrumbs.** Select the package or type segment to inspect nearby members or parent locations.

**Example 3 — Navigate nested types.** Expand the outer type in Outline to locate an inner class.

## Exercises with answers

1. What controls which elements appear in Outline? **Answer:** The active editor and its parsed file structure.
2. Does selecting a method in Outline change the source? **Answer:** No, it moves the editor selection.

## Coding challenge — Organize and navigate a class

Create a class with two fields and three methods, then use Outline to visit each method without scrolling.

**Solution:** Open the Java file, open Outline if needed, and select each member. If the tree is stale, save the file and wait for parsing/building to complete.

Outline reflects structure, not necessarily execution order. Use a debugger to follow runtime flow.

## References

- [Outline view](https://help.eclipse.org/latest/topic/org.eclipse.jdt.doc.user/reference/views/ref-outline.htm)
