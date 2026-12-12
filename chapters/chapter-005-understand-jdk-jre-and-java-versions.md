# Chapter 005 — Understand JDK, JRE, and Java Versions

The Java Development Kit (JDK) contains tools for developing Java programs, including the compiler `javac`. A Java runtime provides the components needed to execute compiled Java programs. Modern Java distributions commonly package the runtime components with the JDK, but the terms still describe different jobs: development versus execution.

Eclipse is not itself a JDK. It needs a compatible Java runtime to launch, and Java projects need a configured JDK or execution environment to compile and run. Those can be different installations. For example, Eclipse might launch on one supported Java version while a project targets another version. Check both the IDE's requirements and your project's configured Java level.

A class file contains bytecode. The compiler's source level controls which Java syntax is accepted; the target level controls what bytecode is produced. Keep source and target settings aligned unless you have a clear compatibility reason to separate them.

## Worked examples

**Example 1 — Compile from a terminal.** `javac Hello.java` compiles source into `Hello.class`; `java Hello` runs the class when the current directory is on the classpath.

**Example 2 — Set the project JDK.** In Eclipse, add the installed JDK under the Java runtime settings, then select it for the project. A project can use a different JDK from the one that launches Eclipse.

**Example 3 — Diagnose version errors.** If a project uses newer language syntax than its compiler level, Eclipse marks the syntax as invalid. Raise the project's compliance level only if the selected JDK supports that level.

## Exercises with answers

1. Which tool compiles `Hello.java`? **Answer:** `javac`, supplied by a JDK.
2. Can Eclipse's launch runtime and a project's compiler JDK be different? **Answer:** Yes, provided both are supported and the project's JDK is configured correctly.

## Coding challenge — Make a version report

Write a program that prints the Java version used at runtime.

```java
public class VersionReport {
    public static void main(String[] args) {
        System.out.println(System.getProperty("java.version"));
    }
}
```

**Solution:** Create a Java project, add this class, run it, and read the Console. The displayed value is the runtime version for that launch. It does not by itself prove the project's source compliance setting; inspect the project's Java compiler settings for that.

Do not solve a missing-JDK error by downloading random JAR files. Configure a proper JDK installation instead.

## References

- [Java documentation](https://docs.oracle.com/en/java/)
