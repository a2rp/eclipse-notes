# Chapter 021 — Understand Eclipse Projects and Project Types

An Eclipse project is a collection of resources and configuration that the IDE can build, run, or edit. Project natures and builders tell Eclipse what tools apply. A Java project has Java-specific settings and builders; a general project may simply organize files. Web, C/C++, and Maven projects add their own conventions through installed tools.

A project may be physically inside the workspace or stored elsewhere. The project name shown in Eclipse does not guarantee a matching folder name. The `.project` file stores Eclipse project metadata; Java-specific settings may be kept in `.classpath` and other project configuration files. Share these files only when appropriate for the project and team.

## Worked examples

**Example 1 — Plain files.** Create a General project to organize notes or static files without Java compilation.

**Example 2 — Java source.** Create a Java project when you need Java builders, a source folder, JRE library, and Java editor support.

**Example 3 — Existing repository.** Import an existing project with the wizard matching its build system instead of creating a blank project over its files.

## Exercises with answers

1. What does a Java project add beyond a plain folder? **Answer:** Java tooling such as source folders, build path, compiler checks, and Java launch support.
2. Does the project name always equal its disk folder name? **Answer:** No, inspect the project resource location.

## Coding challenge — Choose the correct project type

Pick a project type for each goal: (a) store plain text, (b) compile Java, (c) build from a Maven `pom.xml`.

**Solution:** (a) General project; (b) Java project; (c) Maven project imported or created with Maven integration. Choosing a type that matches project structure prevents duplicate or conflicting builders.

Do not create a second nested project inside an existing project unless that layout is intentional.

## References

- [Eclipse projects](https://help.eclipse.org/latest/topic/org.eclipse.platform.doc.user/concepts/concepts-2.htm)
