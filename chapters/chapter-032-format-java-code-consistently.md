# Chapter 032 — Format Java Code Consistently

The formatter applies indentation, line wrapping, braces, and spacing rules. Consistent formatting makes diffs easier to review. Eclipse can format a selection or an entire file; use the configured formatter profile so teammates get the same result. Project-specific formatter settings can be shared when a team needs consistent output.

Formatting changes whitespace and line breaks, not program meaning. However, a large formatting-only diff can obscure a functional change. Format before or after a focused edit, and avoid mixing a repository-wide reformat with unrelated code changes.

## Worked examples

**Example 1 — Format a method.** Select a method and run Format; Eclipse indents its blocks and spaces operators according to the active profile.

**Example 2 — Format the file.** Format the whole class before committing a deliberate style cleanup.

**Example 3 — Compare profile changes.** Change a test class's formatting profile and inspect the diff to see whether the rule change affects the expected code only.

## Exercises with answers

1. Should team members use different formatter profiles on the same project? **Answer:** Prefer one shared profile to avoid repeated whitespace churn.
2. Does formatting fix a wrong formula? **Answer:** No. It changes presentation, not logic.

## Coding challenge — Format a calculation

Format this method, then calculate its result for 4 and 3:

```java
static int area(int width,int height){return width*height;}
```

**Solution:**

```java
static int area(int width, int height) {
    return width * height;
}
```

`area(4, 3)` returns `12`. Use the team's configured profile rather than manually aligning spaces differently in each file.

A common mistake is to commit a broad formatter change alongside a bug fix without mentioning it; keep diffs easy to review.

## References

- [Java formatter](https://help.eclipse.org/latest/topic/org.eclipse.jdt.doc.user/reference/preferences/java/codestyle/ref-preferences-formatter.htm)
