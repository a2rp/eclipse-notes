# Chapter 067 — Rename Types, Methods, Variables, and Packages

Rename refactoring updates a Java element and references Eclipse can resolve. Select the type, method, variable, or package, choose Refactor > Rename, enter a clear name, review the preview, and apply. A public top-level class should keep its source filename aligned with the class name; Eclipse handles both during a type rename.

Renaming a variable can improve clarity without changing behavior. Renaming a public API may affect dependent projects and external callers that Eclipse cannot see. Search the workspace and check release compatibility before changing shared names.

## Worked examples

**Example 1 — Rename local variable.** Change `x` to `subtotal`; references in its scope are updated.

**Example 2 — Rename method.** Rename `getTotal` to `calculateTotal`; resolved callers change too.

**Example 3 — Rename package.** Move a package from `com.old` to `com.example.billing` and inspect import updates.

## Exercises with answers

1. Does rename refactoring update every external application? **Answer:** No, it updates references Eclipse can resolve in the current scope.
2. Why preview changes? **Answer:** To verify the intended files and references will be altered.

## Coding challenge — Clarify names

Rename method `calc` to `calculateDiscountedPrice` and variable `p` to `price`.

```java
static double calculateDiscountedPrice(double price) {
    return price * 0.9;
}
```

**Solution:** Use Rename on the method and parameter; call sites should update for the method. `calculateDiscountedPrice(100)` returns `90.0`.

If reflection or serialized names rely on an identifier, inspect that behavior manually because a refactoring may not detect string-based references.

## References

- [Rename refactoring](https://help.eclipse.org/latest/topic/org.eclipse.jdt.doc.user/refactoring/ref-rename.htm)
