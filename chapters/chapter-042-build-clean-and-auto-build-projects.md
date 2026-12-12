# Chapter 042 — Build, Clean, and Auto-Build Projects

A builder translates project inputs into outputs and reports diagnostics. Eclipse can build automatically after changes, or you can trigger a manual build. Clean removes generated output and rebuilds it; it should not delete source files. Maven and Gradle projects may delegate important work to their build systems.

Automatic building is convenient, but large workspaces can become slow if many projects rebuild after every edit. Check builder settings and project dependencies before disabling auto-build. If an output looks stale, a clean build can help distinguish old generated files from current source.

## Worked examples

**Example 1 — Auto-build.** Save a Java class and observe that compiler markers update without running the program.

**Example 2 — Clean project.** Use Project > Clean, select the project, and let Eclipse regenerate output from source.

**Example 3 — Build order.** If Project B depends on Project A, verify the project reference and builder order so A is available first.

## Exercises with answers

1. Does Clean normally erase hand-written source? **Answer:** No. It removes generated build output and rebuilds it.
2. What should you check if builds are unexpectedly slow? **Answer:** Project dependencies, builders, auto-build settings, and large/generated folders.

## Coding challenge — Confirm a fresh build

Create a class that prints `Build 1`, run it, change it to `Build 2`, clean the project, and run again.

**Solution:** After cleaning, Eclipse recompiles the source. The Console should display `Build 2`. If it shows old output, confirm the correct project and launch configuration are selected.

Never delete a folder just because it looks generated until you confirm its role and whether your build tool recreates it.

## References

- [Building projects](https://help.eclipse.org/latest/topic/org.eclipse.platform.doc.user/tasks/tasks-13.htm)
