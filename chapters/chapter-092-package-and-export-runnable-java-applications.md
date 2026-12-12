# Chapter 092 — Package and Export Runnable Java Applications

Packaging turns compiled code and resources into an artifact that can be delivered. A runnable JAR needs an entry point, classes, resources, and any required dependencies. Eclipse can export a runnable JAR, while Maven/Gradle can create artifacts as part of a repeatable build. Prefer the build tool for team or release builds because its configuration can be reviewed and rerun.

A plain JAR does not automatically contain every third-party dependency. Choose a packaging approach that matches the deployment environment: dependencies may be bundled, placed beside the JAR, or supplied by a runtime. Test the artifact from a clean folder, not only inside Eclipse.

## Worked examples

**Example 1 — Export runnable JAR.** Select the launch configuration and export its required classes/resources through the runnable JAR wizard.

**Example 2 — Maven package.** Run `package` and inspect the generated artifact under `target`.

**Example 3 — Verify artifact.** Run the built JAR using `java -jar` from a terminal and confirm its output.

## Exercises with answers

1. Why test outside Eclipse? **Answer:** The IDE may provide a classpath or environment that the delivered artifact lacks.
2. Does every JAR contain third-party dependencies? **Answer:** No; packaging configuration determines that.

## Coding challenge — Create a runnable artifact

Build a program that prints `Release check`, package it, and run the artifact outside Eclipse.

**Solution:** Use the project build tool or runnable JAR export, ensure the manifest has the correct main class, then run `java -jar app.jar`. The output should be `Release check`; resolve missing dependencies in packaging configuration.

Do not ship an artifact until its Java runtime requirement and included dependencies are documented and tested.

## References

- [Eclipse Java export wizard](https://help.eclipse.org/latest/topic/org.eclipse.jdt.doc.user/tasks/tasks-37.htm)
