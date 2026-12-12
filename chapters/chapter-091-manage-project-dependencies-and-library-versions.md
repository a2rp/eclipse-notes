# Chapter 091 — Manage Project Dependencies and Library Versions

Dependencies should be intentional, versioned, and necessary. Maven and Gradle can resolve transitive libraries, but a project's dependency graph may contain version conflicts or vulnerable/outdated components. Eclipse displays resolved dependencies; the build file or dependency-management configuration should control them.

Use one approved version policy and avoid committing machine-specific JAR paths. Remove unused dependencies after confirming no generated code, runtime feature, or test requires them. A compile-time dependency may differ from runtime scope; test both packaging and execution.

## Worked examples

**Example 1 — Inspect dependency tree.** Use the build tool's dependency report to find which artifact brings a transitive library.

**Example 2 — Align versions.** Use dependency management or a version catalog to keep related modules on the same version.

**Example 3 — Remove unused dependency.** Remove it from the build file and run compile, tests, and packaging to confirm nothing depends on it.

## Exercises with answers

1. Why pin or centrally manage versions? **Answer:** It makes builds reproducible and avoids accidental version drift.
2. Does a successful compile prove a runtime dependency is present? **Answer:** No; runtime and packaging scopes must also be checked.

## Coding challenge — Audit dependencies

For a small project, list each direct dependency, its purpose, scope, and who manages its version.

**Solution:** Keep only dependencies with an identified use, assign a scope matching where it is needed, and define versions through the project's central policy. Run tests and package the app after changes.

Do not upgrade many dependencies at once without tests; isolate changes so regressions are attributable.

## References

- [Maven dependency management](https://maven.apache.org/guides/introduction/introduction-to-dependency-mechanism.html)
