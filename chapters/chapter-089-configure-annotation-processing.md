# Chapter 089 — Configure Annotation Processing

Annotation processors examine annotations during compilation and can generate source files or other artifacts. They are used by some libraries to reduce repetitive code. Eclipse and Maven/Gradle may configure processors differently; ensure the same processor and options are available in both IDE and command-line builds.

Generated code should be treated as build output, not edited by hand. Keep processor versions controlled and understand what they generate. If Eclipse reports missing generated types while the command-line build works, refresh the project and compare annotation-processing settings and generated-source folders.

## Worked examples

**Example 1 — Generated getter.** A processor can create accessor methods from annotated fields; inspect generated output to understand the final API.

**Example 2 — Enable processing.** Configure the project's Java compiler annotation-processing settings and add the processor dependency as required.

**Example 3 — Diagnose missing generated type.** Check processor path, enabled state, options, and generated source root.

## Exercises with answers

1. Should generated files be manually edited? **Answer:** No. Update source annotations or processor configuration and regenerate.
2. Why compare IDE and build-tool settings? **Answer:** Different processor configuration can make builds disagree.

## Coding challenge — Reproduce a generated-source issue

Use a small project that generates a class, then disable annotation processing in Eclipse and observe the unresolved type.

**Solution:** The IDE reports the generated symbol missing. Re-enable processing, refresh/clean the project, and verify the generated source appears. The exact processor depends on the project; use a trusted dependency and keep its version fixed.

Never install an annotation processor from an unknown source: processors execute during builds and can run code on your machine.

## References

- [Eclipse annotation processing](https://help.eclipse.org/latest/topic/org.eclipse.jdt.doc.user/tasks/tasks-apt.htm)
