# Chapter 050 — Set, Disable, and Manage Breakpoints

A breakpoint marks a source location where the debugger may pause. Toggle one in the editor ruler beside a line or use the breakpoint command. The Breakpoints view lists them; you can disable, remove, group, or configure supported breakpoint types. A breakpoint may be skipped if execution never reaches its line or the active code differs from the source.

Use breakpoints near the code you suspect, then narrow the condition. Conditional breakpoints pause only when an expression is true. A disabled breakpoint remains saved but does not interrupt execution. Remove stale breakpoints when you no longer need them.

## Worked examples

**Example 1 — Toggle a line breakpoint.** Click the ruler next to `total = price * count;`; a marker appears. Start Debug and verify the line is reached.

**Example 2 — Disable temporarily.** Uncheck it in Breakpoints view; the debugger runs through it without stopping.

**Example 3 — Conditional stop.** Configure a condition such as `count < 0` when investigating invalid quantities.

## Exercises with answers

1. Why might a breakpoint never be hit? **Answer:** The code path did not execute, the breakpoint is disabled, or the launched class/source is different.
2. Does disabling a breakpoint delete it? **Answer:** No; it remains in the list but is inactive.

## Coding challenge — Stop only on a bad value

Loop through counts and pause when `count == 0`.

```java
for (int count : new int[] {2, 1, 0, 4}) {
    System.out.println(count);
}
```

**Solution:** Put a breakpoint on the print line with condition `count == 0`. Debug pauses only for the third element. If the variable is out of scope on that line, place the breakpoint where it is in scope.

A breakpoint can bind to stale compiled code after a build issue. Clean/rebuild and confirm the correct project is running if source and execution appear mismatched.

## References

- [Breakpoints](https://help.eclipse.org/latest/topic/org.eclipse.jdt.doc.user/tasks/tasks-breakpoints.htm)
