# Chapter 122 — Eclipse Glossary and Key Concepts Review

## Glossary

- **Workbench:** Eclipse's main interface containing editors, views, menus, and perspectives.
- **Workspace:** The context holding projects and Eclipse metadata/settings.
- **Project:** A collection of resources and build/tool configuration.
- **Perspective:** A saved arrangement of views and editors for a task.
- **View:** A panel that displays focused information, such as Console or Problems.
- **Editor:** A tool for viewing and changing a resource.
- **JDK:** Java development tools, including the compiler.
- **Build path:** Locations of Java source and required types/libraries.
- **Launch configuration:** Saved settings used to run or debug a program.
- **Breakpoint:** A location where a debugger can pause execution.
- **Refactoring:** A structure change intended to preserve behavior.
- **EGit:** Eclipse tooling for Git operations.
- **Maven/Gradle:** Build systems that describe dependencies and repeatable tasks.
- **Plugin:** An extension that adds Eclipse capabilities.

## Worked examples

**Example 1 — Find a build error.** Use Problems, open the matching source, fix the earliest meaningful issue, and rebuild.

**Example 2 — Trace a value.** Set a breakpoint, start Debug, select the correct stack frame, and inspect Variables.

**Example 3 — Share a change.** Inspect Git diff, stage intended files, commit, and push the correct branch.

## Review questions with answers

1. Where is runtime output shown? **Answer:** Console.
2. Does switching perspectives change source code? **Answer:** No, it changes the workbench layout.
3. Does a local Git commit upload automatically? **Answer:** No, use Push.
4. What describes Maven dependencies? **Answer:** The project's POM/build configuration.
5. What does a test assertion do? **Answer:** Compares actual behavior with expected behavior and fails when they differ.

## Coding challenge — Explain a workflow

Describe how to change one Java method safely.

**Solution:** Reproduce behavior, add/update a test, make a focused edit, inspect Problems, run tests, review the diff, stage only relevant files, commit clearly, and push the intended branch.

Use this glossary as a quick review; consult the relevant chapter for complete examples and troubleshooting steps.

## References

- [Eclipse platform concepts](https://help.eclipse.org/latest/topic/org.eclipse.platform.doc.user/concepts/concepts-1.htm)
