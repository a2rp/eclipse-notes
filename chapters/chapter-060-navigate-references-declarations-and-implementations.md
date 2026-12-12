# Chapter 060 — Navigate References, Declarations, and Implementations

Java-aware navigation follows code relationships. Open Declaration jumps to the selected symbol's definition. Open Type Hierarchy shows subtypes or supertypes. Find References identifies usages, and Open Implementation locates concrete implementations of an interface method.

Navigation works best when the project is built and dependencies are resolved. If a symbol comes from a library without source attachment, Eclipse may show a class file view or decompiled outline instead of original source. Return to the previous editor after following a declaration.

## Worked examples

**Example 1 — Jump to a method.** Put the cursor on `service.save()` and use Open Declaration to inspect `save`.

**Example 2 — Find callers.** Search references to a method before changing its signature.

**Example 3 — Find implementations.** On an interface method, use Open Implementation to see concrete classes.

## Exercises with answers

1. Which operation helps discover call sites before changing code? **Answer:** Find References.
2. Why might library navigation not show original source? **Answer:** Source attachment may be missing; only compiled class information is available.

## Coding challenge — Trace an interface call

Create interface `Notifier` with `send(String)`, class `ConsoleNotifier` implementing it, and a caller through a `Notifier` variable.

**Solution:** Open Implementation on `send` finds `ConsoleNotifier.send`; Find References locates the caller and implementation. The caller can remain independent of the concrete type.

When changing a public API, inspect references across the whole workspace and tests, not only the file currently open.

## References

- [Java editor navigation](https://help.eclipse.org/latest/topic/org.eclipse.jdt.doc.user/reference/ref-java-editor.htm)
