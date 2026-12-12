# Chapter 051 — Step Through Code with Debug Controls

Stepping lets you execute a program in small increments. Step Over runs the current line without entering a called method. Step Into enters the method call. Step Return continues until the current method returns. Resume continues to the next breakpoint or end. The exact labels may vary slightly by Eclipse version and key bindings.

Use Step Into when the behavior inside a method matters; otherwise Step Over keeps focus on the caller. Watch the current execution line and call stack. If the program enters library code, use Step Return or filters to return to your own code.

## Worked examples

**Example 1 — Step Over:** `int result = add(2, 3);` executes the call and advances, showing `result` afterward.

**Example 2 — Step Into:** Enter `add` to inspect its parameters and arithmetic.

**Example 3 — Step Return:** After checking `add`, continue to its caller without stepping through every remaining statement.

## Exercises with answers

1. Which command enters a method call? **Answer:** Step Into.
2. Which command executes a call without opening its body? **Answer:** Step Over.

## Coding challenge — Trace a calculation

```java
static int add(int a, int b) { return a + b; }
public static void main(String[] args) {
    int answer = add(2, 3);
    System.out.println(answer);
}
```

**Solution:** Break on the call. Step Into shows `a = 2` and `b = 3`; Step Over on the return computes `5`; Step Return returns to `main`; `answer` is `5`.

Do not confuse the highlighted current line with an error marker. It shows where execution is paused.

## References

- [Java debugging](https://help.eclipse.org/latest/topic/org.eclipse.jdt.doc.user/tasks/tasks-debug.htm)
