# Chapter 101 — Use the Terminal and Integrate External SDKs

A terminal is useful for Git, build wrappers, scripts, and tools not exposed in Eclipse menus. Eclipse may include a terminal view through a plug-in or can launch an external terminal. The command's working directory, PATH, and environment may differ from the IDE's, so compare them when a tool works in one place but not another.

An SDK supplies APIs and tools for a platform or service. Configure SDK paths through the relevant project or plug-in settings; avoid committing a personal absolute path. Keep credentials outside source code and project history.

## Worked examples

**Example 1 — Run a wrapper.** Open a terminal at the project root and run the platform's Maven/Gradle wrapper command.

**Example 2 — Check path.** Run `java -version` in the terminal and compare with Eclipse's configured project JDK.

**Example 3 — Configure SDK.** Register the SDK installation in its plug-in settings, then select it for the intended project.

## Exercises with answers

1. Why can terminal Java differ from Eclipse Java? **Answer:** PATH and Eclipse's configured JDK may point to different installations.
2. Should SDK credentials be stored in a checked-in launch config? **Answer:** No.

## Coding challenge — Compare tool environments

Run `java -version` in a terminal and print `System.getProperty("java.version")` from Eclipse.

**Solution:** Compare both outputs. If they differ, inspect terminal PATH and Eclipse Installed JREs/project runtime. Choose the intended versions explicitly and rerun the project.

Be careful when pasting shell commands; inspect any command that deletes, overwrites, or uploads files before execution.

## References

- [Eclipse external tools](https://help.eclipse.org/latest/topic/org.eclipse.platform.doc.user/concepts/concepts-exttools.htm)
