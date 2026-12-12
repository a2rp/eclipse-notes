# Chapter 027 — Write and Edit Java Source Code

The Java editor understands Java syntax and project structure. It can indent code, match braces, show line numbers, navigate declarations, and report problems. Save frequently. Eclipse's editor buffer may contain changes not yet written to disk; the unsaved marker indicates this state.

Use one statement per line and consistent indentation. Keep methods focused and name variables for their purpose. The compiler checks syntax and types, but it cannot prove that your algorithm meets every requirement. Tests and careful reasoning are still needed.

## Worked examples

**Example 1 — Variable:** `int score = 10;` declares and initializes an integer.

**Example 2 — Method:** `int doubleValue(int n) { return n * 2; }` accepts a value and returns a result.

**Example 3 — Conditional:** `if (score >= 10) { System.out.println("Pass"); }` runs the body when the condition is true.

## Exercises with answers

1. What does a semicolon end in Java? **Answer:** Most statements, such as variable declarations and method calls.
2. Does successful compilation guarantee the right output for all inputs? **Answer:** No. It confirms many structural/type rules, not the intended behavior for every case.

## Coding challenge — Convert a temperature

Write a method that converts Celsius to Fahrenheit using `F = C * 9 / 5 + 32`.

```java
static double toFahrenheit(double c) {
    return c * 9.0 / 5.0 + 32;
}
```

**Solution:** Call `toFahrenheit(0)` and print the result; it is `32.0`. Using `9.0` ensures floating-point division. Integer division in `9 / 5` would lose the fractional part.

When Eclipse reports multiple errors after one missing brace, fix the earliest structural error first; later markers may be consequences.

## References

- [Java editor](https://help.eclipse.org/latest/topic/org.eclipse.jdt.doc.user/reference/ref-java-editor.htm)
