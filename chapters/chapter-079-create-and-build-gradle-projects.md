# Chapter 079 — Create and Build Gradle Projects

Gradle describes project configuration in a build script, commonly `build.gradle` or `build.gradle.kts`. It supports plugins, dependencies, tasks, and multi-project builds. Eclipse Gradle integration imports this model and lets you refresh and execute tasks from the IDE.

Use the Gradle project wizard or import the existing build script. Prefer a Gradle Wrapper checked into the project so contributors use the intended Gradle version. After changing build files, refresh the Gradle project; Eclipse then updates source sets, dependencies, and task information.

## Worked examples

**Example 1 — Java plugin.** Applying the Java plugin adds conventional source sets and tasks such as `compileJava` and `test`.

**Example 2 — Add test dependency.** Declare a test library in the test dependency configuration, refresh, and confirm it appears on the test classpath.

**Example 3 — Run a task.** Execute `test` from Gradle Tasks or the build command and inspect its result.

## Exercises with answers

1. Which file commonly configures a Gradle project? **Answer:** `build.gradle` or `build.gradle.kts`.
2. Why refresh Gradle after editing the build script? **Answer:** Eclipse must reload the model and resolve updated dependencies/tasks.

## Coding challenge — Gradle Java app

Create a Gradle Java application with a `main` class that prints `Gradle ready`.

**Solution:** Apply the Java/application plugin appropriate to the Gradle version, configure the main class if the application plugin is used, place code in `src/main/java`, refresh Eclipse, and run the application task. Verify the Console text.

If the model import fails, inspect the Gradle sync output and configured Gradle JVM before changing source files.

## References

- [Gradle user manual](https://docs.gradle.org/current/userguide/userguide.html)
