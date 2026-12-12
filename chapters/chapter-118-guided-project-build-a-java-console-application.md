# Chapter 118 — Guided Project: Build a Java Console Application

In this project you will build a small task tracker in a Java console application. It demonstrates project creation, classes, lists, loops, input validation, tests, and debugging. Start with a Java project and one `Main` class. Keep each task focused; later you can split the code into model and service classes.

## Build it in steps

1. Create a Java project named `TaskTracker` and class `Main` with `main`.
2. Store tasks in a `List<String>`.
3. Add a menu that lets the user add, list, and quit.
4. Validate input and handle the empty-list case.
5. Run, debug, and test the behavior.

A minimal list example:

```java
List<String> tasks = new ArrayList<>();
tasks.add("Review Java basics");
for (int i = 0; i < tasks.size(); i++) {
    System.out.println((i + 1) + ". " + tasks.get(i));
}
```

## Worked examples

**Example 1 — Empty state.** If `tasks.isEmpty()`, print `No tasks yet` instead of showing a blank list.

**Example 2 — Validate menu choice.** Parse numeric input inside a `try` block and show a helpful message for invalid text.

**Example 3 — Debug the index.** Set a breakpoint in the loop and inspect `i`, `tasks.size()`, and the current task.

## Exercises with answers

1. What should happen when the user lists tasks before adding one? **Answer:** Show an explicit empty-state message.
2. How can you avoid an index error while listing? **Answer:** Loop while `i < tasks.size()` and use valid indexes.

## Coding challenge — Add task numbering

Print each task with a one-based number while list indexes remain zero-based.

**Solution:** Use `(i + 1) + ". " + tasks.get(i)`. The first task displays as `1. ...`, though its list index is `0`.

## Complete minimal solution

```java
import java.util.ArrayList;
import java.util.List;

public class Main {
    public static void main(String[] args) {
        List<String> tasks = new ArrayList<>();
        tasks.add("Review Java basics");
        if (tasks.isEmpty()) {
            System.out.println("No tasks yet");
        } else {
            for (int i = 0; i < tasks.size(); i++) {
                System.out.println((i + 1) + ". " + tasks.get(i));
            }
        }
    }
}
```

**Expected result:** `1. Review Java basics`. Extend this version with a `Scanner` menu after the list behavior is correct.

## References

- [Java getting started](https://help.eclipse.org/latest/topic/org.eclipse.jdt.doc.user/gettingStarted/qs-3.htm)
