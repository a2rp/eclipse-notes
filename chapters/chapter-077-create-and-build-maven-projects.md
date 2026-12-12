# Chapter 077 — Create and Build Maven Projects

Maven describes a project in `pom.xml`: coordinates, dependencies, plugins, and build settings. Eclipse's Maven integration imports that model and provides project-aware commands. Maven uses conventional locations such as `src/main/java`, `src/main/resources`, and `src/test/java`.

Create a Maven project with the wizard or import an existing `pom.xml`. Choose a group identifier and artifact identifier that describe the project. After changing the POM, update the Maven project so Eclipse refreshes dependencies and configuration. The IDE may build automatically, while Maven goals can run tests or package the application.

## Worked examples

**Example 1 — Identify coordinates.** `groupId` identifies the organization namespace, `artifactId` the project name, and `version` its version.

**Example 2 — Add a test dependency.** Declare the chosen test library with test scope, then update the Maven project.

**Example 3 — Run tests.** Use Run As > Maven test or the Maven Goals view; inspect the build output and test results.

## Exercises with answers

1. Which file defines a Maven project's model? **Answer:** `pom.xml`.
2. Where do conventional main Java sources go? **Answer:** `src/main/java`.

## Coding challenge — Minimal Maven app

Create a Maven project with `App.main` printing `Maven ready`.

```java
package com.example;
public class App {
    public static void main(String[] args) {
        System.out.println("Maven ready");
    }
}
```

**Solution:** Put it under `src/main/java/com/example/App.java`, ensure the POM has a Java compiler level supported by your JDK, update the project, and run `App`. Console should display `Maven ready`.

If dependencies appear missing, update the Maven project and inspect the Problems view; do not manually add duplicate JARs before checking Maven resolution.

## References

- [Maven getting started](https://maven.apache.org/guides/getting-started/index.html)
