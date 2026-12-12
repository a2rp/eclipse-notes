# Chapter 069 — Move and Change Signatures of Java Elements

Move refactoring relocates a Java type or member and updates references that Eclipse can find. Change Method Signature can alter parameters, order, types, or return type and update callers. These operations are powerful but may change public APIs, so inspect every affected call and consider compatibility.

When moving a type, package declarations and imports may change. When changing a method signature, new parameters need meaningful values at every call site. Eclipse can offer an initial replacement, but it cannot know the business meaning of a value.

## Worked examples

**Example 1 — Move a helper class.** Move `DateFormatter` from `ui` to `util`; review package/import updates.

**Example 2 — Add a parameter.** Add `currency` to `formatPrice`; provide an appropriate value at each call site.

**Example 3 — Reorder parameters.** Change `(String name, int age)` to `(int age, String name)` and inspect updated calls.

## Exercises with answers

1. Does changing a method signature preserve every external caller? **Answer:** Not necessarily; callers outside the workspace may break.
2. Why review generated call-site values? **Answer:** Eclipse cannot infer the correct domain value in every case.

## Coding challenge — Add a tax rate parameter

Change `total(price)` to `total(price, taxRate)` where total is price plus tax.

**Solution:** `static double total(double price, double taxRate) { return price * (1 + taxRate); }` For `total(100, 0.08)`, result is `108.0`. Update every call intentionally.

For public libraries, consider deprecation or overloads instead of abruptly removing an existing signature.

## References

- [Java refactorings](https://help.eclipse.org/latest/topic/org.eclipse.jdt.doc.user/refactoring/ref-refactorings.htm)
