# Chapter 037 — Configure JRE System Libraries and Execution Environments

A Java project needs Java platform classes such as `String`, `List`, and `System`. Eclipse represents them on the build path as a JRE System Library or equivalent execution-environment container. Configure installed runtimes under Preferences > Java > Installed JREs, then select the correct one in project settings.

An execution environment describes a Java API/language level without requiring every project to use the same machine-specific path. A concrete JDK points to an installation on your computer. For team projects, use shared build configuration where possible and avoid committing absolute paths that exist only on one developer's computer.

## Worked examples

**Example 1 — Missing system library.** If `String` or core Java types are unresolved, inspect the project's JRE System Library and choose a valid installed JDK.

**Example 2 — Select a project runtime.** In Java Build Path > Libraries, replace a missing runtime entry with the execution environment supported by the code.

**Example 3 — Use multiple JDKs.** Register each JDK, then choose the appropriate one for a particular project without changing every other project.

## Exercises with answers

1. Is the JRE System Library the same as an external utility JAR? **Answer:** No. It represents the Java platform classes; an external JAR supplies additional libraries.
2. What should you do when the selected runtime is marked missing? **Answer:** Add the installed JDK or select an available execution environment.

## Coding challenge — Runtime report

Run this program and compare its output with the JDK selected for the project:

```java
System.out.println(System.getProperty("java.version"));
System.out.println(System.getProperty("java.home"));
```

**Solution:** Put the statements inside `main`; run the class and inspect Console. The first line is the runtime version and the second is the runtime home. Compiler compliance is a separate project setting.

A project that compiles against a newer API may fail on an older runtime. Match the execution environment to the version you intend to support.

## References

- [Execution environments](https://help.eclipse.org/latest/topic/org.eclipse.jdt.doc.user/tasks/tasks-JREs.htm)
