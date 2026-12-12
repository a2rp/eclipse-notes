# Chapter 007 — Install Eclipse IDE

Eclipse is distributed as an application bundle and may also be installed or managed through an installer. Use a build compatible with your operating system and architecture, and read the selected package details so it contains the tools you need. A Java-focused package includes the Java Development Tools; other tools can be added later.

After installation, keep the application folder and workspace folder separate. The application contains Eclipse program files; the workspace contains your projects and settings. If an installer asks where to place Eclipse, choose a normal applications location with write access. Avoid running Eclipse from a temporary extraction folder.

## Worked examples

**Example 1 — Confirm the program starts.** Launch Eclipse once. If the workspace prompt appears, the IDE itself has started; choose a workspace and continue.

**Example 2 — Confirm Java tools exist.** Open the New Project wizard and look for Java project options. If they are absent, use a package with JDT or install the Java development feature.

**Example 3 — Keep a portable workspace.** Store project data under a stable development directory, then point Eclipse to it from the workspace selector.

## Exercises with answers

1. Where should project source files normally live: inside Eclipse's installation folder or a workspace/project? **Answer:** In a project inside the workspace (or another project location managed by Eclipse).
2. What should you check if the Java project wizard is unavailable? **Answer:** Whether Java Development Tools are included or installed.

## Coding challenge — Installation smoke test

Create a Java project named `InstallCheck`, add class `Main`, and print `Eclipse is ready`.

```java
public class Main {
    public static void main(String[] args) {
        System.out.println("Eclipse is ready");
    }
}
```

**Solution:** Save the class, run it as a Java application, and confirm the Console displays the exact message. A successful test verifies that the IDE starts, Java tools are present, and a launch can execute.

If Eclipse fails before showing the workspace selector, first check its required launch runtime and architecture compatibility rather than deleting project files.

## References

- [Eclipse IDE downloads](https://www.eclipse.org/downloads/)
