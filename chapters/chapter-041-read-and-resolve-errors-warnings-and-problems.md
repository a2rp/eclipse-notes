# Chapter 041 — Read and Resolve Errors, Warnings, and Problems

Eclipse reports issues with markers in the editor, project tree, and Problems view. Errors usually prevent a build or launch; warnings identify suspicious code or configured quality concerns. The first error in a file is often the most useful because later markers may be consequences of it.

Double-click a Problems entry to jump to its location. Read the full message and check the file, line, and project. Use a quick fix only after understanding the proposed change. If markers are stale, save and rebuild the project before changing unrelated code.

## Worked examples

**Example 1 — Missing semicolon.** A marker at the end of a statement points to a syntax problem; add the semicolon and let the builder recalculate later diagnostics.

**Example 2 — Unused variable.** A warning may suggest removing or using a variable. Decide whether it is genuinely unnecessary.

**Example 3 — Type mismatch.** If a method expects `int` but receives text, parse or validate the input explicitly rather than suppressing the error.

## Exercises with answers

1. Where can you see a project-wide issue list? **Answer:** Problems view.
2. What should you fix first when many syntax errors appear after one edit? **Answer:** The earliest structural error, such as a missing brace or quote.

## Coding challenge — Fix a compile error

Correct this method:

```java
static int add(int a, int b) {
    return a + b
}
```

**Solution:** Add the missing semicolon: `return a + b;`. Save and rebuild; the syntax error should disappear.

Warnings can reveal real defects, but not every warning has the same importance. Understand the cause before suppressing it globally.

## References

- [Problems view](https://help.eclipse.org/latest/topic/org.eclipse.platform.doc.user/reference/ref-27.htm)
