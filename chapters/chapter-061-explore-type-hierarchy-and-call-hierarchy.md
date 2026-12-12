# Chapter 061 — Explore Type Hierarchy and Call Hierarchy

Type Hierarchy displays inheritance relationships: a type's superclasses, interfaces, and subtypes. Call Hierarchy shows methods that call a selected method or are called by it. These views help understand unfamiliar code and estimate the effect of a change.

A hierarchy only includes code Eclipse can resolve. Reflection, generated code, dynamic dispatch, or external systems can create relationships that static search cannot fully show. Treat the view as evidence, not a guarantee that all runtime behavior is represented.

## Worked examples

**Example 1 — Inspect subtypes.** Open Type Hierarchy for an interface to see known implementations in the workspace.

**Example 2 — Inspect callers.** Open Call Hierarchy for `calculateTotal` and expand callers to understand the call path.

**Example 3 — Limit scope.** Search a working set if a large workspace contains unrelated projects with similar types.

## Exercises with answers

1. Which hierarchy helps estimate who invokes a method? **Answer:** Call Hierarchy.
2. Does Type Hierarchy necessarily show classes loaded dynamically at runtime? **Answer:** No, it mainly shows relationships Eclipse can statically resolve.

## Coding challenge — Trace a service

Create `OrderController -> OrderService -> PriceCalculator` calls. Open Call Hierarchy on `calculate` and trace back to the controller.

**Solution:** The hierarchy shows `OrderService` as a caller and `OrderController` through its call to the service. Expand each level; verify source manually because indirect or reflective calls may not appear.

Use hierarchy views before large refactors, then run tests because static relationships do not prove runtime behavior.

## References

- [Type Hierarchy view](https://help.eclipse.org/latest/topic/org.eclipse.jdt.doc.user/reference/views/ref-type-hierarchy.htm)
