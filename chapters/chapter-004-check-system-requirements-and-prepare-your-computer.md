# Chapter 004 — Check System Requirements and Prepare Your Computer

Before installing an IDE, check that your operating system and processor architecture are supported by the Eclipse build and JDK you plan to use. Make sure there is enough free disk space for the IDE, workspace, JDKs, and project dependencies. More memory helps when several large projects or language servers are open, but the exact requirement depends on the current Eclipse release and workload.

Keep the JDK and Eclipse architecture compatible. On most current personal computers, both are 64-bit. Install Eclipse in a normal application location and keep project files in a separate workspace folder. Avoid placing the workspace inside a temporary directory or a folder that is automatically cleaned.

Prepare a short test: after installation, create a tiny project, run it, and confirm output. This separates an installation problem from a later project problem.

## Worked examples

**Example 1 — Verify Java is available.** Open a terminal and run `java -version` and `javac -version`. `java` reports the runtime; `javac` reports the compiler. If the compiler command is missing, the JDK may not be installed or its `bin` directory may not be on PATH.

**Example 2 — Keep work safe.** Put projects in a folder such as `D:\dev\eclipse-workspace`, not in a downloads cache that may be deleted.

**Example 3 — Use matching architectures.** If the installed JDK is 64-bit, use a compatible 64-bit Eclipse build rather than mixing incompatible architectures.

## Exercises with answers

1. Which command checks whether the Java compiler is callable from a terminal? **Answer:** `javac -version`.
2. Why keep workspace data separate from the IDE installation? **Answer:** It makes upgrades and reinstalls safer because application files and personal project data are separate.

## Coding challenge — Installation checklist

Write down your operating system, processor architecture, JDK version, Eclipse version, workspace path, and free disk space. Then run a tiny Java program.

**Solution example:** `Windows 64-bit; JDK 21; Eclipse 64-bit; workspace D:\dev\eclipse-workspace; 20 GB free; test program prints Ready.` Use versions supported by the Eclipse package you install; do not assume this sample version is required.

If a command works in Eclipse but not in a terminal, the IDE may be using a configured JDK that is not on the system PATH.

## References

- [Eclipse installation guide](https://help.eclipse.org/latest/topic/org.eclipse.platform.doc.user/tasks/tasks-129.htm)
