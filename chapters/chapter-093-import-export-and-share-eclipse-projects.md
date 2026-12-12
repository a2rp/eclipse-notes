# Chapter 093 — Import, Export, and Share Eclipse Projects

Import makes an existing project available in a workspace. Export packages project resources or preferences for transfer. Sharing a project usually means sharing source and build configuration through version control, not copying workspace metadata wholesale. Choose the import wizard that matches the project: existing Eclipse project, Maven, Gradle, or general files.

When exporting, decide whether generated output, local settings, and machine-specific files belong in the package. For team projects, document prerequisites and keep build files under version control. A recipient should be able to import and build using the shared configuration.

## Worked examples

**Example 1 — Import an existing project.** Select its root folder and let Eclipse detect `.project` or build metadata.

**Example 2 — Import Maven.** Select the folder containing `pom.xml` and import as an existing Maven project.

**Example 3 — Share settings.** Export a formatter profile or preferences only when teammates need the same setup; review paths before sharing.

## Exercises with answers

1. Should `.metadata` normally be shared as the project? **Answer:** No. Share source/project configuration; workspace metadata is personal IDE state.
2. Which importer fits a folder containing `build.gradle`? **Answer:** The Gradle project importer.

## Coding challenge — Prepare a portable project

Create a small Java project, add a build file, commit source and needed project configuration, then import it into a second workspace.

**Solution:** Clone or copy the repository into a separate location and import using its build system. Refresh, build, and run. Exclude generated output and machine-local paths unless specifically required.

If import creates duplicate projects, inspect names and locations before deleting anything; you may have imported the same folder twice.

## References

- [Importing and exporting projects](https://help.eclipse.org/latest/topic/org.eclipse.platform.doc.user/tasks/tasks-42.htm)
