# Chapter 048 — Run External Tools and Operating System Commands

Eclipse can launch tools outside the Java runtime, such as a formatter, script, build command, or terminal. External Tools configurations specify a program, working directory, arguments, and environment. Use them when the command is part of your workflow; for a Java project, prefer the project builder or Maven/Gradle integration when it provides the same task.

Commands run with your user permissions. Check the executable and arguments before launching, especially if a command deletes or overwrites files. Use project-relative paths or variables where possible so configurations are portable.

## Worked examples

**Example 1 — Run a script.** Create an External Tools configuration with the script executable and the project folder as working directory.

**Example 2 — Pass a file path.** Use a resource variable for the selected file rather than hard-coding one person's folder.

**Example 3 — Inspect output.** Enable capture to Console when supported; read the exit status and error stream if the tool fails.

## Exercises with answers

1. Why set a working directory? **Answer:** Relative file paths are resolved from that directory.
2. Is it safe to run an unknown cleanup command from Eclipse? **Answer:** No. It runs with your user permissions and can alter files.

## Coding challenge — Count source files safely

Configure a harmless command that lists project files. Do not use a command that deletes or modifies them.

**Solution:** Choose the operating system's listing command, set the project as working directory, run it, and inspect the Console. On Windows `dir` runs through a command shell; on Unix-like systems `ls` is a common listing command. Tool configuration differs by platform.

Avoid embedding secrets in external-tool arguments because launch configurations may be stored or shared.

## References

- [External tools](https://help.eclipse.org/latest/topic/org.eclipse.platform.doc.user/concepts/concepts-exttools.htm)
