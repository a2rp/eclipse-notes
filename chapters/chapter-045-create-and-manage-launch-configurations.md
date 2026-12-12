# Chapter 045 — Create and Manage Launch Configurations

A launch configuration stores how Eclipse starts a program: project, main class, runtime, arguments, environment, and other options. Eclipse can create one automatically when you run a class, and you can edit it through Run Configurations. Separate configurations are useful for different inputs or environments.

Give configurations clear names such as `Inventory - demo data` rather than leaving many indistinguishable entries. Verify the selected project and main class after copying or renaming a project. Some configuration fields contain machine-specific paths; use variables or project-relative files where possible.

## Worked examples

**Example 1 — Create a configuration.** Select Java Application, choose project `FirstSteps`, select its main class, and Apply/Run.

**Example 2 — Save an argument set.** Create a `demo` configuration with program argument `guest`, then another with `admin`.

**Example 3 — Clean a stale entry.** Remove obsolete configurations after checking that no team workflow depends on them.

## Exercises with answers

1. Where do you configure the main class and arguments? **Answer:** Run Configurations for the selected launch type.
2. Why use separate configurations? **Answer:** To repeat runs with different arguments, runtimes, or environment settings without retyping them.

## Coding challenge — Greet the supplied name

Write code that prints the first command-line argument, or `friend` if none is supplied.

```java
public class Greeter {
    public static void main(String[] args) {
        String name = args.length > 0 ? args[0] : "friend";
        System.out.println("Hello, " + name);
    }
}
```

**Solution:** Create a launch configuration with program argument `Mina`; the Console prints `Hello, Mina`. With no argument it prints `Hello, friend`.

Program arguments are not the same as VM arguments. Put application input in Program arguments; use VM arguments for Java runtime options.

## References

- [Launch configurations](https://help.eclipse.org/latest/topic/org.eclipse.jdt.doc.user/tasks/tasks-java-local-configuration.htm)
