# Chapter 038 — Add External JARs, Modules, and Libraries

A library provides reusable classes not included in the Java platform. A JAR is a common archive containing compiled classes and resources. Add a dependency through the project's build system when possible; Maven or Gradle records coordinates and versions so another developer can reproduce the build. A manually added JAR can work locally but may not be available to teammates or continuous integration.

For a simple experiment, add a JAR through Java Build Path > Libraries. For a maintained application, prefer a dependency declaration in `pom.xml` or `build.gradle`. Java modules may also require module-path configuration and a `module-info.java` declaration; classpath and module-path behavior are not interchangeable in every case.

## Worked examples

**Example 1 — Add a local JAR.** Add the file to the project's library list and confirm the required package appears in Content Assist.

**Example 2 — Maven dependency.** Declare a dependency in `pom.xml`, update the Maven project, and let Maven resolve the artifact.

**Example 3 — Diagnose missing class.** Confirm the library is downloaded, the dependency scope includes the current source set, and the import uses the library's actual package.

## Exercises with answers

1. Why is a build-tool dependency better for a team than an untracked local JAR? **Answer:** The dependency and version are recorded and can be resolved on other machines.
2. Does adding an import install the corresponding library? **Answer:** No. The dependency must be on the build path first.

## Coding challenge — Choose dependency management

Your app needs a third-party JSON library on several developers' machines. Choose between a local JAR and a build-tool dependency.

**Solution:** Use Maven or Gradle and declare the library's coordinates and version. Refresh the project and verify the dependency resolves. The precise coordinates depend on the selected library, so do not guess them.

Avoid copying arbitrary JARs from unknown sources into a project. Verify provenance and keep dependency versions intentional.

## References

- [Java build path libraries](https://help.eclipse.org/latest/topic/org.eclipse.jdt.doc.user/reference/ref-properties-build-path.htm)
