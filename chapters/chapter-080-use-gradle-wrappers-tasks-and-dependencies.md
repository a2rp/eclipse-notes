# Chapter 080 — Use Gradle Wrappers, Tasks, and Dependencies

The Gradle Wrapper consists of scripts and configuration that select a Gradle distribution for a project. It helps developers and build servers use the same Gradle version. On Windows the wrapper script is commonly `gradlew.bat`; on macOS/Linux it is `./gradlew`. Eclipse can use the wrapper when configured to do so.

Tasks are named pieces of build work. Common Java tasks include compilation, test execution, and packaging. Dependencies are declared in configurations such as `implementation` and `testImplementation`; the exact available configurations depend on applied plugins. Avoid using deprecated or incorrect configurations from outdated examples.

## Worked examples

**Example 1 — Run tests with wrapper.** Run `gradlew.bat test` on Windows or `./gradlew test` on Unix-like systems.

**Example 2 — Inspect tasks.** Use the Gradle Tasks view to find available tasks and run the one needed.

**Example 3 — Add test dependency.** Add a JUnit dependency to `testImplementation`, refresh the project, and confirm test code resolves it.

## Exercises with answers

1. What problem does the wrapper solve? **Answer:** It selects a project-defined Gradle version without requiring each developer to install that exact Gradle globally.
2. Where does a test-only dependency belong? **Answer:** A test configuration such as `testImplementation` in a Java Gradle project.

## Coding challenge — Verify wrapper build

Run the wrapper's test task and record whether tests pass or fail.

**Solution:** Open a terminal in the project root and execute the platform's wrapper command. A successful run ends with a successful task summary; a failure provides a task and diagnostic to investigate. The same task can be run through Eclipse's Gradle integration.

Do not delete wrapper files to fix an import issue; inspect the wrapper distribution and network/proxy settings first.

## References

- [Gradle Wrapper](https://docs.gradle.org/current/userguide/gradle_wrapper.html)
