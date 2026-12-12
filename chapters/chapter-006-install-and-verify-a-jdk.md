# Chapter 006 — Install and Verify a JDK

A JDK is the tool set needed to compile Java source and run Java applications. Install a JDK that is supported by the Eclipse release and by the project you plan to build. Keep track of its installation folder; Eclipse may need that path when you add a Java runtime.

Open a terminal after installation and run `java -version` and `javac -version`. The first checks the runtime command; the second checks the compiler. If `java` works but `javac` does not, you may have installed only a runtime or the JDK `bin` folder is missing from PATH. Eclipse can still use a JDK configured by full path even when the terminal PATH is not set.

## Worked examples

**Example 1 — Verify both tools.** Expected output is version information from both commands. The versions may differ if multiple Java installations exist; that is a clue to inspect PATH.

**Example 2 — Locate the compiler.** On Windows, inspect the JDK installation folder and its `bin` directory for `javac.exe`. On macOS or Linux, use the package manager's installation details or `which javac`/`command -v javac`.

**Example 3 — Check Java selection.** If several JDKs are installed, `where java` on Windows or `which java` on Unix-like systems shows which command runs first.

## Exercises with answers

1. Which command verifies the Java compiler? **Answer:** `javac -version`.
2. Does a missing PATH entry mean Eclipse can never use the JDK? **Answer:** No. Add the JDK in Eclipse's Installed JREs settings by selecting its installation directory.

## Coding challenge — Verify the JDK from code

Create and run this class after configuring Eclipse to use a JDK:

```java
public class JdkCheck {
    public static void main(String[] args) {
        System.out.println("Java runtime: " + System.getProperty("java.version"));
        System.out.println("Java home: " + System.getProperty("java.home"));
    }
}
```

**Solution:** The Console prints the running Java version and runtime home. Compare them with your intended JDK. The runtime property alone does not reveal the compiler compliance level; inspect the project compiler settings for that.

Do not delete an older JDK until you know which projects still depend on it.

## References

- [Java downloads](https://www.oracle.com/java/technologies/downloads/)
