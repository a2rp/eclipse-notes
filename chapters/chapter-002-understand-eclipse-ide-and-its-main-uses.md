# Chapter 002 — Understand Eclipse IDE and Its Main Uses

Eclipse IDE is an extensible workbench. Its core provides project management, editors, views, preferences, and a plug-in system. A language tool such as Java Development Tools (JDT) adds language-aware features: Java projects, compiler feedback, code completion, refactoring, and debugging. Other plug-ins can add support for other languages or workflows.

An IDE is different from a text editor. A plain editor can change a file; an IDE also understands relationships between files and can build, run, search, test, and debug a project. Eclipse is also different from Java: Eclipse is an application, while Java is a language and runtime ecosystem.

## Worked examples

**Example 1 — Edit and build.** In a Java project, create `Calculator.java`. Eclipse recognizes Java syntax and reports many errors as you type. Saving triggers the builder, which checks the source and updates project output.

**Example 2 — Debug.** Put a breakpoint on `int total = 4 + 6;`. Start Debug. Execution pauses before that line; Step Over evaluates it, and the Variables view shows `total` after execution reaches the next line.

**Example 3 — Extend the IDE.** A plug-in can add a perspective or editor. The base workbench stays the same, while the new contribution adds a specialized tool.

## Exercises with answers

1. Name two jobs an IDE performs beyond editing text. **Answer:** It can build a project and debug a running program; it can also search, test, and manage version control.
2. Is every Eclipse installation automatically a Java IDE? **Answer:** No. Java tools must be included in the chosen package or installed as plug-ins.

## Coding challenge — Predict the result

What does this Java code print, and why?

```java
int price = 7;
int count = 3;
System.out.println(price * count);
```

**Solution:** It prints `21`. Java multiplies the two integer values, and `println` displays the result. Type it in a class's `main` method, run it, and confirm the Console output.

Remember that syntax highlighting is helpful but is not proof that a program is correct. Compilation and tests check different kinds of mistakes.

## References

- [Eclipse IDE](https://eclipseide.org/)
