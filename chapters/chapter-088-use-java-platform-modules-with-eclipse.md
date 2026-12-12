# Chapter 088 — Use Java Platform Modules with Eclipse

The Java Platform Module System groups packages into named modules and declares dependencies and exposed packages. A module descriptor is `module-info.java`. Modules add boundaries beyond the classpath; a package is not automatically accessible to every other module. Eclipse can compile and navigate modular projects when the selected Java level supports modules.

The `requires` directive declares a dependency. `exports` exposes a package to other modules. Keep descriptors minimal and expose only intended APIs. A library designed for the classpath may be an automatic module or may need special handling; inspect its module metadata and test the actual launch.

## Worked examples

**Example 1 — Module descriptor:** `module com.example.app { requires java.logging; }` declares a dependency on a platform module.

**Example 2 — Export a package:** `exports com.example.api;` makes that package available to dependent modules.

**Example 3 — Diagnose inaccessible type.** Check whether the package is exported and the consuming module has a matching `requires` entry.

## Exercises with answers

1. What file declares a named module? **Answer:** `module-info.java`.
2. Does `requires` expose your own package? **Answer:** No. `exports` controls package visibility to other modules.

## Coding challenge — Create a simple module

Add `module-info.java` with `module com.example.greetings { }` and place a class in `com.example.greetings`.

**Solution:** Ensure the project uses a Java level with module support, put the descriptor at the module source root, and build. If another module must use a package, export it and declare the dependency from the consumer.

Do not add a module descriptor to a simple project unless you need module boundaries; it adds configuration that must be maintained.

## References

- [Java Platform Module System](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/module-summary.html)
