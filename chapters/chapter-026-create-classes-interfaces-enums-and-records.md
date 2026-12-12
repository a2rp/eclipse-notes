# Chapter 026 — Create Classes, Interfaces, Enums, and Records

Java types describe data and behavior. A class can hold fields, constructors, and methods. An interface defines behavior that implementing classes promise to provide. An enum represents a fixed set of named values. A record is a concise way to model data with components, where supported by the selected Java level.

Use Eclipse's New wizards so file names and declarations agree. A public top-level class normally has the same name as its `.java` file. The wizard can generate constructors, getters, `main`, and method stubs. Generated code is a starting point; review it and remove methods you do not need.

## Worked examples

**Example 1 — Class:** `class Book { String title; }` models an object with a title.

**Example 2 — Interface:** `interface Printable { void print(); }` states that implementing types provide `print`.

**Example 3 — Enum/record:** `enum Status { NEW, DONE }`; `record Point(int x, int y) {}` represents two values.

## Exercises with answers

1. Which type fits a fixed set of states? **Answer:** An enum.
2. Can a class implement multiple interfaces? **Answer:** Yes, a class may implement multiple interfaces.

## Coding challenge — Model a task

Create a `Task` class with `title`, `status`, and a method that prints both. Use an enum for status.

```java
enum TaskStatus { TODO, DONE }
class Task {
    String title;
    TaskStatus status;
    void show() { System.out.println(title + ": " + status); }
}
```

**Solution:** Create the types through New > Enum/Class or in separate source files, initialize `title` and `status`, then call `show()`. It prints text such as `Read: TODO`.

A common mistake is naming a public class differently from its file; use Eclipse's rename refactoring if you need to change it later.

## References

- [Java types in Eclipse JDT](https://help.eclipse.org/latest/topic/org.eclipse.jdt.doc.user/concepts/concept-java-elements.htm)
