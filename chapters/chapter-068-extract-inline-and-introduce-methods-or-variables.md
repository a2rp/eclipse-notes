# Chapter 068 — Extract, Inline, and Introduce Methods or Variables

Extract Method turns selected statements into a method. Introduce Local Variable names an expression, while Inline removes a temporary or method and substitutes its value at use sites. These transformations make code easier to understand when applied thoughtfully; excessive extraction can make simple logic harder to follow.

Check inferred inputs and outputs after extraction. Eclipse may create parameters for referenced variables and a return value for the selected result. Review visibility and method placement. Run tests to confirm behavior.

## Worked examples

**Example 1 — Introduce a variable.** Replace `price * (1 - discount)` with `double finalPrice = ...` to name the concept.

**Example 2 — Extract validation.** Move repeated null/empty checks into `isValidName(String name)`.

**Example 3 — Inline a trivial temporary.** Inline `int count = items.size();` if the variable adds no clarity and is used once.

## Exercises with answers

1. When is a named variable useful? **Answer:** When it gives a meaningful name to a non-obvious expression or reused value.
2. What should you inspect after Extract Method? **Answer:** Parameters, return value, method placement, visibility, and all call sites.

## Coding challenge — Extract subtotal logic

Extract the line `double subtotal = unitPrice * quantity;` into `subtotal(unitPrice, quantity)`.

**Solution:** The method returns the product: `static double subtotal(double unitPrice, int quantity) { return unitPrice * quantity; }`. Calling it with `2.5` and `4` returns `10.0`.

Avoid extracting a one-line expression solely to reduce line length; prefer names that explain a concept or isolate a meaningful task.

## References

- [Extract method refactoring](https://help.eclipse.org/latest/topic/org.eclipse.jdt.doc.user/refactoring/ref-refactorings.htm)
