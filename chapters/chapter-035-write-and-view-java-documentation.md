# Chapter 035 — Write and View Java Documentation

Javadoc comments document types, methods, and fields. A class comment explains its role; a method comment describes inputs, output, and important behavior. Tags such as `@param`, `@return`, and `@throws` make contracts explicit. Eclipse can generate comment skeletons and display documentation in hover or attached Javadoc views when available.

Write documentation for the reader, not to repeat the method name. Keep it accurate when behavior changes. A comment that promises one thing while code does another is worse than no comment. Public APIs and non-obvious behavior deserve the most explanation.

## Worked examples

**Example 1 — Document a class:** `/** Converts temperatures. */` immediately before a class.

**Example 2 — Document a method:** `@param c temperature in Celsius` explains the input; `@return temperature in Fahrenheit` explains the output.

**Example 3 — Document an exception:** Use `@throws IllegalArgumentException` when the method rejects an invalid input and the exception is part of its contract.

## Exercises with answers

1. Which Javadoc tag describes a method parameter? **Answer:** `@param`.
2. Should a comment claim a method handles invalid input if it does not? **Answer:** No; document actual behavior or change the implementation.

## Coding challenge — Document conversion

Write and document a Celsius conversion method.

```java
/** Converts Celsius to Fahrenheit.
 * @param c temperature in degrees Celsius
 * @return equivalent temperature in degrees Fahrenheit
 */
static double toFahrenheit(double c) {
    return c * 9.0 / 5.0 + 32;
}
```

**Solution:** At `0` Celsius the method returns `32.0`; at `100` it returns `212.0`. Generate or preview Javadoc using the project tools after checking that the comments accurately describe units.

Do not use Javadoc tags mechanically: add `@return` only where a value is returned and `@throws` only for relevant exceptions.

## References

- [Javadoc support](https://help.eclipse.org/latest/topic/org.eclipse.jdt.doc.user/tasks/tasks--Javadoc.htm)
