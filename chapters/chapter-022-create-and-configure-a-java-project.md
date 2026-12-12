# Chapter 022 — Create and Configure a Java Project

A Java project gives Eclipse the information needed to compile and run Java source. Use File > New > Java Project, name it clearly, and choose the installed JDK or execution environment supported by your code. Eclipse creates project settings and a source folder; some configurations use `src`, while build tools such as Maven use `src/main/java` and `src/test/java`.

The project should have a JRE System Library on its build path. If the selected runtime is missing, add a JDK in Installed JREs and choose it for the project. Set compiler compliance to the language level you intend to use. A project can build with errors if its compiler level is lower than the syntax in the source.

## Worked examples

**Example 1 — First Java project.** Create `FirstSteps`, add class `Main`, and include a `main` method. Run it as a Java Application.

**Example 2 — Choose a language level.** Set the project's compliance to a level supported by its configured JDK; avoid choosing a newer source level than the compiler provides.

**Example 3 — Inspect configuration.** Open project Properties > Java Build Path and Libraries to confirm the JRE System Library is present.

## Exercises with answers

1. What does the JRE System Library provide? **Answer:** Java platform classes needed to compile and run the project.
2. Where is the Java compiler language level configured? **Answer:** In project Java compiler settings, or inherited from workspace settings if project-specific settings are disabled.

## Coding challenge — Greeting application

Create a project called `FirstSteps` and add:

```java
public class Main {
    public static void main(String[] args) {
        String learner = "Sam";
        System.out.println("Welcome, " + learner + "!");
    }
}
```

**Solution:** Save and run `Main`; the Console prints `Welcome, Sam!`. Change `Sam` to another name and rerun to verify the project rebuilds.

If the Run command is unavailable, check the class name, `main` signature, project build errors, and JDK configuration.

## References

- [Creating a Java project](https://help.eclipse.org/latest/topic/org.eclipse.jdt.doc.user/gettingStarted/qs-3.htm)
