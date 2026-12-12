# Chapter 054 — Evaluate Code During a Debug Session

The debugger can evaluate expressions while the program is paused. This helps answer questions such as “what would this comparison return?” or “what is this object's field now?” Evaluation uses the selected stack frame and may be limited by the expression context. Prefer simple, side-effect-free expressions.

Some evaluation commands can invoke methods, which may change state or perform I/O. Do not call a method merely to inspect it unless you know it is safe. A debugger's evaluation is a diagnostic aid, not a substitute for a test that can be rerun reliably.

## Worked examples

**Example 1 — Evaluate arithmetic:** While paused, evaluate `price * quantity`; the debugger displays the current product.

**Example 2 — Check a condition:** Evaluate `name == null` or a suitable equality check to inspect the current state.

**Example 3 — Inspect a collection:** Evaluate `items.size()` if safe and available in the current context.

## Exercises with answers

1. Which frame supplies local variables to an evaluation? **Answer:** The selected stack frame.
2. Why are side-effecting method calls risky during evaluation? **Answer:** They can change the state you are trying to diagnose.

## Coding challenge — Diagnose a threshold

```java
int score = 72;
boolean passed = score >= 75;
```

Pause before the assignment and evaluate `score >= 75`.

**Solution:** The expression is `false`; the threshold is 75 and score is 72. If the intended threshold is 70, fix the requirement/code deliberately, then rerun rather than editing values only in the debugger.

When the debugger offers to change a variable value, use that only for a temporary experiment; the source code remains unchanged.

## References

- [Java debugging](https://help.eclipse.org/latest/topic/org.eclipse.jdt.doc.user/tasks/tasks-evaluating_expressions.htm)
