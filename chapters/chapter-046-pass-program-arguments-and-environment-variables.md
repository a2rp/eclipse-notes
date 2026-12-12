# Chapter 046 — Pass Program Arguments and Environment Variables

Program arguments are values passed to `main(String[] args)` by a launch configuration. Environment variables are key/value settings inherited by the process, such as a mode or a path. VM arguments configure the Java virtual machine; they are not application arguments. Keep these three categories separate in Run Configurations.

Do not store passwords or tokens in committed launch settings. For local practice, use harmless values. In real systems, use a proper secret-management mechanism and ensure logs do not print sensitive values.

## Worked examples

**Example 1 — Read an argument.** `args[0]` contains the first argument only after checking `args.length > 0`.

**Example 2 — Configure two words.** Put `hello world` in Program arguments; it becomes two array elements unless quoted/escaped according to the launch parser.

**Example 3 — Read an environment value.** `System.getenv("APP_MODE")` returns the configured value or `null` if absent.

## Exercises with answers

1. Where does `-Xmx` belong? **Answer:** VM arguments.
2. Where does a name such as `Mina` belong when the app reads `args[0]`? **Answer:** Program arguments.

## Coding challenge — Greeting by argument

```java
public class Welcome {
    public static void main(String[] args) {
        String name = args.length == 0 ? "friend" : args[0];
        System.out.println("Welcome, " + name);
    }
}
```

**Solution:** Set Program arguments to `Mina`; output is `Welcome, Mina`. Clear the argument and rerun; output is `Welcome, friend`.

A common bug is reading `args[0]` without checking the length, which throws an array bounds exception when no argument is supplied.

## References

- [Java application launch configuration](https://help.eclipse.org/latest/topic/org.eclipse.jdt.doc.user/reference/ref-launchconfiguration-arguments.htm)
