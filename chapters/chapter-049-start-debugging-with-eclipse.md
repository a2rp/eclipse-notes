# Chapter 049 — Start Debugging with Eclipse

Debugging pauses a running program so you can inspect what it is doing. Start with a reproducible problem: know the input and expected result, then use a breakpoint near the suspicious code. A breakpoint pauses execution; it does not change the program's logic. The Debug perspective may open automatically.

A useful debugging cycle is: reproduce, pause, inspect values, step through relevant statements, identify the first unexpected value, make a focused fix, and rerun. Do not step randomly through the entire program; use navigation, conditions, and the call stack to focus on the path that matters.

## Worked examples

**Example 1 — Debug a class.** Right-click a class with `main` > Debug As > Java Application.

**Example 2 — Pause on entry.** Enable a breakpoint on the first statement and start Debug; execution pauses before the line runs.

**Example 3 — Resume.** Use Resume to continue until the next breakpoint or program completion.

## Exercises with answers

1. What does a breakpoint do? **Answer:** It pauses execution at a selected location when that line is reached.
2. Does Debug mode automatically fix errors? **Answer:** No. It helps observe state and flow; you still diagnose and change the code.

## Coding challenge — Find a wrong total

```java
int price = 6;
int count = 3;
int total = price + count; // expected 18
System.out.println(total);
```

**Solution:** Set a breakpoint on the total line and step over it. It computes `9`, revealing that multiplication is needed: `int total = price * count;`. Rerun; output is `18`.

Debug the first point where the actual value differs from the expected value, not merely the final print statement.

## References

- [Java debugging](https://help.eclipse.org/latest/topic/org.eclipse.jdt.doc.user/tasks/tasks-debug.htm)
