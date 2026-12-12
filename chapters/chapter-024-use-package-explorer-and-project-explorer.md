# Chapter 024 — Use Package Explorer and Project Explorer

Package Explorer presents Java projects in a Java-oriented structure: source folders, packages, types, and libraries. Project Explorer is a broader resource view that can show files from different project kinds and may include filtered or virtual elements. Both are views; neither changes the files merely by displaying them differently.

Use Package Explorer when learning Java packages and types. Use Project Explorer when you need to inspect general files such as build scripts, configuration, or non-Java resources. A small triangle can expand a node. Filters can hide derived or closed resources, so a file missing from the view may still exist on disk.

## Worked examples

**Example 1 — Open a Java class.** In Package Explorer expand project > source folder > package, then double-click the class.

**Example 2 — Inspect a build file.** Use Project Explorer to find `pom.xml` or `build.gradle` at the project root.

**Example 3 — Locate a resource.** Use Open Resource when a large tree is difficult to navigate, then compare the selected file's location in Properties.

## Exercises with answers

1. Which view is Java-aware? **Answer:** Package Explorer.
2. If a resource is hidden by a filter, has it necessarily been deleted? **Answer:** No. Check view filters and the project location.

## Coding challenge — Explore a small project

Create `Main.java`, a package, a `README.txt`, and a build file. Find each one in the best explorer view and open it.

**Solution:** Package Explorer is convenient for `Main` and its package; Project Explorer is convenient for the root README and build file. Open Resource can find any of them by name.

If the tree shows stale information after an external file operation, refresh the project before recreating a file that may already exist.

## References

- [Package Explorer](https://help.eclipse.org/latest/topic/org.eclipse.jdt.doc.user/reference/views/ref-view-package-explorer.htm)
