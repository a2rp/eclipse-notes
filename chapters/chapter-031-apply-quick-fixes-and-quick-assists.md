# Chapter 031 — Apply Quick Fixes and Quick Assists

Quick Fix proposes ways to correct a compiler problem, such as importing a missing type or creating an unimplemented method. Quick Assist offers transformations even when the code is not erroneous, such as assigning an expression to a local variable. Open the lightbulb or use the configured shortcut at the marked line.

Read the proposed change before applying it. A missing type might be resolved by an import, but several classes can share the same simple name. A quick fix may also create a stub that compiles but does not implement the required behavior.

## Worked examples

**Example 1 — Import a type.** Use `List<String>` without an import; choose the quick fix that imports `java.util.List`.

**Example 2 — Create a missing method.** If a class implements an interface, use the fix to generate a method stub, then fill its logic.

**Example 3 — Extract a variable.** Select `price * quantity` and use Quick Assist to assign it to `double total`.

## Exercises with answers

1. Does a generated method stub necessarily satisfy its contract? **Answer:** No. It may contain a placeholder or exception and needs implementation.
2. Is Quick Assist only for errors? **Answer:** No, it can offer useful transformations when the code is valid.

## Coding challenge — Fix and improve

Create a class using `List<String>` and expression `unitPrice * amount`. Use Quick Fix for the import and Quick Assist to extract the expression.

```java
import java.util.List;
class Bill {
    double total(double unitPrice, int amount) {
        double total = unitPrice * amount;
        return total;
    }
}
```

**Solution:** Import `java.util.List` if the type is used, extract the multiplication into `total`, and return it. For `total(2.5, 4)`, the result is `10.0`.

Do not apply a fix just because it removes a red marker; understand whether the new code preserves the intended behavior.

## References

- [Quick fixes](https://help.eclipse.org/latest/topic/org.eclipse.jdt.doc.user/concepts/concept-quickfix.htm)
