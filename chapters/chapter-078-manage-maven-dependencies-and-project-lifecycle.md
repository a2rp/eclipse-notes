# Chapter 078 — Manage Maven Dependencies and Project Lifecycle

A Maven dependency declares a library by group, artifact, version, and scope. Maven resolves the artifact and its transitive dependencies. Scopes such as `compile`, `test`, and `runtime` describe where a dependency is needed. A dependency in test scope should not be required by application code under `src/main/java`.

Maven lifecycle phases run in order. Common phases include `validate`, `compile`, `test`, `package`, and `verify`. Running a later phase also runs earlier required phases. Eclipse's Maven integration can display dependencies and run goals; update the project after changing dependency declarations.

## Worked examples

**Example 1 — Test-only library.** Put a unit-testing library in test scope so it is available to tests but not bundled as an application runtime dependency.

**Example 2 — Package a project.** Run the `package` phase; Maven compiles, tests, and creates the configured artifact.

**Example 3 — Inspect tree.** Expand Maven Dependencies to review resolved artifacts and detect missing ones.

## Exercises with answers

1. Why use test scope for a test framework? **Answer:** Production code should not depend on a library used only to run tests.
2. What does running `package` normally do before packaging? **Answer:** It runs preceding lifecycle work such as compilation and tests, subject to configuration.

## Coding challenge — Add a test-scoped dependency

Update a Maven project so JUnit Jupiter is available to test sources only.

**Solution:** Add the dependency with its test scope to `pom.xml`, use a version approved for the project, update Maven, then write a test under `src/test/java`. Verify main sources do not rely on the test library.

Avoid declaring the same dependency at several versions in one POM; resolve dependency management centrally and inspect the dependency tree when conflicts appear.

## References

- [Maven dependency mechanism](https://maven.apache.org/guides/introduction/introduction-to-dependency-mechanism.html)
