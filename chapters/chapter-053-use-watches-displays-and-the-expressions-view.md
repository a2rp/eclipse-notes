# Chapter 053 — Use Watches, Displays, and the Expressions View

A watch evaluates an expression each time execution pauses, which is useful for tracking a value through several steps. The Expressions view stores watched expressions. A Display action evaluates selected code in the current debug context and may show a temporary result. These tools require a paused process and variables that are in scope.

Use watches for stable, side-effect-free expressions such as `quantity * price`. Avoid expressions that mutate state or call methods with side effects; evaluation can change the program being debugged. Remove stale watches when changing projects or scopes.

## Worked examples

**Example 1 — Watch a total:** Add `price * quantity` to Expressions and step through the calculation.

**Example 2 — Watch a field:** Add `customer.name` while paused in a context where `customer` exists.

**Example 3 — Display a comparison:** Select `count == 0` and evaluate it to see `true` or `false` at the current pause.

## Exercises with answers

1. When does an Expressions watch update? **Answer:** When the debugger pauses or refreshes the current context.
2. Why avoid a watch that changes data? **Answer:** Evaluation itself may alter the state and hide the original behavior.

## Coding challenge — Track a discounted price

```java
double price = 100;
double discount = 0.15;
double finalPrice = price * (1 - discount);
```

**Solution:** Watch `price * (1 - discount)` while stepping. The result is `85.0`; `finalPrice` should match it after the assignment executes.

An expression may show an error if its variables are not in scope or if the selected frame belongs to another method. Select the correct frame first.

## References

- [Expressions view](https://help.eclipse.org/latest/topic/org.eclipse.jdt.doc.user/reference/views/ref-expressions_view.htm)
