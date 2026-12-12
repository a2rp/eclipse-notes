# Chapter 112 — Fix Common Java Build and Run Problems

A Java project may fail because the JDK is missing, the build path is incorrect, source folders are misconfigured, compiler compliance is too old, dependencies are unresolved, or the selected class lacks `main`. Diagnose one layer at a time: project model, compiler, launch configuration, then runtime output.

Use Problems and Console separately. Build errors prevent or invalidate compilation; runtime exceptions happen after launch. Clean/rebuild if markers or generated output look stale, but do not use Clean to hide an unresolved dependency.

## Worked examples

**Example 1 — `String` unresolved.** Check JRE System Library and project runtime.

**Example 2 — `main` not found.** Confirm the exact signature and select the correct class.

**Example 3 — `ClassNotFoundException`.** Check launch classpath and package/class name; inspect the stack trace.

## Exercises with answers

1. Where do runtime exceptions appear? **Answer:** Console/Debug output with a stack trace.
2. What should you check if a dependency is unresolved? **Answer:** Build file, project refresh, network/repository resolution, scope, and build path.

## Coding challenge — Diagnose a missing output

A program builds but prints nothing. It contains `System.out.println("Ready")` inside a helper method.

**Solution:** Confirm the helper method is actually called from `main`, verify the correct launch configuration is selected, and inspect the matching Console. Compilation only proves the method is valid, not that execution reaches it.

Fix the first meaningful diagnostic; do not add random libraries or change JDK versions without evidence.

## References

- [Java build path](https://help.eclipse.org/latest/topic/org.eclipse.jdt.doc.user/concepts/concept-java-build-path.htm)
