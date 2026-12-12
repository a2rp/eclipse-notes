# Chapter 047 — Use the Console and Interpret Program Output

The Console view shows standard output, standard error, and process information for launched programs. `System.out.println` writes a line to standard output; `System.err.println` writes an error message stream. Multiple launches may create multiple consoles, so confirm the selected console belongs to the program you are inspecting.

Console output is useful for simple tracing, but it is not a substitute for a debugger or logging in a larger application. A program waiting for keyboard input may appear stuck; check whether it expects input and whether the console supports entering it. Terminate a runaway process with the stop control.

## Worked examples

**Example 1 — Standard output:** `System.out.println("Saved");` displays `Saved`.

**Example 2 — Error output:** `System.err.println("Could not open file");` sends diagnostic text to standard error.

**Example 3 — Multiple lines:** `System.out.print("A"); System.out.println("B");` displays `AB` and then ends the line.

## Exercises with answers

1. Which statement writes a line to standard output? **Answer:** `System.out.println(...)`.
2. What should you check if you see output from the wrong program? **Answer:** Select the matching launch's Console tab/process.

## Coding challenge — Report a calculation

```java
int quantity = 4;
double cost = 2.5;
System.out.println("Total: " + quantity * cost);
```

**Solution:** The Console prints `Total: 10.0`. Multiplication is evaluated before string concatenation.

Do not leave a long-running process active when you are finished. Terminate it so it does not consume resources or confuse the next run.

## References

- [Console view](https://help.eclipse.org/latest/topic/org.eclipse.debug.ui/reference/ref-console.htm)
