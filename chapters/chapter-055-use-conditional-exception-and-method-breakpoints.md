# Chapter 055 — Use Conditional, Exception, and Method Breakpoints

A conditional breakpoint pauses only when a Boolean expression is true. An exception breakpoint pauses when selected exceptions are thrown, often before a catch block handles them. A method breakpoint can stop when a method is entered or exited, though it may slow execution. These advanced breakpoints help when a line runs repeatedly or an exception appears far from its cause.

Set conditions using variables in scope and simple expressions. For exceptions, decide whether to stop on caught, uncaught, or both. Method breakpoints are expensive; prefer a line breakpoint when you know the relevant source location.

## Worked examples

**Example 1 — Conditional loop breakpoint:** Pause when `index == 5` instead of stopping on every loop iteration.

**Example 2 — Exception breakpoint:** Add `NullPointerException` and stop where a null dereference is thrown.

**Example 3 — Method entry:** Break when `calculateTotal` is entered to verify its arguments.

## Exercises with answers

1. Why use a conditional breakpoint in a loop? **Answer:** It skips iterations that do not meet the condition.
2. Does an exception breakpoint always mean the exception is unhandled? **Answer:** No. It can stop on caught exceptions too, depending on its settings.

## Coding challenge — Find the invalid item

```java
String[] names = {"Asha", null, "Ravi"};
for (String name : names) {
    System.out.println(name.toUpperCase());
}
```

**Solution:** Add an exception breakpoint for `NullPointerException`; debug pauses on the second element at `toUpperCase()`. Fix by validating `name` before calling the method, for example `if (name != null) ...`.

Remove or disable advanced breakpoints after diagnosis; otherwise later debug sessions may stop unexpectedly.

## References

- [Java breakpoints](https://help.eclipse.org/latest/topic/org.eclipse.jdt.doc.user/tasks/tasks-breakpoints.htm)
