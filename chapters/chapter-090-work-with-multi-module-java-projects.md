# Chapter 090 — Work with Multi-Module Java Projects

A multi-module project divides a codebase into related modules that can be built and tested separately. Maven uses a parent POM and child modules; Gradle uses a root build and included subprojects. Eclipse imports the build model so it can show dependencies and build order.

Keep module responsibilities clear and avoid circular dependencies. A shared library module should not depend on an application module that already depends on it. Use the build tool as the source of truth and refresh the IDE after changing module declarations.

## Worked examples

**Example 1 — Maven parent.** A root POM lists modules such as `core` and `app`; the app depends on core.

**Example 2 — Gradle subprojects.** The settings file includes subproject directories; the root build configures common plugins or versions.

**Example 3 — Build order.** Build core before app when app depends on core; the build tool should derive the order from declared dependencies.

## Exercises with answers

1. Why avoid cyclic module dependencies? **Answer:** They make build order and ownership ambiguous and often indicate misplaced responsibilities.
2. What should you do after editing module declarations? **Answer:** Refresh/reimport the build model and run the build.

## Coding challenge — Split core from app

Put `GreetingService` in `core` and a `Main` class in `app` that uses it.

**Solution:** Declare the core module and dependency in the build system, import/refresh the multi-module project, then run app. The output should come from the service. Verify both IDE and wrapper builds succeed.

Do not manually add project references that contradict Maven/Gradle module definitions.

## References

- [Maven multi-module projects](https://maven.apache.org/guides/mini/guide-multiple-modules.html)
