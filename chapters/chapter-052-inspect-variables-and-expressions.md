# Chapter 052 — Inspect Variables and Expressions

When execution is paused, the Variables view shows local variables, method parameters, and fields in the current stack frame. Expand object nodes to inspect fields. The Expressions view can evaluate values while paused. A value is meaningful only in the selected stack frame and at the current point in execution.

Watch for `null`, unexpected collection contents, and values that change after a step. A value shown before a line executes may differ from its value afterward. Primitive values are displayed directly; objects are represented by their fields and identity.

## Worked examples

**Example 1 — Inspect a local:** Pause after `int total = price * count;`; expand Variables and read `total`.

**Example 2 — Inspect a parameter:** Step Into `add(4, 7)` and inspect parameters `a` and `b`.

**Example 3 — Inspect an object:** Expand a `Person` variable to view fields such as `name` and `age`.

## Exercises with answers

1. Why can a local variable be absent from Variables? **Answer:** It may be out of scope, optimized away in some contexts, or execution may be in another stack frame.
2. What does selecting a different stack frame change? **Answer:** It changes which method's locals and parameters are displayed.

## Coding challenge — Inspect a loop total

```java
int total = 0;
for (int value : new int[] {2, 4, 6}) {
    total += value;
}
```

**Solution:** Break inside the loop and inspect `value` and `total` on each pass. Totals after each addition are `2`, `6`, and `12`.

If an object field looks wrong, trace where it was assigned and inspect its value before and after that assignment.

## References

- [Variables view](https://help.eclipse.org/latest/topic/org.eclipse.jdt.doc.user/reference/views/ref-variables_view.htm)
